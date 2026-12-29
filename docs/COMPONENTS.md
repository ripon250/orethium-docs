# Build 18 · Component repositories

The Orethium integration checkout contains the native Rust core, application network and release tests. Each focused checkout is exported from a frozen Git tree. Shared files remain in the integration checkout so that a complete local release can be verified offline after installing its dependencies. These are coordinated source snapshots. They do not synchronize unreviewed edits or create separate cryptocurrencies.

| Project | Primary responsibility |
|---|---|
| [orethium](https://github.com/ripon250/orethium) | Core, protocol, application compatibility, release verification |
| [orethium-crypto](https://github.com/ripon250/orethium-crypto) | Hybrid signatures, vaults and peer proofs |
| [orethium-miner](https://github.com/ripon250/orethium-miner) | CPU and GPU miners, phone work, pool clients |
| [orethium-sdk](https://github.com/ripon250/orethium-sdk) | Strict TypeScript client and integration helpers |
| [orethium-sdk-rust](https://github.com/ripon250/orethium-sdk-rust) | Cargo client library, validator and examples |
| [orethium-wallet](https://github.com/ripon250/orethium-wallet) | Web extension, desktop wallet and secure approval |
| [orethium-android](https://github.com/ripon250/orethium-android) | Android applications and Rust JNI integration |
| [orethium-ios](https://github.com/ripon250/orethium-ios) | Swift applications and Rust interfaces |
| [orethium-explorer](https://github.com/ripon250/orethium-explorer) | Browser and reader queries |
| [orethium-web](https://github.com/ripon250/orethium-web) | TypeScript frontend and site assets |
| [orethium-docs](https://github.com/ripon250/orethium-docs) | Protocol guides, API reference and operating notes |

## Reproduce a project

From a trusted Git checkout at the release tag, use Python 3.11 or later and Git. The commands below select the TypeScript SDK, verify its source against the base release and make a fresh integration directory. Substitute a different suffix from the table for sdk.

```sh
python release-tools/components.py export sdk ../orethium-sdk
python release-tools/components.py integrate sdk ../integration --source ../orethium-sdk
cd ../integration
npm ci --ignore-scripts
npm run typecheck
```

Export reads only committed blobs. The tool requires a new output path. It records the source tree and each selected file digest in SOURCE.json. Review changes on a branch. Use the optional --edited flag only to apply explicitly reviewed changes to listed files. Add new files to the upstream selection policy first. Independently review changes involving key custody, approvals, execution, voting, transport and release verification.

The Rust SDK and GPU project include their native Cargo dependencies as locked source manifests. The remaining projects use the integration checkout for shared runtime and tests. Never copy keys, journals, signing certificates, passwords or live user data between checkouts.
