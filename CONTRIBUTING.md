# Contributing to Orethium

Developers can run their own local network, reproduce a test or propose a change. Use throwaway data only. Review [the security policy](SECURITY.md) before opening a public issue.

## A useful first contribution

Reproduce a transfer between two new test wallets. Confirm the transaction ID through the independent reader, then compare block heights and hashes. Another useful test is to run `npm run continuity` and record exactly when quorum stops and resumes. Include the operating system, Node version, commit, command, expected result and observed result. Remove account names, local paths and credentials.

## Submit a change

1. Fork the repository and branch from the latest `main`. Keep changes focused.
2. Add a failing regression test before correcting a defect. Document behavior changes and compatibility with earlier ledgers.
3. Run the [local checks](.github/workflows/README.md) in an isolated checkout. Use the pinned dependency lock. Include the exact tests you ran and any platform you could not test.
4. Open a pull request identifying the modules and protocol rules affected. Document any changes to serialized bytes, state roots, replay, verification thresholds, transport or reward accounting.
5. Keep private material, real funds, machine-specific logs, packaged downloads and generated operator homes out of commits.

For consensus changes, show results with serial and parallel execution, restart, historical replay, insufficient quorum and an offline peer. For signing changes, test both components together, rejection of either invalid component, domain separation and compatibility. Never disable verification to improve benchmark results. Distinguish signed transactions from recipient credits and specify the number of physical hosts.

Only submit material that you have permission to license. Contributions to the original project code use the [Apache License 2.0](LICENSE). Existing third-party licenses continue to apply.
