# DeepBook Predict — the tactical guide

Binary outcome markets, settled on the DeepBook orderbook. The **$70K Overflow track** with lower historical submission volume than DeFi & Payments — best prize-per-submission ratio in the competition for teams who can actually ship.

---

## Mental model in one paragraph

A **market** poses a yes/no question with a **resolution time** and an **oracle** (or council, or designated resolver). Anyone can **mint outcome tokens** by depositing collateral — 1 USDC → 1 YES + 1 NO. Holders trade YES and NO on the DeepBook orderbook; price discovery gives you the market's implied probability (YES at $0.62 means the market thinks YES is 62% likely). At resolution, the **winning side redeems 1:1** for the collateral; the losing side burns to zero. You can settle markets at any time — sports outcomes, on-chain events, weather, AI benchmark results, anything.

Three things to internalize:

1. **YES + NO always sum to 1 USDC at settlement.** That's how the bookkeeping closes.
2. **Resolution is the hardest part** of any prediction market, full stop. The trust model of resolution determines what markets you can run.
3. **DeepBook is the matching engine.** Predict adds the binary-outcome semantics on top, but bid/ask trading uses the same primitives as v3 spot.

---

## The Predict Move module — entry functions

From the `predict-testnet-4-16` branch. These are the surfaces your code will touch:

```move
module deepbook::predict;

// Create a binary market
public entry fun create_market<T>(
    registry: &mut MarketRegistry,
    question: String,
    resolution_time: u64,    // unix ms; when the oracle is expected to resolve
    oracle: address,         // who can call resolve()
    ctx: &mut TxContext,
)

// Mint a YES + NO pair by depositing 1 USDC
public entry fun mint_outcome_tokens<T>(
    market: &mut Market,
    collateral: Coin<T>,     // 1 USDC per pair
    ctx: &mut TxContext,
)

// Resolver settles the market — outcome=true means YES wins
public entry fun resolve(
    market: &mut Market,
    outcome: bool,
    ctx: &mut TxContext,
)

// Redeem winning tokens for collateral
public entry fun redeem<T>(
    market: &mut Market,
    yes_tokens: vector<YesToken<T>>,
    no_tokens: vector<NoToken<T>>,
    ctx: &mut TxContext,
)
```

The Pool that holds the YES/NO orderbook is created automatically when you `create_market`. Trades happen via the standard DeepBook SDK against that pool.

---

## Resolution — the hardest design choice

If you take one thing from this workshop: **the trust model of resolution determines what markets are viable**.

| Resolver type | How it works | Tradeoffs | Good for |
|---|---|---|---|
| **Single oracle** | One trusted address calls `resolve()` with the answer | Fast, cheap, fragile. If oracle dies or lies, market breaks | Sports, weather, simple objective outcomes |
| **Multi-sig council** | N-of-M trusted parties co-sign the resolution | Resilient to one failure, still centralized | Mid-stakes markets |
| **Optimistic resolver** | Anyone proposes outcome; dispute window; bonded challengers | Decentralized, slow (hours-days), complex | High-stakes markets, financial outcomes |
| **DePIN-attested** | IoT sensors / oracle network sign on-chain measurements | Strong for physical-world data | Weather, energy, real-world DePIN |
| **AI-verified** | Multiple LLMs read a source + vote on outcome | Novel, judges love it | News, qualitative outcomes |
| **On-chain readable** | The market itself reads a Sui object's state via PTB | Trustless, narrow domain | DeFi events, on-chain milestones |

**Killer hackathon angle**: design a novel resolver for a specific market domain. Don't compete with Polymarket on US elections — compete on Lagos weather, on-chain trading PnL, AI benchmark results, anything where existing oracles are weak.

---

## TypeScript — interacting with Predict

