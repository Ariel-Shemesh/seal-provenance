![SEAL — a red wax imprint on engraved paper with a network of gold threads](.github/assets/cover.jpg)

# SEAL · Document provenance

<p>
  <img src=".github/assets/tech-markdown.svg" alt="Markdown" height="30" />
  <img src=".github/assets/tech-javascript.svg" alt="JavaScript" height="30" />
  <img src=".github/assets/tech-nodedotjs.svg" alt="Node.js" height="30" />
</p>

A signature can associate a statement with a key. How can a reader establish when the statement existed, find it after the document changes format and verify it years later? Ariel Shemesh’s **SEAL** paper proposes an architecture for those three questions.

[Read the paper — version 2.0, 63 pages](paper/SEAL-whitepaper-v2.0.pdf) · [Reference guide](reference/README.md) · [JavaScript encoding](reference/seal_encoding.mjs) · [Solidity registry](reference/SealRegistry.sol)

## Research question

| Area | Proposed mechanism |
| --- | --- |
| Time anchoring | A checkpoint hierarchy ending in Bitcoin through OpenTimestamps, with interval-based timestamp semantics |
| Resolution | An append-only registry, deterministic indexing rules and proof-carrying positive matches |
| Longevity and confidentiality | Salted commitments and renewal that re-seals the underlying data before a cryptographic primitive is deprecated |

The paper distinguishes these proposals from established hard- and soft-binding work. Novelty claims and security arguments should be evaluated against the exact definitions and assumptions in the manuscript.

## Scope and limitations

The paper describes a research proposal. This repository contains local reference code and no deployed provenance service.

- A keyholder can seal material they have no right to use. Attestation alone cannot establish ownership, authorship or truth.
- Positive resolution results and absence claims have different guarantees. Absence claims depend on the stated indexer-quorum assumptions.
- Renewal requires access to the underlying data. A digest alone is insufficient.
- The public-chain adversarial evaluation specified in the paper has not been executed.
- The local conformance and cost measurements do not replace that evaluation.

“SEAL” is a provisional name and is unrelated to Microsoft SEAL.

## Reference implementation

The JavaScript modules run in Node.js. The [reference package](reference/package.json) includes ethers and Noble for the client checks, plus the Solidity compiler and EthereumJS VM for local registry tests. The [reference guide](reference/README.md) maps each script to the corresponding results in Appendices D and E. Use the bundled test keys only as development fixtures.

## Reproduce the reference checks

The recorded reference run used Node.js 26 on macOS x86-64. See [reference/README.md](reference/README.md) for dependencies, outputs and environment details.

```sh
cd reference
npm install
node seal_demo.mjs
node vectors_v2.mjs
node run_evm_tests.mjs
node bench.mjs
node measure_bundle.mjs
```

Run the scripts directly. The default `npm test` script is a placeholder.

| Artifact | Purpose |
| --- | --- |
| [seal_encoding.mjs](reference/seal_encoding.mjs) | Normative encoding and identifiers |
| [SealRegistry.sol](reference/SealRegistry.sol) | Reference registry contract |
| [vectors_v2.mjs](reference/vectors_v2.mjs) | Encoding and cryptographic conformance vectors |
| [run_evm_tests.mjs](reference/run_evm_tests.mjs) | In-EVM contract checks and gas output |
| [bench.mjs](reference/bench.mjs), [measure_bundle.mjs](reference/measure_bundle.mjs) | Local timing, batching and bundle-size measurements |

Generated results depend on the runtime and configuration. Preserve those conditions when comparing measurements.

## Related implementation

A bounded browser-side subset was implemented in the former Click PDF application. Its PDF and SEAL workflows now continue in [Sculio](https://editor-beta-ruby.vercel.app/#pdf). That browser subset covers only part of the proposed architecture.

## Citation and rights

Use [CITATION.cff](CITATION.cff) or GitHub's **Cite this repository** action.

The paper and original reference work are published for inspection and verification with all rights reserved. Publication grants no general right to redistribute or reuse this work. Obtain the author's permission before reuse, and retain third-party terms.

By [Ariel Shemesh](https://github.com/Ariel-Shemesh).
