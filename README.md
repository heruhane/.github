# heruhane/.github
Public information and code standards for the heruhane org.

- [`STANDARDS.md`](STANDARDS.md): the heruhane engineering standards, a set of separate standards for contributing, tooling, testing, privacy, security and more, in one document with one version. A repository adopts the ones it chooses. It is the only document a contributor needs to read. Its version history is in [`CHANGELOG.md`](CHANGELOG.md).
- [`CHANGELOG.md`](CHANGELOG.md): what changed in each version of the standards, with the newest first.
- [`CONTRIBUTING.md`](CONTRIBUTING.md): a short summary of the contributing standard, which says how changes are made through pull requests.
- [`SECURITY.md`](SECURITY.md): how to report a vulnerability in a heruhane repository or website. It is the whole policy ([DEC-41](decisions/DEC-41.md)).
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md): the code of conduct for heruhane's community spaces.
- [`decisions/`](decisions/): the decisions behind the standards, one file each.
- [`profile/README.md`](profile/README.md): the organisation profile shown on GitHub.

## Version history of the standards

The version history is in [`CHANGELOG.md`](CHANGELOG.md), with one entry for each version and the newest first ([DEC-40](decisions/DEC-40.md)).

## Changing the standards

[Changing the standards](STANDARDS.md#changing-the-standards) says what a pull request to `STANDARDS.md` must do. The rest is about this repository's own files:

- The pull request updates the `version` key in the frontmatter of `STANDARDS.md`, and adds its entry at the top of `CHANGELOG.md`.
- A decision in `decisions/` is a file named `DEC-N.md`, numbered in order, in the same form as [DEC-1](decisions/DEC-1.md).
- A decision is never rewritten afterwards. A later decision that changes an earlier one names it in `amends` or `supersedes`, and the earlier file gains the matching `amended_by` or `superseded_by`.
- `STANDARDS.md` is kept within 64 KiB, which `wc -c STANDARDS.md` measures. This repository has no CI, so the reviewer checks it.
