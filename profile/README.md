# SusyLabs Research

Open research from **SusyLabs Pty Ltd**, an Australian company building independent,
model-agnostic AI trust and verification infrastructure, post-quantum and crypto-agile from the
ground up. The infrastructure runs on the **QBC network** (QuantumAI Blockchain), which provides
consensus, commitments, provenance and settlement.

This organisation holds the papers we have published and the code that lets anyone check them.
Every paper states its own limits. None is peer reviewed yet: each is a **preprint, open for peer
review**, and adversarial review is welcome.

Research index: **[susylabs.com/research](https://susylabs.com/research)**

## Papers and their repositories

| Paper | Version | Repository |
|---|---|---|
| [Post-Quantum Confidential Transactions with In-Runtime STARK Verification on a Sovereign Layer-1](https://susylabs.com/papers/pq-confidential-stark) | 2.1.0 (revised 13 Dec 2026) | [pq-confidential-stark](https://github.com/SusyLabs-Research/pq-confidential-stark): constructions, verifiers, test vectors, empirical batteries |
| [Toward Statistical Zero-Knowledge for Masked-Trace STARKs: A Proof Roadmap and the Plonky3 Construction](https://susylabs.com/papers/masked-trace-stark-zk-roadmap) | revised 9 Dec 2026 | [masked-trace-stark-zk](https://github.com/SusyLabs-Research/masked-trace-stark-zk): sampler bias, epsilon terms, margin arithmetic, citation check |
| [Variational Quantum Eigensolver Puzzles as Verifiable Useful-Work](https://susylabs.com/papers/vqe-useful-work-consensus) | revised Dec 2026 (live values read 9 Dec 2026) | [vqe-useful-work](https://github.com/SusyLabs-Research/vqe-useful-work): independent re-implementation of the puzzle size, retarget and emission figures |

Each paper also carries dated notes of 21 Dec 2026 on susylabs.com. The repositories mirror the
current text in `PAPER.md`.

## What we are working on

Status words mean exactly one of **live**, **built**, **designed**, **planned**, and nothing more.

| Work | Status | What that means here |
|---|---|---|
| QBC network (QuantumAI Blockchain) | live | Runs as its own chain, governed and permissioned today (approved validators), with VQE-gated single-leader authoring and GRANDPA finality. Read the [whitepaper](https://qbc.network/docs/whitepaper); a revised edition is being written. |
| QVM, the network's virtual machine | live | Live on the QBC network for internal use. QBC is the network's only currency unit. |
| Post-quantum confidential transactions, version 2 | built | Built and tested in `pq-confidential-stark`; not live on the QBC network. Hiding is evidenced, not formally proven. |
| Statistical zero-knowledge proof for masked-trace STARKs | designed | A roadmap; only the first milestone exists. Closing the proof needs an external cryptographer. |
| Attesva, evidence receipts for what an AI did | designed | Designed and in build. Not live and not available. |
| Post-quantum research for Bitcoin | designed | In internal review and not published. Nothing here is a proposal to the Bitcoin community. |
| Q-CORE Omega, Velqorah | built, designed | Confidential research programmes. No technical information is published. |

## How we publish

1. Every claim is reviewed before release, and the paper says whether that review was internal.
2. Sizes, costs and bounds are computed by scripts in the repository; run them to check us.
3. Prior work is credited by name and link. Where an idea is not new, we say so.
4. Papers and prose are released under CC BY 4.0; code under the MIT licence.
5. Each repository has a `CITATION.cff`, a `CHANGELOG.md` and a `SECURITY.md`.

## Contact

- Research questions and reviews: research@susylabs.com
- Security-sensitive findings: security@susylabs.com (please do not open a public issue)
- Website: [susylabs.com](https://susylabs.com)

SusyLabs Pty Ltd, Gold Coast, Australia.
