# Orethium Devnet • Build 16

This experimental release adds an independent Rust state machine, validator checks, read RPC and mining tools. The full node and application runtime still run on Node.js 24.21 or newer. Use disposable test identities on an isolated machine. The original main network has never been activated.

## Choose the right mode

| Mode | What runs | What must be trusted |
|---|---|---|
| Standard local network | All existing applications with the four Suite 04 validators | Local node, enrolled identities and signed software |
| Native validation | Each validator also asks Rust to verify the proposed transition before reserving a vote. Rust checks the complete certificate before storage. | Same original signer and durable journal, plus the pinned local binary |
| Independent replica | Rust follows a four-seat or seven-seat chain from a known genesis, verifies every vote and re-executes supported blocks | An independently obtained genesis hash, the local binary and its execution rules |
| Native RPC | Rust supplies verified read results. The small Node HTTP listener handles loopback framing. | The local reader process and its pinned genesis |
| Paired miner | Native threads search for work. The unlocked wallet validates and signs claims. | The wallet and its explicitly authorized pairing session |

The native validator currently supports the OTH subset. This includes genesis, transfers, multi-recipient and staged payments, invoice checks, stake and unstake, participation and epoch rewards, reward claims, mining issuance, spending limits and escrow. The native reader rejects unknown transitions. It also rejects histories with unsupported policies or extensions. Use a separate fresh ledger for native testing. Keep the standard application profile for token markets, complex smart accounts, governance changes, publishing and WebAssembly.

The validator gate is optional at startup. Once enabled, a failed worker, an unsupported action or a state-root mismatch blocks the vote. There is no downgrade to one signature. A worker fault requires investigation and a restart from the complete journal. Pruned histories cannot be replayed in this mode. The normal validator keeps its private keys, vote lock, network transport and SQLite storage. A Rust child has no signing operation. The authenticated peer roster comes from the host. A historical certificate proves the identity of each voter but does not authenticate the order of the votes.

## Build and validate

Run from the full source root. Install stable Rust with Cargo. The SDK includes the Rust library and CLI sources. Cross-language tests also require the full node. In PowerShell:

```powershell
npm ci --ignore-scripts
cargo test --locked --release --manifest-path rust/Cargo.toml
cargo build --locked --release --manifest-path rust/Cargo.toml --bin oth --examples
$bin = (Resolve-Path rust/target/release/oth.exe).Path
& $bin help
$env:OTH_RUST_SHA256 = (Get-FileHash $bin -Algorithm SHA256).Hash.ToLowerInvariant()
node rust/execution-interop.mjs rust/target/release/examples/native.exe
node rust/miner-interop.mjs $bin
$env:OTH_RUST_VALIDATOR = '1'
node rust/validator-interop.mjs $bin
node rust/rpc-interop.mjs
```

For a prebuilt Windows tool, first verify the downloaded archive against the pinned signed catalog from trusted source with `node tools/verify-downloads.mjs DOWNLOAD_DIRECTORY Orethium-Rust-0.11.0-Windows-x64.zip`. Extract the verified executable to `rust/target/release/oth.exe` and compare its digest to the file supplied in that archive. Pin the verified digest in the operator environment before launch. Avoid writable shared directories. Use `rust/target/release/oth` on Unix after compiling locally. A pin stored alongside a binary is only useful after authenticating the package.

## Launch the guarded network

Use a separate directory and an unused port. Follow the root README for vault setup. On non-Windows hosts the vault requires a private passphrase. Never use real keys. These example values apply only to the current shell.

```powershell
$env:OTH_DATA = Join-Path $PWD 'data-local-native16'
$env:OTH_PORT = '19848'
$env:OTH_TESTNET_PORT = '0'
$env:OTH_PRUNE_EVERY = '0'
$env:OTH_RUST_VALIDATOR = '1'
npm start
```

