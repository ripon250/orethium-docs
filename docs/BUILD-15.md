# Orethium 0.11.0 · Devnet Build 15

This release is for local testing with disposable wallets. It preserves the transaction encoding, both required Suite 04 signatures, address rules, validator thresholds and issuance schedule. The release uses the same developer catalog key as Build 14.

## What changed

- The browser wallet resolves a selected address against the current account list. The offline wallet and media previews display externally supplied text through DOM text properties. Regression checks cover literal captions, filenames and payment memos.
- The QR encoder uses an explicit Unicode range table at bundle time. The builder verifies the upstream module digest and fails if it changes. The browser, offline miner and extension share the same adaptation.
- The read-only Android portfolio checks input size before copying it. A bounded ASCII pass checks the 61-character address layout. Checksum and account validation remain independent.
- The Rust account command confirms a lookup without printing balances by default. Use `oth account --show ADDRESS [PIN]` only in a private interactive terminal. Redirection of detailed output is refused. Test transactions derive their sequence from account state and exercise the same signing and verification code as clients.
- The Windows verification workflow uses pinned Node.js 24 actions. The repository requires full action commit hashes. The current branch must be up to date and pass the required network checks before a normal merge.

## Reproduce the checks

Follow [the workflow guide](../.github/workflows/README.md) in a clean checkout. Run the following additional checks with a compatible local browser and the [Rust toolchain](../rust/README.md).

```sh
node --test test/qr-bundle.test.mjs ledger/envelope.test.mjs ledger/fast.test.mjs
node tools/portfolio-check.mjs
node tools/wallet-ui.mjs
node tools/media-ui.mjs
node wallets/smoke.mjs
cargo test --locked --manifest-path rust/Cargo.toml
```

The tests cover negative cases as well as success. A payment carrying only one valid signature must fail. A reader must reject a modified payment or an insufficient vote certificate. In the seven-validator loopback trial, four voters cannot finalize and five restore progress. This trial uses one physical host.

## Verify downloads

Use the files from one release together. From a trusted repository checkout, put all 15 named release files in a sibling directory called `downloads`. Verify the developer public key fingerprint through an independently trusted channel and run `node tools/verify-downloads.mjs ../downloads`. GitHub also generates two source archives with different packaging.

Windows bundles are unsigned development builds. Android packages use debug signing. iOS downloads are source projects. A public code release does not activate a shared chain. No independent audit or certification is implied.

[Security reporting](../SECURITY.md) · [Hybrid signature design](QUANTUM-SECURITY.md) · [Project updates](https://x.com/orethium_qt)
