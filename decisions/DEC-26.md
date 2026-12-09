---
id: DEC-26
title: "The contributing rules are a standard in STANDARDS.md, and CONTRIBUTING.md is a summary of it"
date: 2026-11-30
topics: process
holding: "The rules for how a change reaches main are the contributing standard in STANDARDS.md, adopted and versioned like the other standards. CONTRIBUTING.md is a short summary that links to it and adds no rule of its own, so STANDARDS.md is the only document a contributor needs to read."
amended_by: DEC-41
superseded_by:
amends: DEC-3
supersedes:
applies:
codified_in: STANDARDS.md, Contributing standard
---

## 26. The contributing rules are a standard in STANDARDS.md, and CONTRIBUTING.md is a summary of it

*Decided 30 November 2026, in standards version 2026-11-30.1.*

**Decided.** The rules for how a change reaches `main` move from `CONTRIBUTING.md` into [`STANDARDS.md`](../STANDARDS.md#contributing-standard), as the contributing standard. A repository adopts it as it adopts any other standard, and it shares the document's one version. [`CONTRIBUTING.md`](../CONTRIBUTING.md) stays, as a short summary that links to the standard and adds no rule of its own.

Until now a contributor had to read two documents to know every rule: `STANDARDS.md` for the standards, and `CONTRIBUTING.md` for how a change reaches `main`. The two were also adopted separately, and `CONTRIBUTING.md` had no version, so a repository could not say which text of it it followed. With the rules in `STANDARDS.md`, there is one document to read, one way to adopt a rule and one version to cite.

`CONTRIBUTING.md` is kept because GitHub shows it on every heruhane repository that has none of its own, and links to it when someone opens a pull request or an issue. That makes it the place a new contributor is most likely to arrive, so it gives the main rules in a few lines and points to the full text.

This amends [DEC-3](DEC-3.md) in one respect: where DEC-3 says a repository adopts `CONTRIBUTING.md`, it now adopts the contributing standard. The rule DEC-3 decided, and its reasons, are unchanged. DEC-3's `codified_in` field now names the contributing standard, and it gains `amended_by`. Nothing else in it changed.

Two alternatives were considered. **Keeping the full rules in `CONTRIBUTING.md` and linking to it from `STANDARDS.md`** is what the documents did before, and leaves two documents to read. **Keeping the full rules in both** would let them drift apart, with nothing to say which is right.

**Obligations.**

- **Change the rules in `STANDARDS.md`.** A change to how a change reaches `main` is made in the contributing standard, and `CONTRIBUTING.md` is updated in the same pull request if its summary no longer matches.
- **Keep `CONTRIBUTING.md` short**, with no rule that is not in the standard.
- **Name the contributing standard** when adopting it. A repository that adopted `CONTRIBUTING.md` has adopted the contributing standard, and names it with the others when it next records a move to a newer version.
