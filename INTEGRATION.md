# Orethium 0.11.0 · Developer integration guide

[Payment requests](sdk/connect.mjs) · [Python and PHP](sdk/CLIENTS.md) · [Commerce API](ledger/COMMERCE.md) · [Signed merchant notifications](exchange/notify.md) · [Compact blocks](network/COMPACT.md) · [Workflow map](FEATURES-10.md)

This release runs a local network for test assets. The full node owns a treasury signer and launches four validators on the host. The optional reader checks that history independently in a separate process. Each new installation creates its own genesis. A second fresh installation creates a different chain even when its chain ID is identical.

[API reference](API.md) · [SDK](sdk/index.mjs) · [TypeScript](sdk/index.d.mts) · [Exchange adapter](sdk/exchange.mjs) · [Integration test](test/integration08.test.mjs) · [Mining protocol](pool/README.md) · [Review](REVIEW.md)

## Local services in 0.11.0

The full node documents 43 paths. Two mining endpoints are available only on the node. `POST /api/mining/session` lets the signing wallet manage temporary pairings. `POST /api/mining/worker` lets a paired device request public work and return a candidate proof. A worker cannot sign a transaction. See [device setup](LOCAL-NETWORK.md#pair-a-test-device) and [the signing workflow](README.md#mine-test-oth).

See the [market and download changes](FEATURES-11.md#data-access) and [merchant gateway](API.md) for invoice reconciliation, expiry rules and the current API schema.

For the integrated [preview launcher](README.md#start-the-local-preview), run `node tools/preview.mjs --pool`. Operations shows the reader tip and the pool viewing endpoint. Skip the separate commands below when these services are already running.

The [standalone operator reader](network/PRIVATE-HOSTS.md) also works with a separately enrolled validator. It checks the approved plan pin and genesis hash before serving the Explorer on loopback. If the source loses quorum or goes stale, pause deposit processing.

The [exchange CLI](exchange/README.md) provides watch-only SQLite indexing, atomic block checkpoints, internal delivery tagging and independent reconciliation. For each receiving policy create a new private database. A changed policy, history or genesis must be investigated before restarting.

## 1 · Run the RPC and Explorer separately

Use Node.js 24.21.x with the required post-quantum algorithms and SQLite. Extract the source ZIP and open the orethium directory. The packaged browser and server have their runtime bundles. Use npm ci in a development copy for the build and test tools.

On Windows, the default vault is tied to the current Windows account. On other systems set OTH_KEY_PASSWORD privately with at least 16 characters before first launch. Reuse that secret on restart. See [launch and restore](README.md#launch) before moving or replacing an existing directory.

```sh
node server.mjs
```

Open [the full Explorer](http://127.0.0.1:19748/explorer). The standalone ZIP uses `data-local-v12` for the `OTH/EMISSION/3` network. Keep previous installation data separate. For the second process use the genesis hash recorded by your trusted operator. For a fresh personal network, these commands read the public hash from the local initialization record. If using OTH_DATA, point to the same private directory. Never distribute the directory.

```powershell
$env:OTH_GENESIS = (Get-Content ./data-local-v12/network/committee.json -Raw | ConvertFrom-Json).genesis
node services/reader.mjs
```

In a POSIX shell the equivalent for that default standalone installation is

```sh
export OTH_GENESIS="$(node -p "require('./data-local-v12/network/committee.json').genesis")"
node services/reader.mjs
```

The [reader](http://127.0.0.1:19749/explorer) has a separate [OpenAPI document](http://127.0.0.1:19749/api/openapi.json). OTH_UPSTREAM selects an IPv4 loopback HTTP origin, default port 19748. OTH_READER_PORT defaults to 19749. The reader checks the genesis allocation, enrolled suite 04 keys, quorum, transaction execution, accounting and chain tip. It polls every 1.5 seconds and rebuilds its in-memory index on restart. It retains the last verified view during an outage. Require connected to be true in /api/status before using that view as current. Operating the reader confers no validator role.

Both services bind to 127.0.0.1. The full node's POST requests require the local header described in [API.md](API.md). The reader accepts only read methods at POST /api/rpc, with no session header. Other POST routes are disabled. Keep both behind the local trust boundary. For any public deployment, design a separate authenticated, resource-limited gateway and independently review the serving and storage model first.

## 2 · Add OTH and token holdings to another wallet

Orethium has a native transaction format. A wallet needs an Orethium adapter with compatible signing and serialization. Selecting an EVM RPC or adding a contract address does not implement this protocol. Preserve mixed case in every OTH address. Validate the complete value with validAddress. Bind each configured account to a trusted genesis hash and the network digest. Use the full asset ID for identity, even for two assets displaying the same ticker on different networks.

| HTTP GET | JSON-RPC | Application use |
| --- | --- | --- |
| /api/network | oth_network | Chain metadata, genesis pin, address rules, signature suite and service paths |
| /api/assets | oth_assets | OTH and issued fungible tokens, optional symbol filter and market identifier |
| /api/portfolio/{address} | oth_portfolio | Spendable and staked OTH, available and locked token quantities, collectible count and nonce |
| /api/credits/{height} | oth_credits | Explicit delivery legs in a certified block, optional recipient address filter |
| /api/quote/{symbol} | oth_quote | Unsigned native swap action with minimum output and expiry |

RPC accepts named parameters including address, height or symbol where they appear in a path. Use integer base units throughout. OTH and fungible tokens have six decimals. One OTH equals 1,000,000 units. The three paginated integration methods use offset 0 and limit 50 by default. Limit accepts 1 through 100. Follow nextOffset until null. For portfolio use tokens.nextOffset. Restart pagination when the tip differs between pages.

Save this read-only example as a .mjs file in the project directory. Provide OTH_GENESIS and a public OTH_ADDRESS in its environment. A reader connected to a trusted node is required.

```js
import { Orethium, validAddress } from './sdk/index.mjs';
const node = new Orethium('http://127.0.0.1:19749');
const address = process.env.OTH_ADDRESS;
if (!address || !validAddress(address)) throw Error('Check the receiving address');
const info = await node.network();
if (!info.readOnly || info.genesis !== process.env.OTH_GENESIS) throw Error('Untrusted source');
const status = await node.status();
if (!status.connected) throw Error('Reader is offline');
let offset = 0;
const assets = [];
do {
  const page = await node.portfolio(address, {offset});
  if (page.network !== info.network || page.tip !== status.tip) throw Error('Refresh from the first page');
  if (!offset) assets.push(page.native);
  assets.push(...page.tokens.items);
  offset = page.tokens.nextOffset;
} while (offset !== null);
console.table(assets.map(({id, liquid, balance}) => ({id, liquid, balance})));
```

The web wallet refreshes holdings and activity from finalized state. Subscribe with node.events(handler) at /api/events. A full node reports ready, block and validator events. The reader reports ready, sync and offline. Treat these as refresh signals. After disconnection, recheck the network, reconnect, then replay any missing heights before advancing your saved cursor. WebSocket delivery alone cannot establish settlement.

## 3 · Signing, recovery and transfers

The [derivation specification](wallets/README.md) gives the exact English BIP-39 seed, HKDF context, suite and address reconstruction. The vault password only unlocks local storage. This release uses an empty BIP-39 passphrase. Use a new 24-word phrase for the larger entropy budget or select 12 words for compatibility with this wallet's shorter recovery option. The private export OTHSK1 and the phrase each convey full signing control. Never give either to a server, exchange, support agent or QR scanner. Import into a disposable offline test profile and compare the public address before relying on a backup.

Use a dedicated signer, verify the pinned installation, destination, integer amount, asset, nonce and expiry on the signing device. The default wallet and all four validators require both ML-DSA-65 and SLH-DSA-SHA2-192f signatures. See [envelopes](ledger/ENVELOPES.md) and the [cross-client recovery test](test/wallet-recovery.test.mjs). Offline transfers use [Handoff](http://127.0.0.1:19748/handoff) for preparation and relay. A phone holding an offline key can use balance snapshots. The [Android portfolio viewer](companion/README.md) follows public balances separately.

## 4 · Exchange deposits and withdrawals

Use [connectExchange](sdk/exchange.mjs) with a pinned reader for deposits. The example is a local dry run that only counts credits. An exchange needs durable accounting before accepting deposits.

```js
import { Orethium, validAddress } from './sdk/index.mjs';
import { connectExchange } from './sdk/exchange.mjs';
const address = process.env.OTH_ADDRESS;
if (!address || !validAddress(address)) throw Error('Invalid deposit address');
const desk = await connectExchange(new Orethium('http://127.0.0.1:19749'), process.env.OTH_GENESIS);
const result = await desk.scan({
  addresses: [address], symbols: ['OTH'], confirmations: 2, limit: 50,
  commit: async block => console.log(block.cursor.height, block.credits.length)
});
console.log(result.cursor);
```

- Only enroll deposit addresses under your control. Approve each token explicitly after checking its issuer, network and asset ID. Each transfer leg has a unique eventId including network, transaction ID and leg index.
- The scan verifies certified block bodies, parent links, the previous checkpoint and the requested successor blocks. Accept 1 to 128 confirmations including the delivery block, and 1 to 1,000 eligible blocks per scan. Select a policy suitable for the installation.
- Within one database transaction per block, insert each eventId with a uniqueness constraint, post credits for new rows, and store the resulting cursor. Commit empty blocks too. On restart pass that cursor back into scan. Stop on a checkpoint mismatch. Reconcile balances against independently replayed state.
- The feed covers transfer, relay, multiTransfer, sendToken and transferFromToken. It excludes swaps, staking rewards, mining claims, smart-contract effects and unrelated changes. Credit only after matching the actual destination and approved asset.
- The full-node adapter creates locally signed withdrawals with desk.withdrawal(wallet, {nonce, to, amount, symbol}). The caller owns authorization, rate limits, nonce reservation, idempotency and signer isolation. Simulate with node.request('simulate', {txs: [tx]}) and submit the exact reviewed packet using node.submit([tx]). Persist the transaction ID before sending. Look it up using node.receipt(tx.id) before retrying after an ambiguous timeout. Keep private keys out of RPC.

## 5 · Native swaps and mining

Use node.quote(symbol, {side:'buy', amount:1000000, slippageBps:25, ttlSeconds:60}) to preview spending one OTH against an existing market. A sell spends the issued asset instead. The explicit slippage range is 0 to 1,000 basis points. The example allows 0.25 percent. Tighter limits reject more changed prices. A wider limit permits a worse fill. Expiry accepts 5 to 300 seconds. Review the creator and liquidity fees, market, output, minimum and expiry. Recheck the tip, simulate and sign only a locally reviewed action. Liquidity must already exist. This local adapter establishes no outside listing, bridge or liquidity arrangement.

See the [pool guide](pool/README.md) for enrollment, mutual TLS, work ranges, worker tickets, payout approvals and recovery. The protocol uses a custom SHA-256 challenge. It needs compatible software or hardware. It does not accept stock Bitcoin Stratum jobs or SHA-256d ASIC output. Work earns eligible issuance under the schedule. Four validator processes still finalize the ledger. The operator controls the pool signing vault and settlement.

## Verification

After npm ci in a separate copy, run the integration tests with node --test test/integration08.test.mjs and npm run test:pool. Use npm run test:wallet for disposable browser accounts. With both trusted preview servers running, set OTH_READER_PORT to 19749 and run npm run test:layout. See [the review](REVIEW.md) for scope and remaining work.
