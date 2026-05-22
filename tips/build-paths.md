# Build paths on DeepBook Predict — the official idea bank

Adapted from the official Predict problem statement. Four categories, ten concrete project shapes. Pick one, twist it, or ignore it entirely — these are starting points, not a checklist.

---

## How to pick

| You are… | Pick |
|---|---|
| Quant-leaning, vol-curious, into structured products | **Vaults & structured products** |
| Frontend dev who wants visible polish at Demo Day | **Frontends & consumer apps** |
| Backend / bot builder | **Bots, keepers, and arbitrage** |
| Data / dev tooling person | **Analytics & developer tooling** |
| First-time hackathon submitter | The simplest entry in the category you fit best |

You can change later. But pick *one* shape in the first 15 minutes. Half the teams in any hackathon lose an hour debating direction.

---

## Vaults & structured products

The "real engineering" category. PLP composability + Predict positions = novel structured products that don't exist anywhere else yet.

### 1. Range Ladder Vault

Auto-deposits user funds into a strip of Predict ranges around the at-the-money strike at each new expiry, then auto-rolls into the next expiry on settlement.

- **Hooks for hackers:** pick the strike-width policy (fixed bps, 1σ from SVI, dynamic on realized vol), decide how to handle deep-ITM/OTM rolls, expose a withdrawal queue.
- **Stretch:** issue a tokenized share so the position is portable across Sui DeFi.

### 2. PLP + Hedge Vault

Supply quote into `predict::supply` to earn PLP returns, simultaneously buy out-of-the-money binaries via `predict::mint` to cap left-tail drawdown.

- **The product:** "PLP yield minus crash insurance" — a much easier sell to outside LPs than raw PLP.
- **Hooks for hackers:** tune the hedge ratio dynamically based on vault utilization, sell hedges back near expiry, expose a clean APY net of insurance cost.

### 3. BTC-collateral Predict Vault

