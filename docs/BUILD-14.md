# Orethium 0.11.0 · Public developer build 14

This is an experimental software release. Anyone can run a new local network. All results below came from local testing on one Windows computer. No public chain, market value, endorsement or independent certification is implied.

## Reproduce the release checks

Use the [CI instructions](../.github/workflows/README.md) in a clean checkout. The reference environment used Node 24.21.0, npm 11.19.0 and PowerShell 7.6.9.

| Scope | Observed locally |
| --- | --- |
| Full Node regression | 322 passed, zero skipped or failed |
| Rust library | 30 passed on the reference checkout |
| TypeScript checks | 284 source files, zero diagnostics |
| Seven-validator rehearsal | Eight blocks without the founding validator. Four could not finalize, five resumed. A 64-recipient payment, a pool reward, replay and restart were checked. |
| Grouped payments | Three trials confirmed twelve concurrent payments. Ten shared a block with other senders. |
| Full committee handoff | Eleven history entries checked before a 3 OTH payment, a gateway restart and a 1 OTH return payment. Full history and a trusted current plan pin are required. |
| Browser verification | Five viewport widths, 136 application routes and 14 reader routes. Controlled fixtures cover some error paths. |
| Platform checks | Extracted Windows self-tests. Android 15 emulator wallet restore and offline signing. Miner and portfolio launch checks. No physical devices or iOS compilation. |

The current source fixes grouped SDK receipts and warm-cache behavior after pruning. It includes self-bond rewards in the claimable total. Optional epoch check-ins activate permanently after a quorum opts in. Read the [standalone operator instructions](../network/SERVERS.md) before selecting that rule. The proof uploader retains the full signed body and selected vote within the [evidence limits](../ledger/README.md). See the [quantum security notes](QUANTUM-SECURITY.md).

The seven-seat exercise uses separate processes on one machine. The browser pilot, pruned and archive mirrors and community snapshots have narrower handoff support. The Rust verifier supports fixed committees. A signature check alone does not establish an account balance. Older benchmark and test logs in the evidence directory describe earlier builds and different environments. They are included for comparison.

## Verify the release files

Download the 15 named release assets together into a folder outside the source checkout. Use a trusted copy of the verifier and confirm the development signing key fingerprint through an independent channel before relying on a package.

```sh
node tools/verify-downloads.mjs ../downloads
```

The verifier checks the dual-signed catalog and SHA-256 values. The public key fingerprint for this series is `c0a3252914c8767085dfa0f89bae79d9f55a04df06f39ed1df26aa2f8d0a1d2a`. GitHub’s automatically generated source archives are separate from these named assets. This is a development signature. The Windows apps do not have a commercial publisher signature, Android builds use a debug certificate, and iOS downloads are source projects.

The GitHub distribution includes publication notes, notices and redacted build paths. Use the catalog delivered with this release rather than mixing different distributions. Never use a real seed, wallet backup or operator identity in a test installation.
