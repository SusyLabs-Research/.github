# Contributing to SusyLabs Research

Corrections, counter-examples and better bounds are the most valuable contributions. Every paper here
is a preprint, open for peer review, and we would rather be corrected in public than be wrong.

## Challenging a claim

Open an issue with the **Challenge a claim** form. Quote the claim, give the paper section or the
README row, and give the commands that reproduce your result. Confirmed findings are credited by name
(unless you ask us not to) in the paper's revision notes and the repository's `CHANGELOG.md`.

## Reproduction problems

If a quick-start command or test does not give the output the README states, open a
**Reproduction problem** issue with the command, the commit hash, your output and your environment.

## Pull requests

- Keep each pull request to one change, and name the paper section or README row it affects.
- A changed figure must be computed by a script in the repository, with its recorded output updated.
- Update `CHANGELOG.md`.
- Run the repository's tests and evidence scripts and paste the output in the pull request.

## Security

Anything that could put a deployed system or its users at risk: email research@susylabs.com and do
not open a public issue. See `SECURITY.md`.

## Licence

Contributions are accepted under the licence of the repository concerned: MIT for code, CC BY 4.0 for
papers and prose.

## Conduct

All participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md) (Contributor Covenant 2.1).
