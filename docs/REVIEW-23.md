# Independent review evidence for Build 23

This optional offline tool checks that eight review statements match the same source, proposed genesis and artifact catalog. It accepts reports that describe problems or inconclusive results. **A successful run never authorizes publication, funds, validator enrollment, a network launch or any change to the release gate.** Local development and packaging work without a review panel.

## Establish the review round

Use a trusted workstation and a stable source checkout. Obtain each reviewer's identity and Suite 04 public key over an independently authenticated channel. Confirm conflicts of interest and organizational independence separately. The tool checks that every ML-DSA-65 and SLH-DSA-SHA2-192f public key component is unique across the panel. One person could still control several keys.

Assign one reviewer to each role. The questions below help reviewers explain the evidence behind their conclusions.

| Role | Suggested scope |
| --- | --- |
| `protocol-consensus` | Quorum, replay, competing reservations and recovery after loss of a proposer |
| `cryptography` | Both signature checks, key separation, key rotation and failure handling |
| `economics` | Issuance, reward rounding, staking liabilities and the supply cap |
| `public-operations` | Operator independence, capacity, backups and outage drills |
| `governance` | Decision rights, roster changes, incident escalation and appeal procedures |
| `hardware-custody` | Key provisioning, physical access controls and device loss |
| `mobile-release` | Signed application identity, distribution, upgrade and recovery on real devices |
| `public-testnet` | Independently observed participation, network conditions, failures and unresolved gaps |

Prepare a compact UTF-8 JSON context of at most 64 KiB using `JSON.stringify` without indentation, BOM or a final newline. The object has exactly these fields.

| Field | Required value |
| --- | --- |
| `format`, `build` | `"OTH-REVIEW-1"` and the number `23` |
| `manifestSHA256` | The SHA-256 returned by the local `manifest()` function in `release-tools/checks.mjs` |
| `challenge` | A fresh 32-byte cryptographically random value for this round in lowercase hex |
| `issuedAt`, `expiresAt` | Positive integer Unix milliseconds. The round must be current and at most 14 days long |
| `proposedGenesisSHA256` | SHA-256 of the exact proposed genesis file |
| `artifactCatalogSHA256` | SHA-256 of the exact artifact catalog file |
| `reviewers` | Eight objects with exactly `id`, `role` and `publicKey`. Each ID is `r` plus two decimal digits, each role appears once and each key is a canonical base64 Suite 04 envelope |

Use lowercase hex for SHA-256 values. Keep the proposed genesis and catalog as separate regular files of at most 16 MiB each. Use a new challenge and a new round when changing any input. For example, these commands print the source commitment and a fresh challenge.

```sh
node --input-type=module -e "import {manifest} from './release-tools/checks.mjs'; console.log(manifest().sha256)"
node --input-type=module -e "import {randomBytes} from 'node:crypto'; console.log(randomBytes(32).toString('hex'))"
```

After the panel agrees on the context, distribute its exact file SHA-256 separately through a trusted channel. Each reviewer and verifier must compare that trusted digest with the supplied context. A digest supplied only inside the evidence folder cannot authenticate its reviewer list.

## Prepare and sign each statement

In a dedicated review directory, put the reviewer's complete report in `r01.report`, replacing `r01` with the assigned ID. Use a nonempty, distinct file of at most 16 MiB. Keep private keys and sensitive operational details out of the folder. The tool hashes the original bytes without rendering the report.

Create a compact UTF-8 `r01.json` file of at most 2 KiB with exactly these six fields. Replace the example values with the actual review data.

```json
{"contextSHA256":"<trusted context digest>","id":"r01","role":"protocol-consensus","reviewedAt":1800000000000,"disposition":"findings","reportSHA256":"<digest of r01.report>"}
```

Use the review time in Unix milliseconds within the round. The accepted dispositions are `findings`, `inconclusive` and `no-open-findings`. An unresolved concern belongs in the report, even if other reviewers found no issue.

Run from the source root with `PIN` replaced by the independently authenticated 64-character context digest.

```sh
node tools/review-evidence.mts prepare context.json PIN genesis.json catalog.json reviews r01 r01.bin
```

This writes a new signing file and refuses to overwrite one. Before signing, verify its contents against your statement. The bytes are the UTF-8 string `OTH/REVIEW-EVIDENCE/1`, one zero byte and the canonical JSON of the six fields as serialized by `canonical` in `network/protocol.mjs`. Use a separate trusted Suite 04 signer on those bytes and save the base64 detached signature as `reviews/r01.sig`. No signing key is passed to this tool. Repeat for every role.

## Verify the complete panel

```sh
node tools/review-evidence.mts verify context.json PIN genesis.json catalog.json reviews
node --test test/review-evidence.test.mts
```

Verification reads the fixed filenames for the eight pinned IDs. Missing inputs, invalid fields, expired rounds, reused report digests, changed files, mixed contexts or a failure of either signature component reject the run. Unrelated files in the folder are outside the verified set. A successful JSON summary includes all eight dispositions and explicitly reports `authorized: false`, `publicLaunch: false` and `releaseGateChanged: false`.

Read each authenticated report before drawing conclusions. The tool does not evaluate findings, validate the proposed genesis rules, inspect the individual binaries named by the catalog, prove physical independence or establish that a public testnet has run. The test uses synthetic documents and disposable keys only.

## Check the reviewed downloads

From a trusted checkout, put the complete signed development catalog and all 15 payloads in one directory. The inventory command validates both signatures against the pinned release key, checks the offline miner against this checkout and reads every named file to check size and SHA-256. It does not run the applications. Compare the returned artifactCatalogSHA256 independently. A matching miner alone cannot identify a release.

~~~sh
node tools/review-evidence.mts inventory DOWNLOADS
node tools/review-evidence.mts verify-release CONTEXT PIN GENESIS DOWNLOADS REPORTS
~~~

The second command also requires all eight valid statements and their reports. It matches the authenticated context's catalog digest to the checked inventory and rejects expiry during verification. Inspect unresolvedRoles even on success. Findings and inconclusive dispositions remain visible. An empty list cannot establish reviewer independence. Publisher identity, hardware custody and physical host qualification require separate evidence.
