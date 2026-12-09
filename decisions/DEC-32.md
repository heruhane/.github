---
id: DEC-32
title: "STANDARDS.md is kept within 64 KiB, and the version history is in README.md"
date: 2026-12-01
topics: process
holding: "STANDARDS.md is kept within 64 KiB, which is 65,536 bytes. A pull request that would take it over the limit cuts words, or moves out text that a repository does not need in order to follow its standards. It never removes a rule only to make room. The limit is raised only by a decision, to the next power of two. The version history is in README.md."
amended_by: DEC-35, DEC-40, DEC-41
superseded_by:
amends: DEC-4
supersedes:
applies:
codified_in: STANDARDS.md, Adopting the standards
---

## 32. STANDARDS.md is kept within 64 KiB, and the version history is in README.md

*Decided 1 December 2026, in standards version 2026-12-01.2.*

**Decided.** [`STANDARDS.md`](../STANDARDS.md) is kept within 64 KiB, which is 65,536 bytes. The size is that of the file itself, as `wc -c STANDARDS.md` gives it. The version history moves to the repository's [`README.md`](../README.md#version-history-of-the-standards).

The owner was concerned that the standards were becoming too long for projects to follow. The document has grown with every version, and nothing limited it. At version 2026-12-01.1 it was 60,106 bytes, or 58.7 KiB. The plain English of [DEC-29](DEC-29.md) made each sentence easier, but it did not make the document shorter. A limit does a different job. Once the document is full, a new rule can be added only by making room for it.

**Why bytes.** One command gives the figure, and it does not depend on how the lines are wrapped or on what counts as a word.

**Why 64 KiB.** It is the first power of two above the document's size. The limit is a power of two so that raising it is a large step: the next is 128 KiB, twice as much. Raising the limit is then a clear decision to let the document double, and not a small increase made each time the document is full.

**Why the version history moves.** With the other changes of this version, the document reached about 67 KiB, of which the version history was about 7.6 KiB. The history is the one part of the document that can only grow, because an entry is not rewritten once it is written. Inside a limited file, it would take room from the rules with every version. It is also read at a different time: by a repository that is moving to a newer version, and not by a contributor who is following a rule. The document is now about 60 KiB.

The entries are moved as they were written, and are set out as a table. Only the targets of their links to sections of the standards change, so that the links still work from `README.md`. The heading "Version history" stays in `STANDARDS.md`, with a link to the history, so that links to that heading still work.

The history is in `README.md` and not in a file of its own. The owner preferred that the repository gain no new document for it.

**What a pull request does at the limit.** It cuts words. It may also move out text that a repository does not need in order to follow its standards, as this decision does with the version history. The rules themselves stay in the one document, which is still the only one a contributor needs to read. A pull request never removes a rule only to make room. A rule is removed because it is no longer useful, in the quarterly review or in a pull request that says why.

**How this amends [DEC-4](DEC-4.md), in two respects.** DEC-4 has each merged change added to the version history, which was then part of the document. The entry now goes in `README.md`. The list of what a pull request to the standards does also gains one item: the pull request keeps the document within the limit.

Three alternatives were considered:

- **No limit, and the quarterly review alone.** The review can remove a rule that is no longer useful, but nothing makes it weigh the document's length.
- **A limit on words or on the number of rules.** Either is closer to what a reader feels. But words can be counted in more than one way, and a limit on rules would encourage joining two rules into one.
- **One file for each standard.** Each file would be short. But [DEC-4](DEC-4.md) keeps the standards in one document with one version, and a contributor would again have several documents to read.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). The limit is in the same pull request as the other changes of this version because the owner chose to review and merge them together. Those changes took the document over 64 KiB, so the limit could not have been met without this one.

**What checks this.** The reviewer of a pull request to the standards checks the size, with `wc -c STANDARDS.md`. This repository has no CI, so no tool checks it here.

**Obligations.**

- **Keep `STANDARDS.md` within 65,536 bytes.**
- **Add each version's entry to the version history in `README.md`**, at the top, and leave the earlier entries as they were written.
- **Raise the limit only by a decision**, and only to the next power of two.
