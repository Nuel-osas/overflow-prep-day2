# Submission — DeepBook Predict track positioning

This is the **track-specific** companion to [Day 1's general submission tips](https://github.com/Nuel-osas/overflow-prep-day-1/blob/main/tips/submission.md) and [Day 3's submission checklist](https://github.com/Nuel-osas/overflow-prep-day3/blob/main/tips/submission-checklist.md). Read those first for the rubric, demo video structure, KYC, and mainnet timing. This file is the DeepBook-and-Predict-specific advice that builds on top.

---

## The track math, soberly

| | |
|---|---|
| **Track prize pool** | $70K total |
| **Breakdown** | $35K / $15K / $7.5K / $5K + $7.5K in honorable mentions |
| **Sponsor judges** | DeepBook team directly — they built the protocol |
| **Historical submission volume** | Low (newer track in 2026) |
| **Prize-per-submission ratio** | **Highest** of the four big tracks |
| **Registration** | Required on [Deepsurge](https://www.deepsurge.xyz/hackathons/b587dc0c-4cb8-4e63-ada5-519df38103bf) — confirm before submitting |

For serious teams who can ship a real Predict integration, this is the highest-EV track. Specificity wins — generic prediction-market UIs don't.

---

## Minimum requirements (from the official problem statement)

Quoted from the official handbook:

> - Integrate deepbook predict contract on testnet.
> - Work end to end if you are building a product, we will test the entire flow.
> - Have proper simulation result if you are building a vault strategy.

Read literally:

- **"Integrate deepbook predict contract on testnet"** — at least one transaction your code submitted that calls a Predict entry function (`mint`, `supply`, `redeem`, etc.). Reading the indexer alone *does not qualify*.
- **"Work end to end"** — a judge can click through your product without you driving the demo. Localhost-only flows don't qualify.
- **"Proper simulation for vault strategy"** — if you're submitting a vault, you need backtests against historical SVI data across multiple expiries, not just one happy-path mint.

These are **must-haves**, not nice-to-haves. Submissions that fail any of these get filtered before judging.

---

## Picking your primary track

Your project could plausibly enter:

- **DeepBook Predict** (the natural home if you used Predict at all)
- **DeFi & Payments** ($80K — bigger pool but heavily contested)
- **Agentic Web** ($62.5K — if your project includes an AI agent making positions)

Pick **one**. Decision framework:

| If your project's hero feature is… | Primary track |
|---|---|
| Novel market types, custom resolvers, structured products on Predict | **DeepBook Predict** |
| Trading infrastructure — bots, MM, analytics | **DeepBook Predict** (the protocol team are the judges; they love builders) |
| Agentic decision-making with autonomous positions | **Agentic Web** (mention Predict in README) |
| Payments / settlement flows that happen to use Predict downstream | **DeFi & Payments** |

When genuinely unsure between Predict and DeFi: **pick Predict.** The sponsor judges read every submission and the historical volume is lower.

---

## Three README sections that win on the Predict track

Beyond the standard README, include three sections **specifically for the Predict team's judges**:

### 1. "How we use DeepBook Predict"

```markdown
## How this project uses DeepBook Predict

- **Branch:** `predict-testnet-4-16`
- **Markets integrated:** [list specific markets / expiries you touched]
- **Predict primitives:** mint, supply, redeem_permissionless, etc. — which you used
- **SVI surface usage:** [did you read SVI? compute IV? trade against the surface?]
- **PLP interaction:** [did you supply, withdraw, hedge against PLP?]
- **Composability:** [did you compose with deepbook_margin or iron_bank?]
```

This section is what the DeepBook team will read first. Be specific. **Vague answers ("we used the SDK") score lower than specifics ("we read OracleSVIUpdated every 30s and computed IV at our target strike via cubic spline").**

### 2. "Simulation results" (vault submissions only)

If you're submitting a vault strategy, this section is **non-negotiable per the minimum requirements**:

```markdown
## Simulation results

We backtested this strategy against [N] historical BTC expiries from
[date range] using SVI data pulled from the Predict server indexer.

| Window | Strategy PnL | PLP-only PnL | Drawdown |
|---|---|---|---|
| Last 30 days   | +X%   | +Y%   | -Z%   |
| Last 90 days   | +X%   | +Y%   | -Z%   |
| Worst 7-day window | -X%   | -Y%   | -Z%   |

Methodology: [link to your simulation script, ideally in scripts/sim.ts]

Key assumptions:
- [List them — fees, slippage, oracle settlement gas, etc.]
- [Be honest about what your sim doesn't model]
```

### 3. "Mainnet redeploy plan"

Predict mainnet is planned, and the protocol team has explicitly stated:

> projects built during this hackathon are expected to redeploy on day one

So your README should outline:

```markdown
## Mainnet readiness

Predict mainnet launch is planned. Our day-one redeploy path:

- All addresses currently testnet-only (listed in deployment.md)
- Frontend already production-ready — same Walrus Site, just config swap
- Vault simulations include mainnet-fee assumptions
- Mainnet dUSDC equivalent (probably USDC) — we've identified the swap path
- ETA from mainnet launch to our day-one redeploy: [X hours/days]
```

**Acknowledging the day-one expectation honestly** is better than ignoring it. Judges award visible readiness.

---

## What the DeepBook team specifically rewards

Sponsor judges built this protocol. They notice signals other judges miss:

| Signal | Score impact |
|---|---|
| Used the SVI surface non-trivially (vs treating Predict as binary YES/NO) | **+10%** — this is the protocol's core innovation |
| Composed with `deepbook_margin` and/or `iron_bank` (mainnet stack) | +8% |
| Supplied PLP and built around the LP side (most teams ignore it) | +5% |
| Used `redeem_permissionless` to build keepers / MEV-aware tooling | +5% |
| Built a clean PTB that opens a multi-step position atomically | +3% |
| Respected the testnet branch (didn't waste time pulling `main`) | baseline |
| Wrote any custom Move on top of Predict (vault, manager, structured) | +5% |

These aren't published weights but they're what gets remembered in judge debriefs.

---

## "Real-world application" for prediction markets specifically

50% of your score. For Predict, the winning angle is **specificity + sophistication**:

### Works

- **Specific user + sophisticated structure**
  - "Sui DeFi users wanting downside hedges — PLP + crash insurance vault"
  - "LP managers running 3-protocol margin loops on mainnet"
  - "Quant teams pricing BTC vol against off-chain markets — vol-arb bot"

- **Builds for the LP side**
  - "First clean PLP risk dashboard for institutional LPs evaluating the protocol"

- **Solves real workflow pain**
  - "Telegram bot for retail users who'd never load a Web3 trading UI"

### Doesn't work

- **Generic "Predict UI"** — protocol team has a canonical UI. Yours won't beat it.
- **Polymarket clone** — wrong protocol assumptions (Predict is vol-surface, not event)
- **"YES/NO bets on anything"** — misses what Predict actually is
- **Token-pumping framing** — instant skepticism
- **No simulation for vault submissions** — fails the minimum requirements outright

---

## Honest things to put in the README

If your submission has gaps (most do), naming them is better than hoping judges miss them:

- "We did not implement liquidations against `deepbook_margin` — out of scope for v0"
- "Our vol-arb bot uses Polymarket prices via REST polling, not WebSockets — production would use streaming"
- "We've simulated against 30 days of historical SVI; mainnet behavior could differ as the surface matures"
- "Mainnet day-one redeploy depends on Predict mainnet launching by [date]; if delayed we will [alternate]"

Naming gaps signals that you understand the project's edges. Judges have seen too many demos that fall apart under scrutiny — your honesty is a competence signal.

---

## The shortest Predict submission checklist

- [ ] At least one real Predict tx on testnet (verified on Suiscan / `sui client object`)
- [ ] Project uses `predict-testnet-4-16` branch — confirmed in README
- [ ] dUSDC received via [Tally form](https://tally.so/r/Xx102L)
- [ ] Registered on [Deepsurge](https://www.deepsurge.xyz/hackathons/b587dc0c-4cb8-4e63-ada5-519df38103bf)
- [ ] README sections: How-we-use-Predict + (Simulation results, if vault) + Mainnet redeploy plan
- [ ] Demo video shows the Predict transaction landing on testnet
- [ ] Live demo URL (Walrus Site if possible)
- [ ] Submission track: **DeepBook Predict** (singular)
- [ ] Architecture diagram includes Predict + your custom components
- [ ] KYC eligibility confirmed for at least one teammate

If you can check 9/10, you're in the **top 10% of Predict submissions** before judges open any code.

---

## Join the DeepBook builder group

- [DeepBook Telegram (official builder support)](https://go.sui.io/ofw-deepbook-tg)
- [DeepBook on X](https://x.com/DeepBookonSui)
