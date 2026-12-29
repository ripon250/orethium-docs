# Orethium Build 17 · Native validator lab

Orethium and OTH are working names. Use disposable accounts on a trusted machine. This experimental release has no production approval, monetary value or independent security audit.

## Choose the network you want to run

| Mode | What runs | Where to start |
| --- | --- | --- |
| Standalone validator | Four or seven Rust processes, local authenticated peer connections, certified replay, durable votes and local JSON-RPC | Run the native exercise below. No Node.js process participates in consensus. |
| Application Devnet | Node.js website, wallet, explorer, gateway, miner pairing, pool, live events and original validators | Use the full source archive and the [local guide](../LOCAL-NETWORK.md). |
| Dual execution | Application network with a separate native execution check before each supported vote | Follow the [Build 16 setup](BUILD-16.md) with the current executable and digest. Use a fresh fixed committee. |

Each installation has its own keys, ledger and genesis. The native lab does not attach to an existing browser wallet database. Never copy keys or journals across installations. Keep an independently authenticated copy of the enrollment commitment and genesis hash. A pin learned only from an unknown service gives no assurance about its identity.

## Reproduce the local tests

From the full source checkout use stable Rust, Cargo and Node.js 24.21 or later. The standalone executable itself needs no JavaScript runtime. On Windows use the paths below. On other platforms omit the executable suffix.

```powershell
npm ci --ignore-scripts
cargo test --locked --release --manifest-path rust/Cargo.toml
cargo build --locked --release --manifest-path rust/Cargo.toml --examples --bin oth
node rust/node-interop.mjs rust/target/release/oth.exe
node rust/execution-interop.mjs rust/target/release/examples/native.exe
cargo run --locked --release --manifest-path rust/Cargo.toml --example throughput
```

The first exercise creates temporary encrypted identities. It starts independent processes, submits a signed payment through a follower, removes the first proposer or first two proposers, checks quorum loss, restores peers and submits a signed mining claim. It compares balances across all journals, rejects altered signatures, a wrong commitment and a corrupted journal, then removes only the temporary fixtures. The execution comparison checks JavaScript and Rust roots, proposer order and rejection of invalid batches. The benchmark times wallet signing, serial verification and parallel execution in memory. It excludes consensus, transport, block hashing and storage. Never report those figures as finalized network TPS.

## Operate persistent seats

1. Choose a new directory on local storage protected by the operating system. Use a nonadministrator account with access limited to that operator. Use a trusted secret manager that can pipe a high-entropy passphrase directly to a child process as one line of 20 to 1,024 bytes. Keep it out of arguments, command history, logs, source control and environment variables. The native tool refuses interactive terminal input for secrets.
2. Pipe the secret into `oth node init lab17 4 24000`. For seven processes replace 4 with 7. The command refuses to overwrite the directory. Save the returned public `commitment`, `genesis` and `network` separately. They have different roles. Enrollment binds consensus keys, transport keys, genesis and ports. Genesis pins the replay verifier. Network identifies signed actions.
3. In four separate terminals pipe the same secret into `oth node serve lab17/seat-1 COMMITMENT`, changing the seat number for each process. Replace COMMITMENT with the enrollment digest. Provisioning is a local development ceremony. Each file contains independent key material under one shared operator passphrase. A compromise of this host or that passphrase can affect every seat. Keep the treasury offline between tests.
4. Wait for the ready line from each process. Port 24000 is seat 1's peer port and 24010 is its local HTTP port. Both increase by one per seat. The RPC listener accepts only IPv4 loopback, an exact Host header and a small HTTP/1.1 subset. Browser-originated requests are refused. Keep all ports private. These services have no Internet access gateway or public abuse protection.
5. Read `oth_getHead` on each seat and compare tips. At genesis use sequence 1. For later payments query the treasury with `oth_getAccount` and add one to its committed nonce. Confirm the full mixed-case destination and amount on a trusted display. Pipe the secret into `oth node sign lab17/treasury COMMITMENT 1 RECIPIENT 1000000`. It writes a signed one-OTH test payment to stdout. The treasury is restricted to transfers. Never use a validator as a spending key.
6. Pipe that public JSON into `oth node submit 24010 GENESIS_HASH`. This operation takes signed input only. The client replays the pinned chain, prechecks the batch and verifies the matching certificate before returning progress. A concurrent proposal, timeout or interruption can leave the outcome unknown. Check the original transaction IDs in certified blocks before retrying. Preserve the exact signed bytes for recovery.
7. Stop a foreground process with Ctrl+C. Pipe the secret into `oth node inspect lab17/seat-1 COMMITMENT` to verify its archive offline. Restart with the original directory. Peers can catch up in groups of 128 blocks on startup, submission or `oth_sync`. Repeat sync and compare against a trusted independent head. A valid historical tip can still be stale.

