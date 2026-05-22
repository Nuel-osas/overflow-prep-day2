# DeepBook Predict — the tactical guide

A programmable, vol-surface-priced prediction protocol on Sui. **Not Polymarket.** Predict prices every strike and expiry against a live volatility surface, runs rolling sub-hour BTC oracles, and has a vault (PLP) that takes the other side of every trade so liquidity is always present.

**Track:** $70K prize pool — the $35K / $15K / $7.5K / $5K + $7.5K honorable mentions split. Sponsor is the DeepBook team directly.

---

## Mental model in one paragraph

Predict is an **on-chain options-style protocol** with a continuous vol surface (SVI parameterization) and a permissioned counterparty vault. Anyone can take a position against any strike, range, or expiry on the BTC oracle — not just "will it close above X." Pricing comes from the **live SVI surface** updated on-chain via the `OracleSVIUpdated` event. The vault (PLP) is always on the other side of every trade, so liquidity is permanent. Settlement happens automatically when the BTC oracle delivers a price at expiry. Quote asset is **dUSDC** — a Predict-specific testnet token, not the regular USDC; request via the dUSDC tally form.

Three things to internalize:

1. **It's not binary YES/NO.** Every strike has a price; you trade *exposure*, not just outcomes. Think Deribit options on-chain, not Polymarket.
2. **PLP is the always-on counterparty.** No need for two-sided liquidity — the vault takes the other side, earning premia + bearing risk. Supplying PLP is itself a hackathon submission shape.
3. **Composable with the rest of Sui DeFi today.** `deepbook_margin` (mainnet) for leverage, `iron_bank` (mainnet) for USDsui supply. Three-protocol stacks are *expected* — judges love seeing this.

---

## Where Predict is, exactly

