# Orethium 0.7.0 research notes

This review compares selected mechanisms from 13 networks and a token launch platform with the local Orethium implementation. It is a feature comparison. It cannot establish universal superiority, throughput parity or security against all future threats. All balances in the preview are local test assets.

## How to read the security claim

NIST specifies the lattice-based [ML-DSA in FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) and the stateless hash-based [SLH-DSA in FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). NIST describes how to plan algorithm changes in [CSWP 39](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final). Its [SHA-3 specification](https://csrc.nist.gov/pubs/fips/202/final) defines the digest used here.

Orethium combines ML-DSA-65 and SLH-DSA-SHA2-192f (suite 04) or SLH-DSA-SHA2-128s (suite 03) by requiring both verifications over the same operation. Each component is standardized separately. The combined format is a local protocol choice. There is no certification of this combination. The intended benefit is that an attacker who could forge only one component would still need a valid second signature. Both signers share a device by default. The browser backup holds both secrets. A compromised computer, software supply chain, randomness source, signing interface or digest can undermine more than one protection simultaneously.

The [wire specification and incident plan](ledger/ENVELOPES.md) explain how new addresses hide their keys until a signed action, how hybrid control persists after replacement and why an algorithm change still requires coordinated software upgrades. See the [hybrid tests](evidence/hybrid.json), [implementation tests](evidence/tests.txt) and [rotation drill](AGILITY.md). Browser signing uses [noble-post-quantum](https://github.com/paulmillr/noble-post-quantum). Validator verification uses [Node crypto](https://nodejs.org/docs/latest-v24.x/api/crypto.html). Rust adds a separate verification path. [RustCrypto’s SLH-DSA crate](https://docs.rs/slh-dsa/latest/slh_dsa/) documents its audit limitations. No independent audit of this release has taken place.

## Distinct problems need distinct controls

- [ETSI GS QKD 014](https://www.etsi.org/deliver/etsi_gs/QKD/001_099/014/01.01.01_60/gs_QKD014v010101p.pdf) specifies an interface to a key service. The master requests encryption keys with the slave SAE ID. The slave retrieves matching key IDs using the master SAE ID. Orethium’s [standalone client](transport/QKD.md) uses pinned mutually authenticated TLS and requires a fresh key on reconnect. Testing used a simulated service. There is no optical link, hardware certification or automatic protection for transactions.
- The [Zama KMS design](https://docs.zama.org/protocol/protocol/overview/kms) distinguishes distributed key management from encrypted computation. The [STARK paper](https://eprint.iacr.org/2018/046) addresses computational integrity. [Broadbent, Fitzsimons and Kashefi](https://arxiv.org/abs/0807.4154) describe an interactive quantum computation protocol. A JSON job queue cannot by itself establish blind delegation. The [local API](runtime/CONFIDENTIAL.md) separates real provider work from verification, has bounded jobs and accepts no private-key fields. A malicious client could still put private data into an opaque byte string. Send only disposable test inputs. No provider or quantum computer is connected.

## User-created token fees

[Pump’s published fee schedule](https://pump.fun/docs/fees) informed the tiered option. Its [fee sharing](https://github.com/pump-fun/pump-public-docs/blob/main/docs/instructions/CREATOR_FEE_SHARING.md), [holder rewards](https://github.com/pump-fun/pump-public-docs/blob/main/docs/HOLDER_REWARDS_README.md) and [charity](https://pump.fun/docs/charitycoins) describe different ways proceeds can be routed.

Orethium applies a separate policy to trades in each created token. There is no creator levy on native OTH payments, ordinary token transfers, new OTH issuance, mining or staking. The token pool uses the current token supply after any burns, reserves and test OTH denomination. The 25 bands in [the shared table](web/tiers.js) span 0.05% to 0.95%. They apply to a local constant-product market. There is no SOL conversion, graduation event or Pump integration. A creator may disable the charge or use a fixed rate up to 5%. The 0.30% pool fee is separate.

A signed launch fixes one payout policy. Options include creator, two to eight recipients, a named local address for charity, or a holder pool. A charity label does not verify an organization or send a real donation. Holder payouts weight each eligible address by the smaller of its balances at two adjacent ten-block boundaries. This can reduce the effect of momentary purchases, while still allowing balance changes between snapshots. [The implementation](ledger/fee-policy.mjs) accounts for residual units. [The browser exercise](evidence/studio.json) checks real local debits, payments and restart.

## Selected network comparisons

| Reference | What it illustrates | What Orethium does locally and where the analogy ends |
| --- | --- | --- |
| [Bitcoin](https://bitcoin.org/en/halving) | Block-count reward reductions | Orethium uses 25 two-year eras of 105,192 reward slots. Payment block counts do not advance the schedule. Available work and finalization determine actual issuance. Proof of work earns rewards while validators decide finality. |
| [Solana](https://solana.com/developers/docs/payments/send-payments/payment-processing/batch-payments) | Batch payments | One hybrid `multiTransfer` can pay up to 2,048 distinct recipients atomically. The compatibility UI also supports up to 32 separately signed transfers in one batch. |
| [Ethereum](https://ethereum.org/roadmap/account-abstraction/) | Programmable account controls | Guardians, controller rotation and spending limits are native rules. No EVM or ERC-4337 interoperability is provided. |
| [Stellar](https://developers.stellar.org/docs/build/guides/transactions/claimable-balances) | Conditions on a claim | OTH can be set aside for a fixed recipient with time-based eligibility. Arbitrary claim predicates are outside this model. |
| [XRP Ledger](https://xrpl.org/docs/concepts/payment-types/escrow) | Escrow with finish and cancel conditions | Native OTH escrow has a release window and sender refund after expiry. Cross-ledger settlement is absent. |
| [Sui](https://www.docs.sui.io/develop/transaction-payment/sponsor-txn) | Sponsored execution | An owner can grant a limited fee budget to a beneficiary for a local relay. |
| [Cosmos SDK](https://docs.cosmos.network/sdk/latest/modules/authz/README) | Scoped authorization | An agent grant fixes recipient, allowance, expiry and optional renewal period. No cross-chain messages are accepted. |
| [Cardano](https://docs.cardano.org/native-tokens/learn/) | Multi-asset ledger | Single-issue tokens with holder burns, metadata, NFTs and swaps are local. General minting-policy scripts are outside this release. |
| [TON](https://docs.ton.org/contracts/standard/wallets/comparison) | Wallet designs and evolving capabilities | Explicit wallet versions, legacy import and two-party replacement are available. They do not implement TON contracts. |
| [BNB Smart Chain](https://docs.bnbchain.org/bnb-smart-chain/validator/overview/) | Staking and active validator participation | Local delegated stake affects proposer scheduling. Voting membership remains a fixed committee. |
| [TRON](https://developers.tron.network/docs/multi-signature-example-process-flow) | Multiple approvals | Shared OTH vaults enforce a member threshold and distinct signing identities. This differs from two algorithms on one vote. |
| [Avalanche](https://build.avax.network/academy/avalanche-l1/permissioned-l1s/01-introduction/02-multi-chain-review) | Independent application networks | This release runs an isolated ledger. Interoperable application chains and bridges are absent. |
| [Aptos](https://aptos.dev/build/guides/orderless-transactions) | Orderless transaction submission | The local sender nonce stays sequential. Independent checks can run concurrently. Orderless transactions remain unsupported. |

## Interpreting measurements

The figures below come from archived 0.6.0 trials and earlier baselines. Use `npm run benchmark` to measure the current build. See [the feature comparison](COMPARISON.md) for the scope of the 0.7.0 controls.

The [24-transfer blocks](evidence/sustained.json) reached **99.34 TPS** over 61.85 seconds. The [40-transfer blocks](evidence/sustained-40.json) reached **106.67 TPS** over 63.00 seconds. In these single-host runs, increasing batch size raised the P95 interval between receipts from 402 to 576 milliseconds. Each run used four suite 04 validators, one sender and 256 rotating recipients. Both included wallet signing and HTTP submission. The [sustained test](tools/sustained.mjs) checks the full history after timing.

The [short suite 04 trials](evidence/performance.json) reached a median of 42.68 TPS for 32 transfers. The [suite 03 baseline](evidence/hybrid-benchmark.json) recorded 5.94 TPS once on the same workload shape. Overlapping signing and commit for 144 transfers reached a median of 79.16 TPS. The bulk payout test reached 5.434 TPS, equivalent to 11,128 recipient credits per second. The [four separately initialized servers](evidence/servers.json) measured 51.41 TPS on one host. The [historical ring trials](evidence/throughput.json) used ML-DSA alone.

The [saved Solana samples](evidence/solana-sample.json) average 2,051.76 non-vote transactions per second over five minutes. That public activity includes mixed workloads. The [measurement report](PERFORMANCE.md) explains why these tests cannot establish parity, how the client overlaps signing with submission and how to reproduce the local measurements. The [Solana RPC documentation](https://solana.com/developers/docs/rpc/http/getrecentperformancesamples) defines the counters. The [pipelining overview](https://solana.com/news/pipelining-in-solana-the-transaction-processing-unit) describes Solana’s validator-side processing.

Physical phones, geographically separate operators, external reviews and public launch conditions remain open. See [release status](release/MAINNET.md).
