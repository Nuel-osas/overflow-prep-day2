# DeepBook Sandbox — the tactical guide

The `deepbook-sandbox` repo gets you the entire DeepBook stack running on a local Sui validator in one command. Use it for development — your testnet wallet doesn't need to bleed gas to fix a typo.

---

## Setup

```bash
git clone https://github.com/MystenLabs/deepbook-sandbox
cd deepbook-sandbox
./scripts/setup.sh
```

What the script does:

1. Starts a local Sui node on `:9000`
2. Publishes the DeepBook v3 packages locally (new package IDs each run)
3. Creates a test pool (`SUI_USDC`)
4. Funds test accounts (`alice`, `bob`, `charlie`) with SUI, USDC, and DEEP

You'll see something like:

```
✓ Sui local node up on :9000
✓ DeepBook v3 packages published — 0x...
✓ Pool SUI/USDC created — 0x...
✓ Accounts funded: alice (0x...), bob (0x...), charlie (0x...)

Wallet config:  ~/.sui/sui_config/client.yaml
DeepBook pkg:   ./out/deepbook-package-id.txt
SUI/USDC pool:  ./out/pool-sui-usdc.txt
```

---

## CLI quick reference

The sandbox ships a `deepbook` CLI wrapping the SDK:

```bash
# place a limit bid as alice
deepbook order --pool SUI_USDC --side bid \
  --price 1.20 --size 100 --account alice

# match from bob's side
deepbook order --pool SUI_USDC --side ask \
  --price 1.20 --size 100 --account bob

# show the book
deepbook orderbook --pool SUI_USDC

# show alice's BalanceManager state
deepbook balance --account alice

# cancel an order
deepbook cancel --pool SUI_USDC --order-id 42 --account alice
```

The CLI is fine for sanity-checking your SDK code. Switch to the SDK as soon as you're building anything past `hello world`.

---

## Using the sandbox from TypeScript

The sandbox uses local package IDs that differ from testnet/mainnet. Point your `DeepBookClient` at the local node:

```ts
import { DeepBookClient } from "@mysten/deepbook-v3";
import { SuiClient } from "@mysten/sui/client";
import { readFileSync } from "fs";

const sui = new SuiClient({ url: "http://127.0.0.1:9000" });

const db = new DeepBookClient({
  client: sui,
  signer: aliceKeypair,
  env: "testnet",   // sandbox impersonates testnet
  address: aliceKeypair.toSuiAddress(),
  adminCap: readFileSync("./out/admin-cap.txt", "utf8").trim(),
  coins: {
    SUI: { address: "0x2::sui::SUI", type: "0x2::sui::SUI", scalar: 1e9 },
    USDC: {
      address: readFileSync("./out/usdc-package-id.txt", "utf8").trim(),
      type: `${...}::usdc::USDC`,
      scalar: 1e6,
    },
    DEEP: { /* same shape */ },
  },
  pools: {
    SUI_USDC: { address: readFileSync("./out/pool-sui-usdc.txt", "utf8").trim() },
  },
});
```

The sandbox's `./out/` directory is the canonical source for all addresses — read it programmatically, don't hardcode.

---

## Lifecycle commands

```bash
# stop the local node + clean state
./scripts/stop.sh

# fresh restart (wipes state, re-publishes)
./scripts/setup.sh

# tail the node logs
tail -f ./logs/sui-node.log

# check what's running
lsof -i :9000
```

---

## Common errors and fixes

| Error | Cause | Fix |
|---|---|---|
| `setup.sh: command not found` | Missing executable bit | `chmod +x scripts/setup.sh` and retry |
| `port 9000 in use` | Previous run didn't clean up | `./scripts/stop.sh`, then retry |
| `connection refused` from SDK | Sandbox not running | `./scripts/setup.sh` — and confirm the script printed `Sui local node up on :9000` |
| `package not found 0x...` | Sandbox restarted; package IDs rotated | Re-read `./out/deepbook-package-id.txt`; don't hardcode |
| `EBalanceManagerInvalid` | Using a testnet BalanceManager against the sandbox | Sandbox is a fresh chain — create a new BalanceManager via `deepbook balance --create --account alice` |
| `cannot find module @mysten/deepbook-v3` | Forgot to install in your own project | `pnpm add @mysten/deepbook-v3` |

---

## Sandbox vs live testnet

| | Sandbox | Live testnet |
|---|---|---|
| Setup time | 1 command, ~60 sec | Already up |
| Speed | Instant blocks | ~2-3 sec finality |
| Persistent | No (wipes on restart) | Yes |
| Address compatibility | New IDs each run | Stable |
| Costs | Free | Free |
| Predict module | Not yet — manually publish | Available on `predict-testnet-4-16` branch |
| Best for | Iterating on logic | Final integration testing |

Build against the sandbox while you're developing. Switch to live testnet for your final demo and submission.

---

## Worth bookmarking

- [deepbook-sandbox repo](https://github.com/MystenLabs/deepbook-sandbox)
- [Local Sui node setup](https://docs.sui.io/guides/developer/getting-started/local-network)
