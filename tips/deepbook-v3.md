# DeepBook v3 — the tactical guide

A real on-chain orderbook on Sui. Limit orders, market orders, post-only, atomic settlement, sub-cent fees. None of those words mean the same thing on Ethereum mainnet — Sui's object model + parallel execution is what makes it work.

---

## Mental model in one paragraph

A **Pool** is the trading venue for one token pair (e.g. SUI/USDC). Inside the pool live the bids and asks. To trade, you create a **BalanceManager** — a shared object holding your collateral — once, and reuse it for every order forever. When you submit an **Order** via a PTB, the matching engine finds opposing orders and settles atomically: tokens move BalanceManager → BalanceManager in the same transaction. No bridge, no LP token, no oracle in the spot path.

Three things to internalize:

1. **BalanceManager is created once, reused always.** Confusing this for a per-order object is the #1 beginner mistake.
2. **Prices are scaled integers, not floats.** Read the SDK helpers (`scaleToBigInt`, etc.) before you write any numbers by hand.
3. **DEEP is the fee token.** Orders pay fees in DEEP unless you explicitly opt out (`payWithDeep: false` makes the pool charge the input asset). Fund your address with both DEEP and the trading tokens.

---

## The four moving parts

| Object | What it is | Lifetime |
|---|---|---|
| **Pool** | The trading venue for one pair. Holds bids, asks, settings. Shared. | Permanent, owned by DeepBook |
| **BalanceManager** | Your collateral vault. Funds drawn from here for orders. Shared. | Created once per user, lives forever |
| **TradeProof** | Auth token for a BalanceManager (mint via `generateProofAsOwner`). | Per-tx — issue inside the PTB |
| **Order** | A bid or ask sitting in the book until matched/canceled. | Until filled or canceled |

The PTB shape for placing an order is always: `generate_proof → place_limit_order` (or `place_market_order`). Skip the proof and the call fails.

---

## TypeScript SDK essentials

```ts
import { DeepBookClient } from "@mysten/deepbook-v3";
import { SuiClient } from "@mysten/sui/client";
import { Ed25519Keypair } from "@mysten/sui/keypairs/ed25519";

const sui = new SuiClient({ url: "https://fullnode.testnet.sui.io" });
const signer = Ed25519Keypair.fromSecretKey(process.env.KEY!);

const db = new DeepBookClient({
  client: sui,
  signer,
  env: "testnet",
  address: signer.toSuiAddress(),
  balanceManagers: {
    MANAGER_1: { address: process.env.MANAGER_ID!, tradeCap: "" },
  },
});

// === one-time: create a BalanceManager ===
const tx = db.balanceManager.createAndShareBalanceManager();
const result = await sui.signAndExecuteTransaction({ transaction: tx, signer });
// → capture the created object ID; this is MANAGER_1.address for every future call

// === one-time: deposit collateral ===
const depositTx = db.balanceManager.depositIntoManager({
  managerKey: "MANAGER_1",
  coinKey: "SUI",
  amountToDeposit: 100,
});
await sui.signAndExecuteTransaction({ transaction: depositTx, signer });

// === place a limit bid: 100 SUI @ $1.25 ===
const orderTx = db.deepBook.placeLimitOrder({
  poolKey: "SUI_USDC",
  balanceManagerKey: "MANAGER_1",
  clientOrderId: "42",
  price: 1.25,
  quantity: 100,
  isBid: true,
  payWithDeep: true,
});
await sui.signAndExecuteTransaction({ transaction: orderTx, signer });

// === read the book ===
const book = await db.deepBook.getOrderBook({ poolKey: "SUI_USDC" });
console.log(book.bids.slice(0, 5), book.asks.slice(0, 5));

// === cancel ===
const cancelTx = db.deepBook.cancelOrder({
  poolKey: "SUI_USDC",
  balanceManagerKey: "MANAGER_1",
  clientOrderId: "42",
});
```

The SDK exposes `placeMarketOrder`, `cancelAllOrders`, `withdrawAllFromManager`, `getAccount`, and more. Same shape — PTB in, signature out.

