# SusyLabs Research

Open research and open-source contributions from **SusyLabs Pty Ltd**, an Australian technology company building independent, model-agnostic AI trust and verification infrastructure, built post-quantum and crypto-agile from the ground up.

This organisation is where SusyLabs gives work back to the wider ecosystem: specifications, proofs, reference code and contributions to other open projects. Our own products live elsewhere; what is here is meant for anyone to read, check, use and build on.

## What we work on here

- **Post-quantum cryptography for open networks.** Hash-based signatures, state handling for stateful signature schemes, and migration paths for existing networks, starting with Bitcoin.
- **Verifiable claims.** Every result we publish comes with its assumptions stated, its numbers reproducible from the code in the repository, and its limits written down next to it.
- **Machine-checked proofs.** Where a result can be formalised, the proof is in Lean 4 in the same repository, checkable with one command.
- **Contributions upstream.** Where our work helps another project, we offer it to that project in the form its maintainers use (a BIP, a pull request, an issue, a mailing list post), and we credit the prior work it builds on.

## Repositories

| Repository | What it is | Status |
|---|---|---|
| [pq-confidential-stark](https://github.com/SusyLabs-Research/pq-confidential-stark) | Peer-review artifacts for the paper "Post-Quantum Confidential Transactions with In-Runtime STARK Verification on a Sovereign Layer-1": the zero-knowledge constructions, verifiers, test vectors and empirical batteries | Paper public (preprint); code public |
| [bitcoin-pq-chain-counter](../bitcoin-pq-chain-counter) | A proposal for Bitcoin in which the chain, not the wallet, keeps the signing counter of a stateful hash-based signature, so a wallet restored from its seed can never reuse a one-time key | Designed; specification, proof and simulation under review |

Status words mean exactly one of: **designed**, **built**, **live**, **planned**.

## How we publish

1. Every claim is checked by independent reviewers before release, and the review record is kept.
2. Sizes, costs and security bounds are computed by scripts in the repository; run them to check us.
3. Prior work is credited by name and link. Where an idea is not new, we say so.
4. Specifications and papers are released under CC-BY 4.0; code under the MIT licence.

## Contact

- Website: [susylabs.com](https://susylabs.com)
- Security or correctness issues in anything here: open an issue in the repository concerned.

SusyLabs Pty Ltd, Queensland, Australia.