| | |
|---|---|
| **Status** | Live on **Sui testnet** with rolling sub-hour BTC oracles |
| **Mainnet** | Launch planned. Projects built during this hackathon expected to redeploy on day one |
| **Indexer** | Public at `predict-server.testnet.mystenlabs.com` — events + API |
| **Quote asset** | `dUSDC` (testnet-only, request via [Tally form](https://tally.so/r/Xx102L)) |
| **Branch** | `predict-testnet-4-16` on the `deepbookv3` repo — **not `main`** |

The composable mainnet surface you'll plug into:

| Protocol | Status | Why you care |
|---|---|---|
| **DeepBook spot** (v3) | Live on mainnet | Match Predict positions back into USDC, hedge underlying |
| **`deepbook_margin`** | Live on mainnet | Borrow against Predict positions for leverage, liquidations |
| **`iron_bank`** | Live on mainnet | USDsui supply with the Slush user vault on top — pair with Predict for yield-stacking |

---

## The core surfaces you'll touch

From the `predict-testnet-4-16` branch. These aren't every entry point, but they're the ones every hackathon project will hit:

```move
// Mint outcome exposure at a specific strike/range
public entry fun mint<T>(
    market: &mut Market,
    collateral: Coin<T>,
    strike: u64,
    is_call: bool,
    quantity: u64,
    ctx: &mut TxContext,
)

// Supply dUSDC to the PLP pool (earn PLP, take the other side of trades)
public entry fun supply<T>(
    market: &mut Market,
    coin: Coin<T>,
    ctx: &mut TxContext,
): PLP

// After settlement, redeem winning positions for dUSDC
public entry fun redeem<T>(
    market: &mut Market,
    position: Position,
    ctx: &mut TxContext,
): Coin<T>

// Anyone can call this — splits a tip from the payout for the keeper
public entry fun redeem_permissionless<T>(
    market: &mut Market,
    position: Position,
    ctx: &mut TxContext,
)
```

Plus the **oracle surface** (read-only for most hackers):

- `OracleSVIUpdated` event — fires whenever the SVI parameters change. Subscribe to it for live surface visualization.
- `oracle::OracleSVI` — the on-chain SVI parameters, readable via PTB.

---

## How the SVI surface prices a trade

SVI = Stochastic Volatility Inspired. A 5-parameter formula that fits the entire IV smile from a few traded points. Predict stores SVI params per expiry, updates them as new oracle data arrives, and prices new positions from the current surface.

You don't have to implement SVI math yourself — Predict reads the parameters and prices the position. But you should **understand what's being priced**:

- A mint at strike $30k on a 30-min BTC expiry uses today's 30-min SVI smile
- Stale SVI = stale prices = arbitrage opportunity (see vol-arb bot path in build-paths.md)
- Arbitrage-free SVI checks (no butterfly / no calendar violations) are good infra projects

---

## TypeScript — pricing a position via the indexer

```ts
// Pull the current SVI surface for an expiry
const resp = await fetch(
  `https://predict-server.testnet.mystenlabs.com/svi?expiry_ms=${expiry}`,
);
const { svi } = await resp.json();
// { a, b, rho, m, sigma } — the 5 SVI params

// Price your candidate position locally (or use Predict's helper PTB)
const iv_at_strike = sviIV(strike, expiry, svi);
const mid_price = priceFromIV(iv_at_strike, ...);

// Decide if mid is mispriced vs your own model, then mint
const tx = new Transaction();
const [collateral] = tx.splitCoins(tx.gas, [collateralAmount]);
tx.moveCall({
  target: `${PREDICT_PKG}::predict::mint`,
  typeArguments: [DUSDC_TYPE],
  arguments: [
    tx.object(MARKET_ID),
    collateral,
    tx.pure.u64(strike),
    tx.pure.bool(true),       // is_call
    tx.pure.u64(quantity),
  ],
});
```

The Predict server indexer exposes more endpoints than just `/svi` — there's `/markets`, `/positions/:owner`, settled-but-unredeemed scans, etc. Read the [official Predict docs](https://docs.sui.io/onchain-finance/deepbook-predict/) for the full API.

---

## Settlement model

When a BTC oracle delivers a price at expiry:

1. Positions automatically have a settled value (`max(spot - strike, 0)` for calls, `max(strike - spot, 0)` for puts)
2. Position holders can call `redeem` to convert to dUSDC
3. **Anyone** can call `redeem_permissionless` on behalf of others, taking a tip from the payout
4. PLP earns its premia or absorbs the loss

The `redeem_permissionless` flow is a **classic hackathon project**: build a keeper that scans for unredeemed positions and races to claim. Trivial to start, runs unattended, generates lots of testnet activity.

---

## The dUSDC trap

| | |
|---|---|
| **dUSDC ≠ USDC** | Predict has its own testnet quote token. Regular testnet USDC won't work in any Predict function. |
| **How to get it** | Submit the [Tally form](https://tally.so/r/Xx102L) — DeepBook team manually faucets to your address |
| **Time to receive** | Usually within a few hours. **Submit early.** Many teams lose Day 2 waiting for dUSDC. |

If your project needs to convert SUI → dUSDC programmatically, route through a DeepBook spot pool that supports it. Don't assume USDC fungibility.

---

## Minimum requirements to qualify

Quoted from the official problem statement:

> In order to be qualified, your project needs to:
> - Integrate deepbook predict contract on testnet.
> - Work end to end if you are building a product, we will test the entire flow.
> - Have proper simulation result if you are building a vault strategy.

**Practical reading:**

- "Integrate Predict on testnet" — at least one transaction that successfully calls a Predict entry function (mint, supply, or redeem). Reading the indexer alone doesn't qualify.
- "Work end to end" — a judge can click through your product without you driving. localhost-only doesn't qualify.
- "Proper simulation for vault strategy" — if you're submitting a vault, you need backtests against historical SVI data showing PnL over multiple expiries, not just one happy-path trade.

---

## Common errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `module 'predict' not found` | Pulled `main` branch | `git checkout predict-testnet-4-16` |
| `dUSDC balance insufficient` | Trying to mint with regular USDC | Get dUSDC via the Tally form |
| `OracleSVIUpdated stale` | SVI hasn't updated in a while | Production code should check timestamp; have a kill switch on stale feeders |
| `Cannot redeem — not settled` | Oracle hasn't delivered for that expiry yet | Wait, or build a settled-redeem keeper that races other claimants |
| `Pricing wildly off mid` | You're computing your own price from `OracleSVI` incorrectly | Use the indexer's `/price` endpoint until you've validated your math |

---

## What judges specifically look for on the Predict track

Sponsor judges are the **DeepBook team**. They built this protocol. They notice:

- **Did you use the SVI surface in any non-trivial way?** Most teams will treat Predict as binary and miss the vol surface entirely. Using SVI = strong signal.
- **Did you compose with `deepbook_margin` and/or `iron_bank`?** Three-protocol composability is *the* "flagship Sui DeFi" demo.
- **Did you supply PLP?** Most teams ignore the LP side. A vault that supplies PLP + hedges = real engineering.
- **Did you build for the mainnet redeploy?** They've stated mainnet is planned. Submissions with a "day-one mainnet" plan in the README get visible respect.
- **Did you respect the testnet branch?** Pulling `main` and asking "why no predict module?" gets eye-rolls.

---

## Worth bookmarking

- [Predict codebase (branch `predict-testnet-4-16`)](https://github.com/MystenLabs/deepbookv3/tree/predict-testnet-4-16/packages/predict)
- [Predict docs](https://docs.sui.io/onchain-finance/deepbook-predict/)
- [DeepBook v3 docs](https://docs.sui.io/onchain-finance/deepbookv3/deepbook)
- [DeepBook margin docs](https://docs.sui.io/onchain-finance/deepbook-margin)
- [DeepBook sandbox (Predict support coming soon)](https://github.com/MystenLabs/deepbook-sandbox)
- [Predict server / indexer](https://predict-server.testnet.mystenlabs.com)
- [Request dUSDC (Tally form)](https://tally.so/r/Xx102L)
- [Deepsurge registration](https://www.deepsurge.xyz/hackathons/b587dc0c-4cb8-4e63-ada5-519df38103bf)
- [DeepBook Telegram](https://go.sui.io/ofw-deepbook-tg)
- [DeepBook on X](https://x.com/DeepBookonSui)