## RPC and receipts

```powershell
$base = 'http://127.0.0.1:24010'
Invoke-RestMethod "$base/api/status"
$body = @{jsonrpc='2.0'; id=1; method='oth_getHead'; params=@()} | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$base/rpc" -ContentType 'application/json' -Body $body
```

Send one JSON-RPC 2.0 object with a nonnegative 32-bit integer id and an array of positional parameters. Use integer micro-OTH throughout. One OTH is 1,000,000 units.

| Method | Parameters | Result |
| --- | --- | --- |
| `oth_getHead` | `[]` | Local certified progress and proposer order |
| `oth_getAccount` | `[address]` | Head, available balance, stake, rewards, nonce and mined total |
| `oth_getSupply` | `[]` | Head, cap, issued quantity and decimals |
| `oth_getMining` | `[]` | Epoch, target bits, observed release budget and head |
| `oth_getBlock` | `[height]` | Genesis header at zero, then certificates and signed transactions |
| `oth_submit` | `[[signedTransaction, ...]]` | Locally committed certificate or an error |
| `oth_sync` | `[]` | Progress after validating available history |

Read paths include `/api/committee`, `/api/block/HEIGHT`, `/api/status` and `/api/account/ADDRESS`. These are local data views. Use `oth validate GENESIS_HASH` with OTH_PORT set to the seat's RPC port for an independent replay. The application gateway has its own API and WebSockets. Parsing, body size and connection limits apply. A signed transaction batch is capped at 3 MiB and 4,096 transactions, whichever boundary comes first. Actual hybrid signatures make the byte limit binding far sooner.

## Trust boundaries and failure handling

- A native transaction and validator vote require Suite 04. Each contains ML-DSA-65 and SLH-DSA-SHA2-192f over the protocol's domain-separated message. Both must verify. Compatibility tools for older data are separate. Enrollment pins each transport identity. The mesh requires TLS 1.3 with X25519MLKEM768 and AES-256-GCM. Both peers additionally prove possession of both signing keys over the TLS exporter, roles and enrollment. The transport identity alone cannot authorize a vote.
- Each identity file uses a fresh salt and nonce, Argon2id with 64 MiB, three iterations and one lane, and AES-256-GCM bound to enrollment and role. Security depends on the operator secret, operating system, dependencies and backups. Hybrid verification cannot guarantee safety against all future algorithms or implementation faults.
- A seat checks election and execution before durably reserving a proposal hash. It requires three distinct votes out of four or five out of seven. It verifies the proposed root, hash, votes and predecessor before persisting a certified successor. The append-only journal uses an exclusive writer lock, chained checksums and disk synchronization. Signed transactions are public. The journal is not encrypted.
- Missing, altered or partial journals stop service. Never truncate, delete or silently replace a reservation to restore availability. Do not clone a live voting identity. A complete rollback to a prior consistent disk image requires independent detection. If keys or history may have been rolled back, isolate the seat, compare trusted external records and provision a fresh disposable lab if integrity cannot be established. With conflicting reservations or inadequate evidence for a stale proposal the committee can stop. This build has no general Byzantine view-change recovery.
- Execution includes OTH payments and batches, staking, proof rewards, double-vote evidence, policy accounts, tokens, NFT and pool operations, grants, governance, commerce and publications. The contract interpreter supports the protocol's restricted WASM grammar. Conservative URL validation can reject some metadata. Differential tests sample supported paths. They do not prove equivalence for all histories. Enrollment is fixed. Dynamic committee handoff, snapshot bootstrap and multi-host operation remain outside the standalone lab.
- The mining cap remains one billion OTH, with 200 million issued at genesis. The remaining budget releases across 25 two-year eras. The first full claim is 3,802.570652 OTH. A reward requires a valid proof, an eligible time slot and a signed claim. A budget is not a guaranteed payout.

## Wallet and GPU downloads

The Windows Rust ZIP contains `oth.exe`, `oth_wallet.dll`, `oth-gpu.exe`, internal checksums and the binding guide. The SDK includes the Rust sources, Java, Swift and C# adapters, and ARM64 static developer libraries. See [device integration](../rust/mobile/README.md) for approval, key handling, linking and explicit GPU work. The Windows GUI apps use WebView2, Android APKs are debug-signed and iOS app downloads contain source. The bindings are optional developer components. Device integration, publisher signing and physical-device qualification remain separate work.

Only use trusted binaries. Verify the detached build catalog with `node tools/verify-downloads.mjs DIRECTORY` from a trusted checkout before running downloads. The catalog authenticates the listed bytes. It does not grant independent approval, establish platform signing or make these experiments suitable for real funds.
