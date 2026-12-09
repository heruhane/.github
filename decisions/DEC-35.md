---
id: DEC-35
title: "The size limit of STANDARDS.md is raised to 128 KiB"
date: 2026-12-09
topics: process
holding: "STANDARDS.md is kept within 128 KiB, which is 131,072 bytes, in place of 64 KiB. Everything else in DEC-32 stands: a pull request at the limit cuts words or moves text out, never removes a rule only to make room, and the limit is raised only by a decision, to the next power of two, which is now 256 KiB."
amended_by: DEC-41
superseded_by:
amends: DEC-32
supersedes:
applies:
codified_in: STANDARDS.md, Adopting the standards
---

## 35. The size limit of STANDARDS.md is raised to 128 KiB

*Decided 9 December 2026, in standards version 2026-12-09.1.*

**Decided.** [`STANDARDS.md`](../STANDARDS.md) is kept within 128 KiB, which is 131,072 bytes. The limit was 64 KiB, which is 65,536 bytes ([DEC-32](DEC-32.md)). The size is still that of the file itself, as `wc -c STANDARDS.md` gives it.

**Why.** At version 2026-12-08.1 the document was 65,526 bytes, which is 10 bytes under the limit. Any new rule then needed the same number of bytes cut from somewhere else. The next change planned for the standards adds rules for review agents, with a table of recommended names and roles. The owner was asked where that text should go, and chose to raise the limit.

DEC-32 allowed for this. It made the limit a power of two so that raising it would be "a clear decision to let the document double, and not a small increase made each time the document is full". This is that decision.

**What stays the same.** DEC-32's other rules stand:

- A pull request that would take the document over the limit cuts words. It may also move out text that a repository does not need in order to follow its standards.
- A pull request never removes a rule only to make room.
- The limit is raised only by a decision, and only to the next power of two. That is now 256 KiB.
- The version history stays in [`README.md`](../README.md#version-history-of-the-standards).

**How this amends [DEC-32](DEC-32.md), in one respect.** The limit is 128 KiB in place of 64 KiB. So the next power of two, which DEC-32 names as 128 KiB, is now 256 KiB.

Two alternatives were considered:

- **Cutting words to make room.** It is what DEC-32 asks for first, and it keeps the document short. But the new text is several thousand bytes, and each later change would again have to find its bytes somewhere.
- **Putting the new text in a separate file.** The rules would stay in the document, and their detail would go elsewhere. But the document is meant to be the only one a contributor needs to read, and a table of names and roles is something a repository needs in order to follow the rules.

This has two costs:

- **The concern behind DEC-32 remains.** The owner set the limit because the standards were becoming too long for projects to follow. A document may now grow to twice that length before anything stops it.
- **The limit stops making room for a while.** At 64 KiB, each new rule had to earn its place against the others. Until the document nears 128 KiB, only the quarterly review weighs its length.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). This pull request only raises the limit. The rules for review agents follow in a pull request of their own.

**What checks this.** The reviewer of a pull request to the standards checks the size, with `wc -c STANDARDS.md`, as before. This repository has no CI, so no tool checks it here. A repository that measures the document with a check of its own changes that check's limit before it moves to this version.

**Whether any repository already follows it.** No rule for a repository changes, so there is nothing for one to follow.

**Obligations.**

- **Keep `STANDARDS.md` within 131,072 bytes.**
- **Raise the limit again only by a decision**, and only to 256 KiB.
- **Weigh the document's length in the quarterly review**, because the limit no longer does.