Use an unpruned local mesh. The restricted standalone operator environment denies child-process creation. Keep its permission boundaries intact and use the pinned observer separately. Each local worker receives only the public genesis, proposal metadata and certified blocks over private pipes. The live guard verifies leader selection and the complete next state before the existing ML-DSA-65 and SLH-DSA-SHA2-192f signing calls. Keep a separate copy of the genesis hash from a trusted operator or enrollment record. A hash copied from the server under test cannot establish its identity.

## Independent checks and RPC

In another terminal set `OTH_PORT` to your source port, `OTH_GENESIS` to the 64 lowercase hexadecimal digits previously pinned, and `OTH_RUST_SHA256` to the verified digest. Validation of a large history can take time.

```powershell
$bin = (Resolve-Path rust/target/release/oth.exe).Path
& $bin validate $env:OTH_GENESIS
& $bin validate $env:OTH_GENESIS --watch
```

Stop the observer with Ctrl+C. Start the local JSON-RPC endpoint with:

```powershell
node tools/native-rpc.mjs $env:OTH_GENESIS 19848 19779
```

The optional source list accepts up to four comma-separated local ports backed by the same genesis. The verifier prioritizes height, verifies certified successors, rejects rollbacks and retains its verified state when changing source. A single available endpoint cannot establish whether a newer tip exists elsewhere. A server with no usable source returns an error. This does not create independent operators.

For a transport-free client run `oth rpc GENESIS_HASH 19848` and send one JSON object per line. For the HTTP adapter use `POST http://127.0.0.1:19779/rpc` with JSON, Content-Length, a numeric unsigned 32-bit identifier and a maximum request of 2,047 bytes. Browser origins and remote hosts are rejected. No method accepts a password, signing key or transaction.

| Method | Parameters | Verified result |
|---|---|---|
| `oth_getHead` | [] | Genesis, network, tip, state root, height, votes, transaction count and next seat order |
| `oth_getAccount` | [mixed-case OTH address] | The verified head and public balance, stake, nonce, mined amount and rewards |
| `oth_getSupply` | [] | The verified head, cap, issued amount and six decimals |

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:19779/rpc -ContentType application/json -Body '{"jsonrpc":"2.0","id":1,"method":"oth_getHead","params":[]}'
```

TypeScript integrations can import `NativeReader` from `sdk/native.ts` on Node 24 and use `new NativeReader(pin, 19779)`, then await `head()`, `account(address)` or `supply()`. The SDK checks the pin and rejects backwards or conflicting responses. The Rust process independently validates the ledger. An SDK client trusts its local HTTP process.

## Mining with a wallet

Start work only on a device you control. The CLI does not run in the background on startup. Use an offline work ticket or export an OTH-PAIR-1 file from your local wallet session. Restrict access to that file and revoke pairing after use. Do not place a private key or recovery phrase in a command or job file.

```powershell
& $bin proof job.json 2
& $bin mine pair.json $env:OTH_GENESIS 2
```

The offline solver supports OTH-WORK-1 and OTH-POOL-1/2 tickets. Paired CPU mining keeps refreshing work until stopped or revoked. The wallet controls payout authorization. Use Ctrl+C to stop the local process, then stop the pairing in the wallet. Reconcile the transaction in the explorer before assuming a reward was paid.

For a WebGPU integration, fetch a current job with `oth gpu-job PAIR_FILE GENESIS_HASH`. Store the returned JSON as UTF-8. Prepare a bounded dispatch using `oth gpu-job JOB_FILE START COUNT`. The existing browser GPU worker performs the device search. Check a reported solution with `oth gpu-verify JOB_FILE START COUNT SOLUTION` and return it to the paired wallet using `oth gpu-return PAIR_FILE GENESIS_HASH JOB_FILE START COUNT SOLUTION`. The Rust bridge validates work. It does not install a GPU driver.

## Review boundaries

This release is a Devnet experiment. Existing Android packages are debug builds and iOS packages are Xcode source. The mobile shells and website retain their existing application runtimes. The source includes a TypeScript reader. CPU work and GPU proof checks do not establish device-specific hash rates. Neither successful local consensus nor automated scans authorize public deployment.
