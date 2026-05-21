# Three build paths on DeepBook Predict

The Day 2 deliverable. Pick one of these and ship the smallest end-to-end version that works in 2.5 hours. Each is a real Overflow submission to the **DeepBook Predict track** ($70K pool).

---

## How to pick

| You are… | Pick |
|---|---|
| Backend / data engineer who likes pipelines | **A. New market type** with a novel resolver |
| Frontend dev who wants visible polish at Demo Day | **B. Analytics dashboard** |
| Quant-leaning or AI-curious builder | **C. Trading bot or agent** |
| First-time hackathon submitter | **B** — easiest to demo, lowest technical risk |

You can change later. But pick *one* path in the first 15 minutes — half the teams in any hackathon lose an hour debating direction.

---

## Path A — New market type with custom resolver

**Premise:** Polymarket exists. You're not going to win by re-doing US politics markets. You win by creating markets in a domain *no one has covered* with a resolver tailored to that domain.

### Examples that would score well

| Market type | Resolver design |
|---|---|
| Lagos rainfall ≥ X mm in July | DePIN weather sensors sign aggregated readings, market reads them via PTB |
| Sui dApp TVL crossing $X by July 31 | On-chain reader: market reads target dApp's TVL via Sui object at resolution time |
| AI benchmark score (MMLU-Pro for new Llama release) | 3 independent LLM judges read public benchmark, multisig outcome |
| Solana validator uptime in 30-day window | Cross-chain bridge reads, council resolves |
| Local FX rate (NGN/USD) on a specific date | Multiple Nigerian exchange APIs read, median-of-3 |

### Day 2 build

1. Create a Move module with a custom `resolve_with_evidence` function
2. The resolve function reads from a specific data source (oracle address, on-chain state, signed sensor data)
3. One end-to-end happy path: create market → mint tokens → trade once → resolve → redeem

Stretch: store the resolution evidence (sensor reading, screenshot, transaction proof) on **Walrus** so the resolver's reasoning is auditable forever.

### Why it scores

- 50% **Real-world application** — narrow, specific, identifiable users
- 20% **Technical implementation** — custom resolver design shows depth
- 15% **Innovation** — judges have not seen the exact market before
- 5% **Sui primitives** — Move + DeepBook + (optional) Walrus

---

## Path B — Analytics dashboard

**Premise:** Predict markets are useless without good data visualization. An indexer + frontend that surfaces implied probabilities, volumes, leaderboards, and P&L is what makes the protocol legible to retail.

### What to build

1. **Indexer** — Bun + SQLite. Polls DeepBook Predict's `MarketCreated`, `MarketResolved`, and DeepBook order events. Stores: markets, current implied probability, 24h volume, top traders by P&L.
2. **Frontend** — React + Vite, deployed to Walrus Sites. Lists markets, shows live order book per market, per-user P&L history.
3. **Optional realtime layer** — WebSocket from indexer → frontend so prices tick live.

This is essentially [lofi-yeti-indexer](https://github.com/Nuel-osas/lofi-yeti-indexer)'s pattern applied to Predict.

### Day 2 build

1. Clone the indexer pattern from Day 1's reference repos
2. Swap event type to DeepBook Predict's market events
3. One page: list of markets with implied probability + a click-through detail view

Stretch: deploy to Walrus Sites so judges see `yourdashboard.wal.app` not `localhost:5173`.

### Why it scores

- 50% **Real-world application** — actual traders need this to use Predict at all
- 20% **Technical implementation** — indexer + API + frontend is a real stack
- 10% **Polish & UX** — easy to make beautiful, easy to demo
- 5% **Sui primitives** — DeepBook + (with Walrus Sites) Walrus

This is the lowest-technical-risk path. If you finish early on Day 2, polish the visual and you're already submission-worthy.

---

## Path C — Trading bot or agent

**Premise:** Predict markets are inefficient on day one. An autonomous bot that takes advantage of mispriced markets is a working product.

### Two flavors

**C1. Pure arbitrage bot**

- Reads an off-chain probability source (sports API, polling aggregator, weather forecast)
- Compares to DeepBook Predict's implied probability
- If gap > threshold, places bid/ask to close it
- Closes position post-resolution

**C2. AI agent that takes positions on its beliefs**

- LLM reads the market question + news/context
- LLM emits a probability estimate
- Agent places bets when its estimate differs from market price
- Logs reasoning to **MemWal** so judges can audit the agent's thinking trail

### Day 2 build

1. Read an existing Predict market's state via SDK
2. Compute your "fair price" — for C1, fetch the off-chain feed; for C2, prompt an LLM
3. Place ONE trade based on the gap
4. Log the decision

Run the bot for 10+ minutes on testnet, capture logs, demo the logs.

### Why it scores

- 50% **Real-world application** — autonomous agents trading is exactly the Agentic Web narrative judges want
- 20% **Technical implementation** — orderbook + decision logic + LLM (for C2) is real engineering
- 15% **Innovation** — fewer than 5 teams will ship this; C2 specifically is novel
- 5% **Sui primitives** — DeepBook + (for C2) MemWal

**Day 3 cross-track angle:** C2 can submit to **DeepBook Predict track** AND be name-checked in **Agentic Web track**. Pick ONE primary, but mention the cross-track relevance in your README.

---

## The 2.5-hour build sequence

Regardless of path, the timing is the same:

| Time | Step |
|---|---|
| 0:00 – 0:15 | Pick path + read the relevant Move module |
| 0:15 – 0:45 | Connect to DeepBook Predict on testnet (via sandbox or live testnet branch) |
| 0:45 – 1:30 | Read at least one market's state — orderbook, implied probability |
| 1:30 – 2:00 | Write at least one transaction — `mint_outcome_tokens`, `placeLimitOrder`, or `resolve` |
| 2:00 – 2:30 | Stretch: Walrus integration, Walrus Sites deploy, or capture demo logs |

Pair up. One person on the Move/contract side, one on the TS/frontend side. Sync every 15 minutes. Anyone stuck > 10 minutes raises a hand.

---

## The Walrus × Predict pro move

If you finish path B or C with time to spare, add Walrus:

- **Path A:** store resolution evidence on Walrus, link the blob ID in the resolved-market state
- **Path B:** snapshot historical orderbook state to Walrus daily so your dashboard has long-term history without a heavy DB
- **Path C (especially C2):** log every agent decision + LLM reasoning to MemWal so the agent's track record is auditable

Each adds technical depth on a *second* sponsor track. Submissions that look strong on multiple sponsor primitives consistently score higher on Sui Primitives (5%) and Technical Implementation (20%) — and judges from both tracks see your project.

---

## What separates Day-2-good from submission-good

Day 2's goal: end-to-end happy path works on your laptop.

Submission goal (by June 21): demo URL, video, README, mainnet plan.

Between Day 2 and June 21:

- Deploy frontend to Walrus Sites
- Map a SuiNS name
- Record a 5-minute demo video (see [submission.md](submission.md))
- Write a real README — not "Tech stack: React, Node, Sui"
- Plan your mainnet path (Predict mainnet might not exist; that's a real concern to address in your README — say so honestly and outline the timeline)

Don't ship Day 2's output as your submission. Ship Day 2's output **plus three weeks of polish**.
