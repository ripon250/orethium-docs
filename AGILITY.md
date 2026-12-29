# Dual-signature checkpoint rehearsal

This local exercise signs an exact Orethium network tip with disposable operator keys. It tests a two-family verification policy and a change of keys. It makes no changes to the ledger, the validator committee, wallet authorization or the rules for finalizing a block.

## Use the browser

1. Open [Crypto agility](http://127.0.0.1:19748/security/agility) on the local node. If you use a different port, open the same path on your local installation.
2. Check the network, genesis digest, height and tip against a trusted record. Select **Run rotation drill**. One worker creates four disposable keys and verifies four signatures.
3. Record the full **trusted pin ID** in a separate, trusted location. Use **Save pin** for the initial public policy and **Save receipt** for the handoff. Both files contain public data only. A pin and ID supplied by the same untrusted sender do not establish identity.
4. To repeat the check, supply the two files and the independently recorded ID. **Verify checkpoint** requires an exact match with the current node. If the chain has advanced, use the offline procedure for that historical tip.

This browser check trusts the displayed node's tip and the loaded application. It does not replay the chain. Run the following offline procedure to independently check a downloaded snapshot before signing.

## Replay and attest offline

Run the CLI from the Orethium project root with **Node 24.15 or newer** and a build of OpenSSL supporting the two signature types. Test runs here used Node 24.21.0. The additional Node verification requires raw public-key import support. Unsupported algorithms fail the check. The prebuilt cryptography bundle is included in the local package.

Download the [local snapshot](http://127.0.0.1:19748/api/snapshot) from the intended node using **Export snapshot** on Network. Keep the trusted genesis hash from the original enrollment separately. The public snapshot and checkpoint files have size limits of 64 MiB and 64 KiB respectively.

```powershell
$Snapshot = Read-Host 'Path to the snapshot'
$Genesis = Read-Host 'Previously recorded 64-character genesis hash'
node tools/agility.mjs issue "$Snapshot" "$Genesis" .\checkpoint-drill
```

The command validates the pinned genesis and committee, checks validator votes, replays blocks, reconciles state and supply, then creates two files in a **new** directory. It refuses an existing destination. Record the printed `previous` digest as the trusted starting pin ID, separately from the files. Use the exact output names or their new locations.

```powershell
$PinId = Read-Host 'Independently recorded starting pin ID'
node tools/agility.mjs verify .\checkpoint-drill\trusted-pin.json .\checkpoint-drill\rotation.json "$PinId"
```

Success prints `verified`, four signatures checked by each implementation, and the approved successor digest `current`. Failure exits nonzero. This verifies a historical handoff without contacting any node. Confirm the reported network and tip independently before relying on the result. Archive the original pin for historical verification only. Treat the approved successor as the end of this two-generation drill. No tool automatically changes system trust settings.

## What the policy checks

| Stage | Required checks |
| --- | --- |
| Starting pin | The SHA3-256 digest covers the exact network, genesis, height, tip, generation, threshold and two ordered algorithm and signer IDs. Each signer ID commits to its algorithm and raw public key. |
| Retiring generation | Both ML-DSA-65 and SLH-DSA-SHA2-128s must approve the transition from the recorded pin to the successor pin. |
| Incoming generation | Both algorithms must use fresh keys. They separately attest to the same checkpoint and transition under a different message purpose. |
| Final acceptance | The CLI verifies all four signatures first with Noble and additionally with Node's crypto API. No algorithm is selected by the input file. Missing, extra, repeated, reordered or unrecognized roles are rejected. |

The public file names are `trusted-pin.json` and `rotation.json`. Keep the generated two-space JSON formatting or use compact JSON. The verifier rejects duplicate fields, malformed hexadecimal data and unknown fields. Key arrays are cleared on return where the library exposes them. JavaScript cannot guarantee erasure of every temporary copy.

## Evidence and rebuild

```powershell
node tools/agility.mjs example
node tools/agility.mjs demo
node --test test/agility.test.mjs
node tools/agility-ui.mjs
```

**Example** rechecks the bundled [public fixture](evidence/agility.json). It uses a co-located pin solely for regression testing. **Demo** creates a temporary local network, finalizes a checkpoint, validates a snapshot and checks 16 negative cases. Add `--save` to intentionally replace the fixture. The browser test needs Chrome, Playwright and the locked development dependencies. It downloads and reimports a receipt, verifies its signatures in Node, checks a changed pin rejection and confirms the original tip did not move.

Source is in [client/agility.js](client/agility.js). Rebuild the shared browser and CLI bundle with the project's installed esbuild.

```powershell
.\node_modules\.bin\esbuild.cmd client/agility.js --bundle --minify --format=esm --outfile=web/agility-crypto.js
```

## Scope and future changes

One process controls the four disposable keys in this rehearsal. Separate cryptographic families do not establish independent operators. A compromised machine can affect both. The browser and the verifier require a trustworthy application distribution and separately authenticated pin. A historical receipt cannot prove it is the latest tip. Real deployment would require independent custody, durable rollback protection, review of the policy transition, and recovery procedures if one required key becomes unavailable.

This version exercises key rotation with a fixed algorithm set. Introducing a new algorithm requires a separately reviewed, versioned policy and migration tests. Neither algorithm can be silently dropped or replaced at runtime. No signature scheme or rehearsal can guarantee protection against every future threat.

The design draws on [NIST's crypto-agility guidance](https://csrc.nist.gov/pubs/cswp/39/upd1/considerations-for-achieving-crypto-agility/final). The signature families are specified in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). The implementations are [Noble post-quantum](https://github.com/paulmillr/noble-post-quantum) and [Node crypto](https://nodejs.org/docs/latest-v24.x/api/crypto.html). This local exercise makes no claim of FIPS validation or an independent audit.
