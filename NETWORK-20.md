# Orethium network operating guide

**Local release 0.11.0 · Build 22 clients · Test assets only**

For development, install Node.js 24.21.0 with SQLite and support for both signature families. From the extracted source directory run `npm ci --ignore-scripts`, `npm run lint:prepare`, `npm run lint:verify` and `npm run typecheck`. The packaged server and prebuilt web client also run with the stock compatible Node runtime. Keep test keys away from valuable funds.

## Start locally

| Task | Command | What to expect |
| --- | --- | --- |
| Start the four-seat devnet | `npm run preview -- --pool` | [Development network](http://127.0.0.1:19748/network#continuity), reader on 19749, pool viewer on 19849 |
| Add the seven-seat pilot | `npm run preview:testnet` | [Testnet health](http://127.0.0.1:19748/network?net=testnet#continuity), [test wallet](http://127.0.0.1:19748/wallet?net=testnet), [faucet](http://127.0.0.1:19748/faucet?net=testnet), [batch payments](http://127.0.0.1:19748/payments/batch?net=testnet) and [explorer](http://127.0.0.1:19748/explorer?net=testnet) |
| Rehearse a shutdown | `npm run continuity` | Fresh homes and keys. Signs payments, checks a worker reward and recovers a quorum. Removes its own temporary homes on exit |
| Verify a browser payout | `npm run test:continuity-ui` | Chrome creates and restores an encrypted test wallet, then verifies balances and a signed payout on an isolated network |
| Run a mirror | `npm run mirror -- serve` | Configure the data directory, trusted genesis and providers first |
| Check source for review | `npm run review:source` | Prints the source manifest digest. External statements require their own pinned reviewers |

Use separate terminals. Keep a running network in the foreground. The preview testnet starts seven independent processes on one host, funds a temporary 10,000 OTH test dispenser and stops the first process. Each click on **Request 100 test OTH** signs a payment from the dispenser. All balances and enrolled keys in this demonstration disappear when the process exits. The devnet retains its own files. The two network profiles have separate genesis hashes and installation IDs. Their wallet transaction encoding still uses the original chain identifier for compatibility. The signed action contains the profile-specific network ID. Seven-seat committees use an additional testnet domain for that ID. The same signed payment cannot be applied to both ledgers.

The site uses the [local testnet bridge](API.md#local-testnet-bridge). The pilot gateway listens on loopback port 19760 by default. Its independent archive uses 19759. Leave both ports free when starting the pilot. The site on port 19748 keeps its first accepted pilot identity until it exits. If you restart the disposable pilot, first check the new genesis against the launcher output, update the optional `OTH_TESTNET_GENESIS` pin, then restart the main preview and reload the site. A failed pilot check leaves the devnet available.

For a persistent private deployment, use [the operator ceremony](network/COMMITTEE.md). Never reuse a validator home, a treasury key or a desktop wallet across installations. Confirm the 64-character lowercase genesis and plan pins with separate operators. This release has no authorized mainnet profile.

## The twenty workstreams

| # | Capability | Local behavior and limits |
| --- | --- | --- |
| 1 | Validator memory | Eight recent signed blocks plus genesis by default. Account state, indexes and explicit exports still grow. |
| 2 | Pruning | Supervised validators can prune only after the designated archive copies pass checks. Standalone operator journals keep full history. |
| 3 | Recovery | Checkpoint state roots and quorum certificates are checked on restart. Missing blocks replay sequentially from peers. |
| 4 | Compact storage | New journals encode proposals, transaction lists and blocks in binary. Existing JSON remains readable. Older clients cannot read new records. |
| 5 | Payment batching | One owner may sign a complete payout list. The gateway also groups disjoint signed transfers without merging their authorizations. |
| 6 | Network separation | Devnet and isolated testnet have distinct enrollment, storage and transaction bindings. Mainnet remains disabled. |
| 7 | Independent operators | Separate encrypted keys, signed enrollment cards and replacement ceremonies. Admission requires agreement. Open validator admission is pending. |
| 8 | Committee size | Three of four or five of seven. Changing size currently requires a new network. Rotation can replace signers at the existing size. |
| 9 | Multiple RPC providers | Full nodes and mirrors can follow multiple explicit sources with local verification. Operator APIs stay on loopback. |
| 10 | Wallet continuity | The gateway wallet uses a local replica, reconciles IDs and can change operator endpoints. The local wallet origin still has to be reachable. Offline device apps remain offline. |
| 11 | Independent pools | A separate operator can use the gateway as its node. Workers have distinct credentials. Private mutual TLS and signed pool settlement are supported. |
| 12 | Full and archive nodes | The mirror CLI runs in full, archive or pruned mode. Archive mode also reconstructs historical states. |
| 13 | Explorer and indexer | Each mirror serves a self-hosted explorer, address activity index, credits, verified receipts, RPC and events. |
| 14 | Community snapshots | Import a complete snapshot only after verification against a trusted genesis. The JSON exchange format is capped at 256 MiB. |
| 15 | Service rewards | A sponsor escrows existing OTH for a named operator and evidence digest. Voters decide payment. No automatic service metering or additional issuance. |
| 16 | Governance | Stake snapshots, voting and delayed execution can raise the testnet payout cap. Changes are limited to implemented rules. |
| 17 | Execution | Independent transfers share certified blocks and can use parallel validation. Large single-owner payouts use grouped atomic instructions. Independent-host load limits remain unmeasured. |
| 18 | Shutdown rehearsal | The local drill removes the founding validator, then another proposer, checks quorum loss and checks recovery. One computer cannot demonstrate independent hosting. |
| 19 | Git and releases | A reviewed source allowlist, repeatable source ZIP, local Git repository preparation and read-only CI workflow are included. Remote publication requires an authorized repository. |
| 20 | External review | The source tool verifies statements from two pinned hybrid identities. No external audit or approval is included. |

See [validator storage](network/HISTORY.md), [mirror operations](network/MIRRORS.md), [operator handoff](network/HANDOFF.md), [the shutdown report](evidence/continuity.json), [browser rehearsal](evidence/continuity-ui.json) and [the payout measurement](evidence/payouts20.json).

## Connect a gateway to existing operators

The wallet gateway supports the founding committee and approved replacement committees of the same size. Supply distinct loopback origins for the operators. For remote operators, provide independently authenticated private tunnels that preserve their configured API ports. Never proxy the validator control service onto the public internet. The example below assumes three such local listeners are already available.

```powershell
$env:OTH_PROFILE = 'testnet'
$env:OTH_GENESIS = Read-Host 'Approved genesis hash'
$env:OTH_PLAN_PIN = Read-Host 'Approved enrollment pin'
$env:OTH_GATEWAY_DIR = Join-Path $HOME 'OrethiumGateway'
$env:OTH_GATEWAY_PORT = '19760'
$env:OTH_OPERATORS = 'http://127.0.0.1:30101,http://127.0.0.1:30102,http://127.0.0.1:30103'
npm run gateway
```

The local gateway stores verified history beneath the selected profile and genesis. Choose at least two providers on separate hosts. Each must serve the enrolled network and plan. The gateway accepts only unmodified HTTP loopback origins with explicit ports. The mirror verifies the genesis allocation, block contents, transaction signatures, state transitions and quorum votes before committing a new tip. The local operator configuration and the origin serving the wallet are trust boundaries. Compare their pins independently.

### Restart after a committee replacement

1. Complete the [offline handoff](network/HANDOFF.md). Confirm the original genesis hash, active plan fingerprint, checkpoint height, hash and incoming identities with independent operators. Stop the previous gateway before reopening its directory.
2. Keep `OTH_GENESIS` and the profile unchanged. Set `OTH_PLAN_PIN` to the approved successor fingerprint and `OTH_OPERATORS` to the new endpoints. Run `npm run gateway` again. A fresh directory also works if a provider holds the entire chain. One plan is selected per launch. The gateway never discovers a replacement automatically.
3. Compare `/api/status` generation, height and tip with the operators. Compare `/api/committee` pin and keys with the approved enrollment. Check `/api/providers` before submitting a transfer. Receipts and credits use the signing committee at each height. At the handoff height itself, the outgoing committee signed the block.

The full mirror verifies the local operator's signed `/lineage`, all incoming approvals, three of four or five of seven retirement votes, and each historical transition, including any required stake mandate. It records the manifest in its SQLite database and replays the transition on restart. Protect this directory because the manifest contains private network routes. The gateway serves public keys, generation and plan fingerprint only. The local limits are 16 MiB of lineage, 10,000 blocks through the final transition and 256 MiB for the replay prefix. Use operator archives for backups after rotation. The original community snapshot format cannot express transitions.

### Verify a payment with a rotated committee

The JavaScript SDK can verify a signed handoff independently. Obtain the operator's JSON `/lineage` on its protected loopback interface and keep the file private. Pass the original genesis pin, independently approved current plan pin and manifest to `streamTransfers`, `streamPayouts` or `certifiedBlock`. The SDK fetches and replays the prefix through the final transition before accepting a new signing committee. If the manifest or trusted plan pin is missing, compact verification stops. Applications should reconcile existing transaction IDs before signing again.

```js
import { readFile } from 'node:fs/promises'
import { certifiedBlock } from './sdk/light10.mjs'

const lineage = JSON.parse(await readFile(process.env.OTH_LINEAGE_FILE, 'utf8'))
const trust = { pin: process.env.OTH_GENESIS, planPin: process.env.OTH_PLAN_PIN, lineage }
const result = await certifiedBlock({
  ...trust, origins: ['http://127.0.0.1:19760'], height: 1
})
console.log(result.block.hash)
```

For offline verification, save the original committee response as `data`, the signed `lineage`, and full `blocks` from height one through the last handoff. Call `await verifyHandoff({data, pin, planPin, lineage, blocks})` in `sdk/light10.mjs`, then pass the returned object directly as `committeeData` to `verifyArchive`. On reload, repeat verification before use. The browser pilot and fixed-committee clients still require their original validator set. Use the verified SDK or transition-aware operator reader for a rotated installation.

| Operation | Endpoint | Meaning |
| --- | --- | --- |
| Health | `GET /api/status` | Profile, genesis, tip, connected flag, current source, queue statistics and payout cap |
| Routing | `GET /api/providers` | Operator numbers, local endpoint indexes and observed readiness |
| Proof | `GET /api/committee`, `GET /api/block/HEIGHT` | Genesis, public keys and the complete certified block |
| Compact proof | `GET /api/compact/HEIGHT` | Lossless OCB1 frame |
| Account | `GET /api/account/ADDRESS` | Verified local account, including balance and nonce |
| Payment | `GET /api/transaction/ID`, `GET /api/credits/HEIGHT` | Receipt and paged recipient credits |
| Writes | `POST /api/simulate`, `POST /api/submit` | JSON object with a txs array. Requires X-OTH-Local from the local session. Maximum 1 MiB and 64 transactions per request |
| Integration | `POST /api/rpc`, `WS /api/events` | Session-protected JSON-RPC, plus read-only update hints |

A gateway can queue separate one-transfer requests for 16 milliseconds and combine up to 16 with disjoint participants. Each keeps its own ID, signature pair and nonce. A grouped caller receives its own transaction, position and full transaction count. Fetch the complete certified block for independent verification. Payout lists retain their explicit atomic boundary. During uncertain delivery, the gateway checks the verified ledger before forwarding identical signed bytes to another eligible operator. Check the original IDs before making any new payment. A provider outage can delay confirmation. A quorum failure stops new writes.

## Payments and infrastructure grants

Use [Batch pay](http://127.0.0.1:19748/payments/batch) for CSV distribution from one address or [testnet batch payments](http://127.0.0.1:19748/payments/batch?net=testnet) to rehearse with the founding validator offline. The devnet measurement used four votes per block and 64 credits of 1,000 micro-OTH each. It measured 16,850,927 serialized bytes over 64 blocks, 4,355,613 bytes over four grouped blocks and 268,682 bytes for one multi-recipient block. Savings of 98.41% apply to the first and last cases. An OTH transfer stream from unrelated senders cannot share a wallet signature. Count credits and transactions separately. The benchmark excludes backups, network traffic and SQLite overhead.

The local devnet supports 2,048 distinct recipients per payout. The isolated testnet starts at 512. Sign an `upgradePayouts` action with title and summary, vote with `voteChange`, and call `executeChange` after seven days of voting and two days of review. Two thirds of total snapshot stake must approve. The new cap applies in the next block. The JavaScript SDK chooses the current group size for `streamPayouts`, up to 32 signed parts with a trusted genesis pin. Callers should check for pending plans and final payment status.

Use [Council actions](http://127.0.0.1:19748/decisions) to sponsor an archive, RPC, pool, explorer, snapshot or validator service. The action is `fundService` with fields title, summary, role, evidence, to and amount. The evidence field holds the lowercase SHA-256 of a report shared with voters. Each proposal requires an active stake snapshot. A majority of votes with at least one third participation releases the reserved amount after review. Otherwise execution refunds it. Anyone can submit execution once. Evaluating service quality and operator independence remains a human decision.

For a new pool configure `OTH_POOL_NODE` to the local gateway origin. Use an independent encrypted pool directory and follow the [worker enrollment and settlement guide](pool/README.md). Only the temporary demonstration has a test dispenser. The gateway never starts a miner. Existing pool payment, miner consent and stop controls still apply.

## Build, GitHub and independent review

Start with a clean extraction of the checked source ZIP. Keep operational data outside it. In PowerShell 7 run the following with a new external output path.

```powershell
./release-tools/build.ps1 -OutputPath "$HOME/Orethium-rebuilt.zip"
Get-FileHash "$HOME/Orethium-rebuilt.zip" -Algorithm SHA256
npm run review:source
```

The source builder uses a reviewed file list and fixed entry dates. Rebuild from the same bytes and PowerShell compression runtime before generating new evidence. The application manifest and the complete ZIP have separate digests. The local build catalog binds each download to its hash and a hybrid signature. Verify it with `node tools/verify-downloads.mjs`. Windows executables lack Authenticode signing, Android APKs are debug signed and the iOS packages contain source projects. Byte reproducibility of native binaries is a separate task.

The GitHub workflow uses read-only permissions and commit-pinned actions. Test it in a private repository after reviewing repository visibility, ownership, redistribution rights and branch protection. Never stage a working node directory. Publish release artifacts separately after platform signing and independent operator review. The CI file has not been run on GitHub.

A reviewer independently rebuilds the manifest, evaluates the source and hashes a complete report. Their own offline suite 04 signer signs `reviewBytes(subject,report)` from `tools/source-bundle.mjs`. Here subject is the lowercase source manifest hash, report is the lowercase SHA-256 of the report file and publicKey and signature use canonical Base64. Supply a JSON array of two records with exactly publicKey, report and signature. Pass the JSON file followed by two independently obtained SHA-256 pins of the raw reviewer public keys to `node tools/source-bundle.mjs`. The checker verifies both components of each signature, rejects repeated reports and keys, and excludes the build identity. Read both reports and independently confirm identity, scope and remediation. A valid statement alone never authorizes deployment.

## Before an independent launch

Distribute a quorum across real operators, providers and regions. At most two of seven seats may depend on any single failure domain for the demonstrated outage tolerance. Test loss of the founder's entire infrastructure, including endpoints, release hosting, DNS and network bootstrap. Arrange multiple approved archive sources, a replacement plan for keys and treasury access, external audit and independent fund controls. Measure sustained finality, tail latency, recovery time, peak memory and disk use under realistic traffic before setting service objectives. The original four-seat preview shares one host, and the disposable seven-seat test also shares one host. Neither is a public chain.