---

## The BalanceManager gotcha

90% of "DeepBook isn't working" issues trace back to this. Three rules:

1. **One BalanceManager per user, period.** Don't create one per order — it's a SHARED object on-chain, you reuse it forever.
2. **Deposit before you trade.** A BalanceManager with zero balance can't place orders. Deposit explicitly or the order fails silently.
3. **TradeProof is generated inside the PTB, not stored.** The SDK does this for you when you use `placeLimitOrder`. If you're building PTBs by hand, you must call `generateProofAsOwner` first in the same tx.

Caches at fault: a BalanceManager object ID in your `.env` from yesterday's run, but you ran `walrus get-wal` which rotated your address. Now the BalanceManager is owned by the wrong address. Always confirm the BalanceManager owner matches your current signer.

---

## Pricing math — scaled integers

DeepBook represents prices and quantities as **scaled u64**. The SDK hides this — but the moment you hit the Move module directly, you'll see numbers like `1_250_000_000` for what looks like $1.25.

The scale factor depends on token decimals:

| Asset | Decimals |
|---|---|
| SUI | 9 |
| USDC | 6 |
| DEEP | 6 |

So `price = 1.25 USDC per SUI` becomes `1.25 × 10^(USDC_decimals + 12 - SUI_decimals)` in raw form. **Always use SDK helpers (`scalePrice`, `scaleToBigInt`).** If you're writing scaled integers by hand, you're going to get burned.

---

## DEEP fee model

Orders pay fees in DEEP tokens. The fee scales with order size and pool tier.

- **Get DEEP on testnet:** the sandbox setup mints it. On live testnet, swap into it via DeepBook itself (chicken-and-egg, but free SUI from the faucet bridges into DEEP via a small swap).
- **Opt out of DEEP fees** by passing `payWithDeep: false` — the pool then charges fees in the input asset instead, at a small premium. Most production apps opt out for UX.
- Top off DEEP for your BalanceManager periodically. Order placement silently fails when DEEP runs out.

---

## Common errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `EBalanceManagerNotEnoughFunds` | Tried to trade more than your manager holds | Deposit first |
| `EInvalidPool` | Wrong pool address / network mismatch | Confirm `env: "testnet"` matches your signer's network |
| `EInsufficientDeep` | Fee budget exhausted | Top up DEEP or use `payWithDeep: false` |
| `EOrderPriceBelowMin` / `EOrderPriceAboveMax` | Price outside tick range for that pool | Read `pool.tickSize` and round to the nearest valid tick |
| `tx.moveCall expected coin of type T but got U` | Wrong asset type for the manager / pool | Confirm pool's base + quote asset types match what you're sending |
| Order placed but never visible in the book | Hit a self-trade (you matched your own opposing order) | Use `selfMatchingOption: SELF_MATCHING_ALLOWED` only if you really mean it |

---

## v2 vs v3 — the docs trap

Most Google results for "DeepBook on Sui" still point at **v2 docs and code**. v2 is deprecated. **Only use v3** — package name `@mysten/deepbook-v3` and docs at `docs.sui.io/onchain-finance/deepbook`. The APIs are different enough that v2 examples won't even compile against v3.

---

## What judges actually look at

- **Did you build something an MM or trader would use?** UIs that hide the orderbook treat DeepBook like an AMM — judges from the DeepBook team will spot it.
- **Is your BalanceManager handled cleanly?** Production apps don't ask users to re-create one per session.
- **Did you handle partial fills and cancels?** Most submissions place orders. Few handle the lifecycle.
- **Real fees?** Showing you understood the DEEP vs input-asset fee tradeoff is a small but visible competence signal.

---

## Worth bookmarking

- [DeepBook v3 docs](https://docs.sui.io/onchain-finance/deepbook)
- [DeepBook TS SDK API reference](https://sdk.mystenlabs.com/deepbook)
- [DeepBook v3 GitHub](https://github.com/MystenLabs/deepbook-v3)
- [DeepBook sandbox](https://github.com/MystenLabs/deepbook-sandbox)