```ts
import { DeepBookClient } from "@mysten/deepbook-v3";
import { Transaction } from "@mysten/sui/transactions";

// Create a market
const tx = new Transaction();
tx.moveCall({
  target: `${PREDICT_PKG}::predict::create_market`,
  typeArguments: ["0x...::usdc::USDC"],
  arguments: [
    tx.object(REGISTRY_ID),
    tx.pure.string("Will SUI close above $5 on July 1?"),
    tx.pure.u64(1722470400_000),    // July 1 2026 in ms
    tx.pure.address("0xORACLE"),
  ],
});
await sui.signAndExecuteTransaction({ transaction: tx, signer });

// Mint outcome tokens
const mintTx = new Transaction();
const [usdc] = mintTx.splitCoins(mintTx.gas, [1_000_000]);   // 1 USDC
mintTx.moveCall({
  target: `${PREDICT_PKG}::predict::mint_outcome_tokens`,
  typeArguments: [USDC_TYPE],
  arguments: [
    mintTx.object(MARKET_ID),
    usdc,
  ],
});
// → returns YES + NO tokens to signer

// Trade YES against USDC on the Predict orderbook (same as any DeepBook pool)
const tradeTx = db.deepBook.placeLimitOrder({
  poolKey: "YES_USDC",
  balanceManagerKey: "MANAGER_1",
  clientOrderId: "1",
  price: 0.62,            // selling YES at $0.62
  quantity: 100,
  isBid: false,           // selling YES
});
```

---

## Reading market state

```ts
// market metadata
const market = await sui.getObject({
  id: MARKET_ID,
  options: { showContent: true },
});
const f = market.data!.content!.fields;
console.log({
  question: f.question,
  resolution_time_ms: f.resolution_time,
  oracle: f.oracle,
  resolved: f.outcome.fields.is_some,
  outcome: f.outcome.fields.is_some ? f.outcome.fields.value : null,
});

// implied probability via DeepBook midpoint
const book = await db.deepBook.getOrderBook({ poolKey: "YES_USDC" });
const bestBid = book.bids[0]?.price;
const bestAsk = book.asks[0]?.price;
const impliedProbability = (bestBid + bestAsk) / 2;   // 0.0 to 1.0
```

This — implied probability calculated from the DeepBook book — is the headline metric for any Predict dashboard or trading bot.

---

## What's currently testnet only

DeepBook Predict is on a **specific branch** of the DeepBook repo. As of Day 2 of this workshop:

- Branch: `predict-testnet-4-16` (April 16 testnet drop)
- **Don't pull `main`** — Predict isn't merged there yet. Many teams discover this 2 hours into a build.
- Testnet only — no mainnet deployment yet
- Sandbox doesn't include Predict by default — you'd need to publish the predict module manually

For Overflow 2026 submissions, **building against the testnet branch is the expected path**. Predict mainnet is on the roadmap but not by June 21.

---

## Common errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `module 'predict' not found` | Pulled `main` branch | `git checkout predict-testnet-4-16` |
| `ENotOracle` on `resolve()` | Wrong address calling | Confirm the `oracle` field on the market matches your signer |
| `EResolutionTimeNotReached` | Trying to resolve before the deadline | Wait, or pass a future `resolution_time` when creating |
| `EMarketAlreadyResolved` | Second `resolve()` call | Markets resolve exactly once — re-check the market's `outcome` field before calling |
| `mintOutcomeTokens` returns empty | Tried to mint after resolution | Mint while market is open; redeem after |
| YES + NO don't sum to 1 in math | You're using float — DeepBook prices are scaled u64 | Use SDK scalars or work entirely in microUSDC integers |

---

## What "real-world application" looks like for Predict

Judges weight real-world application at 50%. For prediction markets, the winning angle is **specificity**:

- ✓ "Lagos rainfall prediction market for farmers — DePIN sensors as resolver"
- ✓ "Sui dApp TVL market — read on-chain values via PTB at resolution"
- ✓ "AI model benchmark predictions — multiple LLMs cross-verify outcomes"
- ✗ "A general-purpose prediction market platform" (too generic, competes with Polymarket)
- ✗ "Better Polymarket UI" (you're not winning a UX race against a $500M startup)

Pick a narrow real-world problem. Design a resolver that actually solves it. Let DeepBook do the matching. You're done.

---

## Worth bookmarking

- [DeepBook Predict branch](https://github.com/MystenLabs/deepbook-v3/tree/predict-testnet-4-16)
- [Predict announcement](https://blog.sui.io/) — search for Predict
- [Polymarket](https://polymarket.com) — for the prior-art mental model (not on Sui, but the UX is canonical)
