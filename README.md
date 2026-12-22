# Stellar Hacks: Full Orbit — Soroban scaffold

A minimal, ready-to-build Soroban contract template for the
[Stellar Hacks: Full Orbit](https://dorahacks.io/hackathon/stellar-hacks-full-orbit/)
hackathon (DoraHacks). This scaffold is the starting skeleton: a `hello-world`
contract that builds with the Protocol 30 toolchain and is deployed once to
Stellar **testnet** as a working proof. Replace the `hello` function in
`contracts/hello-world/src/lib.rs` with your project logic.

- **Testnet only for this scaffold.** No mainnet, no real funds.
- **No secrets in this repo.** Never commit seed phrases, secret keys, `.env`
  files, or CLI identity files. The deploy identity lives only in the local
  Stellar CLI identity store (`~/.config/stellar/identity/`), outside the repo.

## Project structure

```text
.
├── contracts
│   └── hello-world
│       ├── src
│       │   ├── lib.rs      # contract: hello(to) -> ["Hello", to]
│       │   └── test.rs     # host-side unit test
│       ├── Cargo.toml
│       └── Makefile
├── Cargo.toml              # workspace; pins soroban-sdk (see below)
├── Cargo.lock
├── AGENTS.md               # agent/dev instructions for this workspace
└── README.md
```

## Prerequisites (exact versions used for this scaffold)

Build against **Protocol 30** (per the hackathon Resources tab):

| Tool | Version |
|---|---|
| Stellar CLI | 30.0.1 (`stellar --version`) |
| Soroban Rust SDK | 30.x — workspace pins `soroban-sdk = "30"` in `Cargo.toml`; `Cargo.lock` resolves it to 30.1.0. The upstream `stellar contract init` template pinned 29; it was bumped to 30 and builds unchanged. |
| Rust | 1.96.0, with the `wasm32v1-none` target (`rustup target add wasm32v1-none`) |
| Node.js | v24.22.2 installed (hackathon requires ≥ 22.12; not needed for this contract-only scaffold) |
| JavaScript SDK | 17.4.0 per Resources tab — not used yet (no frontend in this scaffold) |

Install the Rust target if missing:

```sh
rustup target add wasm32v1-none
```

## How to run

### 1. Build

From the repo root:

```sh
stellar contract build
```

Expected output tail:

```text
✅ Build Complete
    Wasm File: target/wasm32v1-none/release/hello_world.wasm (626 bytes optimized (original size was 660 bytes))
    Wasm Hash: 06af481534133ddf3e9084555bb4f24160df41a2eb3575d2cccd09ab3c025bec
```

The wasm artifact lands at `target/wasm32v1-none/release/hello_world.wasm`
(git-ignored; rebuild it locally). Host-side unit tests:

```sh
cargo test
```

### 2. Create a funded testnet identity (local only, never commit)

```sh
stellar keys generate full-orbit --fund --network testnet
stellar keys address full-orbit   # prints the PUBLIC address only
```

Friendbot funds the new testnet account automatically. The secret stays in
`~/.config/stellar/identity/full-orbit.toml` on your machine — do not copy it
into this repo, chat, or a `.env` you commit.

### 3. Deploy to testnet

```sh
stellar contract deploy \
  --wasm target/wasm32v1-none/release/hello_world.wasm \
  --source-account full-orbit \
  --network testnet \
  --alias hello-world
```

This prints the deployed contract ID (a `C...` address).

### 4. Invoke

```sh
stellar contract invoke \
  --send=yes \
  --id hello-world \
  --network testnet \
  --source-account full-orbit \
  -- hello --to world
# => ["Hello","world"]
```

(Add `--send=yes` to actually submit the read-only simulation as a
transaction; without it the CLI only simulates and prints the result.)

## Deploy evidence (testnet)

Proof that this scaffold was built and deployed once, so judges can verify it
without trusting this README:

- **Contract ID:** `CCMU66P3P7VP2W5IX464QVABDRYOY6O4PHAJTWRFHBLV4NLX2MZXTAWC`
  - Lab: https://lab.stellar.org/r/testnet/contract/CCMU66P3P7VP2W5IX464QVABDRYOY6O4PHAJTWRFHBLV4NLX2MZXTAWC
- **Wasm hash:** `06af481534133ddf3e9084555bb4f24160df41a2eb3575d2cccd09ab3c025bec`
  - Artifact: `target/wasm32v1-none/release/hello_world.wasm` (626 bytes, rebuilt locally via `stellar contract build`)
- **Deploy identity (public address only):** `GBGH5NLXACDEU65I5LZR6KUHXNCJ3XDK4LAUISLOVEIXORWJSQ32WF5C`
- **Transactions (testnet):**
  - Wasm upload: `8b5d2350b209b8278a9e0573b884715ea9d202913933174a5c4811faebca31ca`
  - Contract deploy: `94fb1c6296ba59b440dbe7f42c0701aa62dc8086a4449866546761be128c7b98`
  - Invoke `hello("world")` → `["Hello","world"]`: `7d6110eebc030b486e3633b4c9be45a0e588b87b7947dbe815da9514853f2de2`
  - Verify at https://lab.stellar.org/r/testnet/tx/<hash> or
    https://stellar.expert/explorer/testnet/tx/<hash>

## Status

Scaffold / work in progress: the `hello-world` contract is the unchanged
template sample. The real hackathon logic goes in
`contracts/hello-world/src/lib.rs` (add new contracts under `contracts/` as
additional workspace members if needed). Nothing here is mocked — the build,
deploy, and invoke above were run for real on testnet.
