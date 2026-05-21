# Submission — DeepBook Predict track positioning

This is the **track-specific** companion to [Day 1's general submission tips](https://github.com/Nuel-osas/overflow-prep-day-1/blob/main/tips/submission.md). Read that first for rubric, demo video structure, KYC, mainnet 50/50 mechanics. This file is the DeepBook-and-Predict-specific advice that builds on top.

---

## The track math, soberly

| Track | Prize pool | Historical submission volume | Prize-per-submission |
|---|---|---|---|
| **DeepBook Predict** | $70K | Low (new track in 2026) | **Highest** of the four big tracks |
| DeFi & Payments | $80K | High | Mid |
| Walrus | $70K | Medium | Mid-high |
| Agentic Web | $62.5K | Growing | Mid |

DeepBook Predict is the **highest-EV track for serious teams** at Overflow 2026 — narrow surface area, fewer submissions, judges from the protocol team. If you have a real Predict integration, you're competing with maybe 30 teams, not 300.

That said: it's narrow on purpose. Generic "Polymarket clone" submissions get filtered out fast. **Specificity wins.**

---

## Picking your primary track

If your project uses DeepBook Predict for binary outcomes, you can technically submit to:

- DeepBook Predict (the natural home)
- DeFi & Payments (Predict IS DeFi)
- Agentic Web (if you have an agent component)

Pick **one**. Multi-entering dilutes your story; judges see you couldn't commit. Decision framework:

| If your project's hero feature is… | Primary track |
|---|---|
| The market itself — novel question types, custom resolvers | **DeepBook Predict** |
| Trading infrastructure — bots, MM, analytics | **DeepBook Predict** (still — judges love builders) |
| Agentic decision-making with positions | **Agentic Web** (mention DeepBook in README) |
| Payments / settlement flows beyond Predict | **DeFi & Payments** |

When in doubt, **DeepBook Predict** — sponsor is the protocol team, they read every submission.

---

## "Real-world application" — for prediction markets specifically

The 50% rubric weight. For Predict, judges have learned to spot what works vs what doesn't.

### Works

- **Narrow domain + specific user**
  - "Lagos farmers hedging rainfall risk with a parametric Predict market"
  - "DePIN sensor operators predicting their own uptime metrics"
  - "AI builders running benchmark prediction tournaments"

- **Verifiable resolution**
  - "Resolution uses on-chain readable data — no off-chain trust needed"
  - "Multi-source oracle (3 of 5 APIs + manual override) prevents single-point-of-failure"

- **Bridges to a real workflow**
  - "Market output feeds directly into a DePIN payment schedule"
  - "Trading bot's positions inform an insurance product"

### Doesn't work

- **Generic platforms.** "A prediction market for everything." Judges have seen this 50 times.
- **Casino-style framing.** "Bet on anything!" Reads as gambling, scares regulatory-minded judges.
- **No actual users named.** If you can't describe a real person whose problem this solves, your pitch is missing the 50%.
- **Token-pumping pitches.** "Our DPRT token will appreciate as more markets launch." Instant skepticism.
- **DeepBook UI without DeepBook depth.** A pretty frontend with no real orderbook engagement (no MMing, no novel order types, no analytics) reads as superficial use.

---

## The DeepBook-specific README sections

Beyond the standard README (problem → solution → demo), include three more for the DeepBook track:

### 1. "How we use DeepBook"

```markdown
## How this project uses DeepBook v3

- **Pool:** SUI_USDC (and any custom Predict markets we created — IDs in deployment.md)
- **BalanceManager:** users create their own via [link to setup script]
- **Order types:** limit orders (post-only and standard), market orders
- **Fee model:** opt out of DEEP fees — users pay in input asset for UX
- **Settlement:** atomic within a single PTB, no off-chain matching
```

Judges from the DeepBook team read this section first. Be specific.

### 2. "Resolution model"

If you built on Predict, the **resolution model** is what they'll grill you on most:

```markdown
## Resolution model

This project uses [single oracle | optimistic resolver | DePIN-attested | AI-verified | on-chain readable].

**Trust assumptions:**
- [List who can resolve and why they're trusted]
- [Failure modes: what happens if the resolver lies / dies / disappears]
- [Recovery: how disputed resolutions get fixed]

**Evidence stored:**
- [Link to where resolution evidence is stored — ideally Walrus blob IDs]
```

A submission with a clear resolution model section beats one with a clever UI and hand-waved resolution. Every time.

### 3. "Mainnet plan"

DeepBook Predict is **testnet-only as of June 21, 2026**. Your honest answer to "how do you ship to mainnet?" matters:

```markdown
## Mainnet readiness

DeepBook Predict is currently testnet-only. Our path to the August 27 mainnet deployment milestone:

- [Sui Foundation roadmap link — Predict mainnet target]
- We've validated against [N] markets on testnet over [period]
- On mainnet, we will [list specific actions]
- Total mainnet deployment cost estimate: ~$X in SUI/DEEP/WAL
```

Even if Predict mainnet doesn't ship by August 27, **acknowledging the timeline honestly is better than ignoring it**. Judges award honesty; they punish silence.

---

## What the DeepBook team specifically looks for

The protocol team are judges. They built DeepBook v3 and Predict. They notice:

| Signal | Score impact |
|---|---|
| Did you actually use the SDK, or just curl PTBs together? | +/- 5% |
| Did you handle BalanceManager lifecycle cleanly (create once, deposit, reuse)? | +/- 3% |
| Did you respect tick sizes, scaled integers, and partial fills? | +/- 3% |
| Did you write any Move code or just consume SDK? | +5% if yes |
| Did you implement a non-trivial resolver beyond `oracle: address`? | +10% |
| Did you compose with another Sui primitive (Walrus, Seal, MemWal)? | +5% |

These percentages aren't published but they're directionally what gets remembered in judge debriefs.

---

## Honest things to put in the README

If your submission has gaps (most do), naming them is better than hoping judges miss them:

- "We did not implement margin trading — out of scope for v0"
- "Our resolver assumes the oracle is honest; we don't have an optimistic dispute path"
- "We have not tested with > 1000 concurrent orders; production would require [X]"
- "Mainnet path depends on Predict mainnet launching by [date]; if delayed we will [alternate]"

This is **the opposite of a marketing pitch**. Judges have seen too many demos that fall apart under scrutiny — your honesty signals that scrutiny won't break the project.

---

## The shortest submission checklist for DeepBook Predict

- [ ] Live demo URL (Walrus Site preferred)
- [ ] 5-minute demo video (see [Day 1 submission tips](https://github.com/Nuel-osas/overflow-prep-day-1/blob/main/tips/submission.md#the-5-minute-demo-video--beat-by-beat))
- [ ] README sections: How-we-use-DeepBook + Resolution model + Mainnet plan
- [ ] At least one real Move tx submitted on testnet — link in README
- [ ] Track choice: DeepBook Predict (don't multi-enter)
- [ ] KYC eligibility confirmed for every teammate
- [ ] Architecture diagram including DeepBook + your custom components
- [ ] Repo URL public, working install instructions, no secrets in commits
- [ ] Optional but impactful: Walrus integration somewhere, Walrus Site frontend

If you can check 8/9, you're in the **top 10% of Predict submissions** before judges open any code.
