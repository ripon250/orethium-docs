# Hybrid signatures in Orethium

Orethium is an experimental network for test assets. Its hybrid policy requires two signature families to approve the same message. This guide explains which checks developers can reproduce and where those checks stop.

## What does a hybrid wallet sign?

The wallet signs the transaction's canonical bytes, including the sender, nonce, public key and action. A network-bound transfer includes the installation's network identifier in the action. Changing the amount after signing invalidates the transaction.

The first byte of a versioned key or signature selects a fixed suite in [the shared envelope codec](../web/envelope.js).

| Tag | Required signatures | Encoded signature size before Base64 |
| --- | --- | ---: |
| `0x03` | ML-DSA-65 and SLH-DSA-SHA2-128s | 11,166 bytes |
| `0x04` | ML-DSA-65 and SLH-DSA-SHA2-192f | 38,974 bytes |

The [hybrid verifier](../ledger/envelope.mjs) checks the suite, component lengths and both signatures. A single successful check cannot authorize a hybrid transaction. The codec also recognizes individual algorithms for compatibility. [Ledger policy](../ledger/index.mjs) requires hybrid transactions on networks enrolled with suite `0x04` validators.

## What does the address reveal?

[Address derivation](../ledger/signatures.mjs) hashes the encoded public key with domain-separated SHA3-256 and adds a checksum. Preserve the case of the entire `OTH` address. A recipient can provide an address without sending a public key. A signed transaction includes its signer's public key. Anyone who sees that transaction can read the key and the public payment details.

## What if one signature family fails?

ML-DSA uses module lattices. SLH-DSA uses a stateless hash-based construction. If one family loses its security, a correctly enforced hybrid policy still requires a valid signature under the other family. That protection depends on the remaining algorithm, its implementation and the secrecy of its signing key. A compromised wallet or recovery phrase can expose both keys together.

NIST specifies the individual algorithms in [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final). These standards do not certify Orethium's combined protocol. No claim of immunity to future quantum attacks follows from passing the tests below.

## How do validators confirm a payment?

[Certificate verification](../network/protocol.mjs) checks distinct votes over the block hash. The local four-seat committee requires three votes. The seven-seat pilot requires five. Each suite `0x04` vote needs both signatures. An SDK client checking a rotated committee also needs the original genesis pin, an independently confirmed successor plan pin and the signed transition history. See [gateway handoff](../NETWORK-20.md#restart-after-a-committee-replacement).

## How can I reproduce the checks?

Use Node.js 24.21.0 or later with both signature algorithms and SQLite available. Run these commands from the repository root in a clean checkout. The tests generate disposable keys. Keep real wallets and operator homes separate.

```sh
npm ci --ignore-scripts
node --test ledger/addresses.test.mjs ledger/envelope.test.mjs
node --test sdk/light10.test.mjs test/committee-handoff.test.mjs
```

The first run checks address encoding, browser interoperability and rejection when either signature component changes. The second checks certified history, receipt verification and committee changes. Look for zero failures and zero skipped tests.

For a quick offline check, run this command from the same directory. It creates two temporary wallets, signs a transfer and verifies that editing the amount invalidates it. It never broadcasts a payment.

```sh
node --input-type=module -e "import {generateFastWallet,signTx,verifyTx} from './ledger/index.mjs'; const a=generateFastWallet(), b=generateFastWallet(); const tx=signTx(a,1,{type:'transfer',to:b.address,amount:1}); console.log(verifyTx(tx)); tx.action.amount=2; console.log(verifyTx(tx))"
```

Expect `true` followed by `false`. Signature verification alone establishes neither a spendable balance nor finality.

Follow [Orethium on X](https://x.com/orethium_qt) for public updates. Keep recovery phrases, private keys and operator manifests offline.