Accept BTC (xBTC, sBTC, whatever's live), route through DeepBook spot → dUSDC, deposit into a `PredictManager`, run a directional or range strategy, return BTC-denominated yield to the user.

- **Hooks for hackers:** choose strategy (delta-neutral premia harvest vs directional momentum), price the FX leg honestly, handle settlement-day swap-back.

### 4. Three-Protocol Margin Loop

Borrow dUSDC on `deepbook_margin` against an `iron_bank` USDsui share token, deploy the borrow into Predict ranges, repay from settlement payouts.

- **The signal:** one team, three protocol logos — flagship "this is what Sui DeFi composability actually looks like" demo.
- **Hooks for hackers:** design the liquidation path, bound LTV against worst-case Predict outcomes, expose a single PTB that opens the whole stack atomically.

---

## Frontends & consumer apps

Lower technical risk, high Demo-Day polish potential.

### 5. Telegram Quick-Predict Bot

Commands like `/up 70k 15m 100usdc` resolve to a `predict::mint`. Inline keyboard offers "redeem now / show PnL / share to group." Settlement triggers a DM with the result.

- **The pitch:** lowest-friction onboarding for non-crypto-native users. Bot creates a `PredictManager` on first use, faucets dUSDC behind the scenes.
- **Hooks for hackers:** group-chat tournaments, copy-trading another user's bot wallet, leaderboards inside a single chat.

### 6. Streaks & Leaderboard PWA

Daily binary picks ("BTC up or down by close"), per-user streaks, weekly prize pools. Gamified retention loop on Predict's mint/redeem flow.

- **Hooks for hackers:** NFT badges for streaks, social graph from on-chain manager-to-manager interactions, mobile-first install flow.

---

## Bots, keepers, and arbitrage

The "runs unattended for hours and looks impressive in the demo logs" category.

### 7. Vol-Arb Bot — Predict ↔ Polymarket

Back-solve Predict's implied vol from `OracleSVIUpdated` (or evaluate SVI params directly). Compare against Polymarket BTC option smile at the matching expiry. Trade the spread when it exceeds a threshold.

- **Stretch:** delta-hedge the binary on Hyperliquid perps so the bot's PnL is *pure vol edge*.
- **Why this is special:** single most realistic mainnet-day-one strategy AND a live stress test of the SVI feeder.
- **Hooks for hackers:** handle stale SVI gracefully, size by Kelly fraction, add a kill switch on feeder lag.

### 8. Settled-Redeem Keeper Network

Watches for settled oracles, scans the indexer for unredeemed positions, calls `predict::redeem_permissionless` in a single PTB to claim payouts on behalf of owners — splitting a tip from the payout.

- **The shape:** trivial to start, runs unattended, generates lots of low-friction testnet tx.
- **Hooks for hackers:** multi-keeper coordination so they don't collide on the same position, MEV-resistant submission, opt-in vs opt-out tipping policies.

---

## Analytics & developer tooling

For people who like making the invisible legible.

### 9. Predict Surface Studio

Live 3D volatility surface (strike × expiry → IV) streamed from `oracle::OracleSVIUpdated` events. Time-travel slider for replaying recent updates. Arbitrage-free checker that flags butterfly or calendar violations.

- **The pitch:** a recruiting tool for sophisticated traders to sanity-check the protocol.
- **Hooks for hackers:** side-by-side comparison vs Polymarket smile, alerts on smile shape change, embeddable widget for other Sui frontends.

### 10. PLP Risk Dashboard

Vault utilization, withdrawal-limiter token-bucket state, per-oracle exposure breakdown, "what-if" scenario simulator showing PLP PnL under a ±5σ BTC move.

- **The pitch:** directly addresses the "is PLP safe?" question that gates serious LP TVL.
- **Hooks for hackers:** historical drawdown replay, per-strike heatmap of vault inventory, exportable risk reports for institutional LPs.

---

## The 2.5-hour Day 2 build sequence

Regardless of which idea you pick, the timing is the same:

| Time | Step |
|---|---|
| 0:00 – 0:15 | Pick idea + read the relevant Move surfaces in `predict-testnet-4-16` |
| 0:15 – 0:30 | Confirm dUSDC arrived (submit Tally form NOW if you haven't) |
| 0:30 – 1:00 | Connect to Predict on testnet — read at least one market's SVI state via the indexer |
| 1:00 – 1:30 | Write one Predict transaction — `mint`, `supply`, or `redeem` |
| 1:30 – 2:00 | Build the smallest end-to-end flow for your chosen idea |
| 2:00 – 2:30 | Capture logs (bots/keepers) OR deploy frontend to Walrus Sites (consumer apps) OR write a simulation script (vaults) |

Pair up. One person on Move/contract side, one on TS/indexer side. Sync every 15 minutes.

---

## The Walrus × Predict pro move

If you finish early, add Walrus integration:

- **Vault** — store strategy parameters + historical state on Walrus, so the vault config is portable across redeploys
- **Frontend** — deploy the whole UI to Walrus Sites for the on-chain frontend signal
- **Bot** — log every decision + SVI reading at decision time to Walrus for an auditable track record
- **Analytics** — snapshot daily SVI surfaces to Walrus so your dashboard has long-term history without a heavy DB

Submissions that look strong on **multiple sponsor primitives** consistently score higher on Sui Primitives — and judges from both tracks see your project.

---

## What separates Day-2-good from submission-good

Day 2's goal: end-to-end happy path works on your laptop.

Submission goal (by June 21): demo URL, video, README, simulation results (for vault strategies), mainnet plan.

Between Day 2 and June 21:

- Deploy frontend to Walrus Sites (consumer apps + analytics)
- Map a SuiNS name
- Run your bot/keeper for **24+ hours** and capture logs (bots/keepers)
- **Run your simulation** against historical SVI data from the indexer (vaults — this is in the official minimum requirements)
- Record a 5-minute demo video (see [submission.md](submission.md))
- Write a real README — not "Tech stack: React, Node, Sui"
- Plan your mainnet day-one redeploy (mainnet *is* planned — your submission should anticipate it)

Don't ship Day 2's output as your submission. Ship Day 2's output **plus three weeks of polish**.
