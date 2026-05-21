# overflow-prep-day2

**Companion repo for Day 2 of *Building for Sui Overflow 2026* at SuiHub.**
Topic: **DeepBook v3** + **DeepBook Predict** — the $70K prediction-markets track.

The tactical reference. Slides set the architecture; these tips give you the commands, code snippets, BalanceManager gotchas, resolver design framework, and the three-build-path decision matrix that the deck doesn't have room for.

---

## What's in here

| File | When to read it |
|---|---|
| [`tips/deepbook-v3.md`](tips/deepbook-v3.md) | Pools, BalanceManager, the DEEP fee model, TS SDK patterns, errors |
| [`tips/sandbox.md`](tips/sandbox.md) | One-line local DeepBook stack, debugging the matching engine, faucet quirks |
| [`tips/deepbook-predict.md`](tips/deepbook-predict.md) | Binary-outcome markets, the Predict Move module, resolution design, oracle patterns |
| [`tips/build-paths.md`](tips/build-paths.md) | Three viable Predict hackathon builds, the Day 2 timed sequence, the Walrus×Predict pro move |
| [`tips/submission.md`](tips/submission.md) | DeepBook-track positioning, real-world-application narratives that win, what NOT to pitch |

---

## Prereqs

If you did Day 1, you already have Sui CLI, Node 20+, pnpm, and a funded testnet wallet. Add:

```bash
# Docker (for the deepbook-sandbox)
brew install --cask docker

# DeepBook sandbox — the full local stack
git clone https://github.com/MystenLabs/deepbook-sandbox
cd deepbook-sandbox && ./scripts/setup.sh

# DeepBook TypeScript SDK (you'll add this to your build later)
pnpm add @mysten/deepbook-v3
```

Fund testnet:

```bash
sui client switch --env testnet
sui client faucet              # SUI for gas
# You'll mint DEEP locally for fees inside the sandbox.
```

---

## Day 2 outcome

You walk out with a working **DeepBook Predict integration** on testnet. One of three flavors:

| Path | What you ship |
|---|---|
| **A. New market type** | A binary market for a domain no one has covered (sports, DePIN sensors, AI benchmarks) with a tailored resolver |
| **B. Analytics dashboard** | Indexer + frontend exposing live Predict market data — implied probabilities, volume, P&L |
| **C. Trading bot or agent** | Strategy that arbitrages between Predict and an off-chain price, or an AI agent taking positions on its beliefs |

All three are real submissions to the **DeepBook Predict track**. See [`tips/build-paths.md`](tips/build-paths.md) for the picking-the-right-one decision framework.

---

## After the workshop

- Day 3 is **open lab** — bring whatever you built today, get senior-level critique before June 21
- Cross-reference [Day 1's submission tips](https://github.com/Nuel-osas/overflow-prep-day-1/blob/main/tips/submission.md) for general Overflow mechanics (rubric, demo video, KYC). [`tips/submission.md`](tips/submission.md) in this repo focuses on DeepBook-specific positioning.

---

## Links

- [DeepBook v3 docs](https://docs.sui.io/onchain-finance/deepbook)
- [DeepBook sandbox](https://github.com/MystenLabs/deepbook-sandbox)
- [DeepBook TS SDK](https://sdk.mystenlabs.com/deepbook)
- [DeepBook Predict (testnet branch)](https://github.com/MystenLabs/deepbook-v3/tree/predict-testnet-4-16)
- [Day 1 repo](https://github.com/Nuel-osas/overflow-prep-day-1) — Walrus + Seal + MemWal

## License

Apache-2.0.

## Credits

Built by [@minting_ruru](https://x.com/minting_ruru) as a Sui Dev Ambassador deliverable for SuiHub Lagos. Patterns drawn from production work on GiveRep, KrillTube, and gas.3mate.io.
