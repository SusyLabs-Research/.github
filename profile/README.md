<div align="center">

# SusyLabs Research

**Independent research in quantum computing, post-quantum cryptography, verifiable AI, distributed systems and physics.**

[Research agenda](https://susylabs.com/research) · [Papers](https://susylabs.com/papers) · [Intellectual property](https://susylabs.com/ip) · [Principles](https://susylabs.com/principles) · [research@susylabs.com](mailto:research@susylabs.com)

Gold Coast, Australia

</div>

---

SusyLabs is an Australian research, technology and intellectual property company. This is its research arm. We work on long-range questions as well as the systems we run, protect what is inventive, and publish what others can check.

This organisation holds our published papers and the code that reproduces them. Work that is confidential is named here by field and stage only.

## Research programmes

| Field | What we are asking | Stage | Openness |
|---|---|---|---|
| **Quantum computing** | What would a scalable, fault-tolerant quantum computer look like, and can its design be searched for automatically? | **BUILT** (platform), research under way | Confidential |
| **Autonomous discovery** | Can a research platform improve its own designs, with people approving what matters? | **BUILT** (platform) | Confidential |
| **Post-quantum cryptography** | How do networks move to signatures and private payments that survive quantum computers? | **LIVE** in part, on our own network | Papers and code public |
| **Bitcoin** | How could Bitcoin move to post-quantum signatures? | **DESIGNED**, in internal review | Not published |
| **Zero-knowledge proofs** | Can hiding in masked-trace STARKs be proven, not only evidenced? | **DESIGNED**, first milestone done | Paper and code public |
| **Verifiable AI** | How can anyone check which model ran, what it did and how it changed? | **LIVE** in part, for one reference AI | Agenda public |
| **Distributed systems** | Can block production cost useful computation without weakening the ledger? | **LIVE** in part, on our own network | Paper and code public |
| **Mathematical physics** | Which steps in open arguments hold up when a machine checks every line? | Early research | Not published |
| **Frequency research** | Withheld | Withheld | Confidential |

**LIVE** means running today. **BUILT** means implemented and tested. **DESIGNED** means specified, in research or development. **PLANNED** means proposed. A label describes the stage of the work, not a claim of success.

### Q-CORE

Q-CORE is our self-improving research platform for product discovery and evolution. Its first subject is the design of quantum computers. The platform is built and research is under way. No quantum hardware has been built, and we claim no result from the programme. Technical detail is withheld while intellectual-property protection proceeds.

### Velqorah

Velqorah is a confidential research and development programme. Further information is withheld while development and intellectual-property protection progress.

## Published work

| Paper | Version | DOI (all versions) | Repository |
|---|---|---|---|
| [Post-Quantum Confidential Transactions with In-Runtime STARK Verification on a Sovereign Layer-1](https://susylabs.com/papers/pq-confidential-stark) | 2.1.0 (archive 2.1.1) | [10.5281/zenodo.25493428](https://doi.org/10.5281/zenodo.25493428) | [pq-confidential-stark](https://github.com/SusyLabs-Research/pq-confidential-stark): constructions, verifiers, test vectors, empirical batteries (Rust) |
| [Toward Statistical Zero-Knowledge for Masked-Trace STARKs: A Proof Roadmap and the Plonky3 Construction](https://susylabs.com/papers/masked-trace-stark-zk-roadmap) | revised 9 Dec 2026 | [10.5281/zenodo.25493445](https://doi.org/10.5281/zenodo.25493445) | [masked-trace-stark-zk](https://github.com/SusyLabs-Research/masked-trace-stark-zk): sampler bias, epsilon terms, margin arithmetic, citation check (Python) |
| [Variational Quantum Eigensolver Puzzles as Verifiable Useful-Work](https://susylabs.com/papers/vqe-useful-work-consensus) | revised Dec 2026 | [10.5281/zenodo.25502678](https://doi.org/10.5281/zenodo.25502678) | [vqe-useful-work](https://github.com/SusyLabs-Research/vqe-useful-work): independent re-implementation of the puzzle size, retarget and emission figures (Python) |

None is peer reviewed yet. Each is a **preprint, open for peer review**, and states its own limits. Each paper also carries dated notes on susylabs.com, and its repository mirrors the current text.

## Reproducible results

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

## Open problems

Problems we have not solved, stated plainly. If you can move one of them, we want to hear from you.

1. A formal zero-knowledge proof for our confidential payment construction. Hiding is evidenced today, not proven.
2. A completed simulator for masked-trace STARKs. This needs an external cryptographer, and we invite that collaboration.
3. The advantage that seed grinding gives a miner in the VQE useful-work puzzle.
4. Checking hardware-backed and cryptographic evidence for an AI model that is not ours.
5. Changing a network's signature family without rebuilding it.

The full agenda is at [susylabs.com/research](https://susylabs.com/research).

## Research standards

1. Every claim is reviewed before release, and the paper says whether that review was internal.
2. Sizes, costs and bounds are computed by scripts in the repository. Run them to check us.
3. Limits are published beside results, and corrections are published with their dates.
4. Prior work is credited by name and link. Where an idea is not new, we say so.
5. Code archives carry DOIs, a citation file, a change log and a security policy.
6. Papers and prose are released under CC BY 4.0, and code under the MIT licence.

## Intellectual property

Research here leads to two outcomes: published work that anyone can use under its licence, and inventions we protect.

- **Patents.** Three Australian provisional applications were filed on 27 November 2026 and are pending. They have not been examined, and no patent is granted. [Details](https://susylabs.com/ip).
- **Confidential programmes.** We do not discuss their methods, designs or results, including by email or in issues.
- **Licensing.** Licensing of specific methods and code is **PLANNED**, and not available today.

## Work with us

We welcome cryptographers, physicists, quantum engineers and anyone who can show us we are wrong. Adversarial review counts as a contribution.

- **Research, review and collaboration:** [research@susylabs.com](mailto:research@susylabs.com)
- **Security-sensitive findings:** research@susylabs.com. Please do not open a public issue
- **Citing our work:** use the DOI and the citation file in each repository

<sub>© 2026 SusyLabs Pty Ltd · Gold Coast, Australia</sub>
