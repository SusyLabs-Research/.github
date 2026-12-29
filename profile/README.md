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

| Paper | Version | DOI (all versions) | Repository |
|---|---|---|---|
| [Post-Quantum Confidential Transactions with In-Runtime STARK Verification on a Sovereign Layer-1](https://susylabs.com/papers/pq-confidential-stark) | 2.1.0 (archive 2.1.1) | [10.5281/zenodo.25493428](https://doi.org/10.5281/zenodo.25493428) | [pq-confidential-stark](https://github.com/SusyLabs-Research/pq-confidential-stark): constructions, verifiers, test vectors, empirical batteries (Rust) |
| [Toward Statistical Zero-Knowledge for Masked-Trace STARKs: A Proof Roadmap and the Plonky3 Construction](https://susylabs.com/papers/masked-trace-stark-zk-roadmap) | revised 9 Dec 2026 | [10.5281/zenodo.25493445](https://doi.org/10.5281/zenodo.25493445) | [masked-trace-stark-zk](https://github.com/SusyLabs-Research/masked-trace-stark-zk): sampler bias, epsilon terms, margin arithmetic, citation check (Python) |
| [Variational Quantum Eigensolver Puzzles as Verifiable Useful-Work](https://susylabs.com/papers/vqe-useful-work-consensus) | revised Dec 2026 | [10.5281/zenodo.25502678](https://doi.org/10.5281/zenodo.25502678) | [vqe-useful-work](https://github.com/SusyLabs-Research/vqe-useful-work): independent re-implementation of the puzzle size, retarget and emission figures (Python) |

Each paper also carries dated notes of 21 Dec 2026 on susylabs.com. Each repository mirrors the
current text in `PAPER.md`.

## Results at a glance

Only figures that a script in the repository recomputes. Each is the paper's own figure, with its section.

| Result | Value | Paper section | Reproduce |
|---|---|---|---|
| Plonky3 hiding margin (random rows minus opened values) | 12, against a required minimum of 8 | pq-confidential-stark, 5.2 | `cd plonky3 && cargo test --release --test hiding_margin` |
| Masking-path margin B - (Q + ood) | 62 - (42 + 6) = 14 (old count gave 18) | masked-trace-stark-zk, 3 (milestone M1) | `cd masking && cargo test --release masking_margin`; `python3 -m unittest discover -s tests` |
| Sampler bias of `rand_felt()` per element (total variation) | 0.9999999995 x 2^-32 | masked-trace-stark-zk, 4.2 (L2) | `python3 evidence/sampler_bias.py` |
| Union-bound epsilon, opening / transfer | 1.73e-7 / 8.95e-7 | masked-trace-stark-zk, 4.2 (L2) | `python3 evidence/sampler_bias.py` |
| VQE puzzle state size at 8 qubits | 256 complex amplitudes, 4,096 bytes | vqe-useful-work, 2.1 and 3 | `python3 -m unittest discover -s tests` |
| Golden-ratio emission, era 0 reward and long-run sum | 15.27 QBC; about 618.6 million QBC before premine | vqe-useful-work, 5 | `python3 evidence/emission_table.py` |

None of these is a security proof. Each paper states what its figures do and do not establish.

## What we are working on

Status words mean exactly one of **live**, **built**, **designed**, **planned**, and nothing more.

| Work | Status | What that means here |
|---|---|---|
| QBC network (QuantumAI Blockchain) | live | Runs as its own chain, governed and permissioned today (approved validators), with VQE-gated single-leader authoring and GRANDPA finality. Read the [whitepaper](https://qbc.network/docs/whitepaper); a revised edition is being written. |
| QVM, the network's virtual machine | live | Live on the QBC network for internal use. QBC is the network's only currency unit. |
| Post-quantum confidential transactions, version 2 | built | Built and tested in `pq-confidential-stark`; not live on the QBC network. Hiding is evidenced, not formally proven. |
| Statistical zero-knowledge proof for masked-trace STARKs | designed | A roadmap; only the first milestone exists. Closing the proof needs an external cryptographer. |
| Attesva, evidence receipts for what an AI did | designed | In build. Only the website is live. The product is not publicly available yet. |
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
- Security-sensitive findings: research@susylabs.com (please do not open a public issue)
- Website: [susylabs.com](https://susylabs.com)

SusyLabs Pty Ltd, Gold Coast, Australia.
