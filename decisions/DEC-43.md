---
id: DEC-43
title: "The recommended review agent names return, and versions are given in frontmatter"
date: 2026-12-09
topics: process
holding: "The review standard again recommends four names for review agents, each with the question it answers: engineer-review, architect-review, sre-review and cyber-assurance. STANDARDS.md gives its version in frontmatter, as the key version. A repository's docs/STANDARDS.md begins with frontmatter whose key target-version gives the version the repository follows."
amended_by:
superseded_by:
amends: DEC-36, DEC-38, DEC-41
supersedes:
applies:
codified_in: STANDARDS.md, Adopting the standards; Changing the standards; Review standard
---

## 43. The recommended review agent names return, and versions are given in frontmatter

*Decided 9 December 2026, in standards version 2026-12-09.8.*

**Decided.** Two changes, both small, and neither adds or changes a coded rule:

- **The table of recommended review agent names returns** to the review standard, as [DEC-36](DEC-36.md) first wrote it. It names `engineer-review`, `architect-review`, `sre-review` and `cyber-assurance`, with the question each answers and what each reviews.
- **Versions are given in frontmatter.** `STANDARDS.md` begins with a `version` key in place of its italic version line. A repository's `docs/STANDARDS.md` begins with a `target-version` key, which gives the version that repository follows.

**Why the table returns.** [DEC-41](DEC-41.md) moved the table out, as something a repository does not need written down. In practice a repository that defines a review agent does need it. Without it, each repository chooses its own names, and an agent called `architect-review` in one repository may answer a different question from one with that name in another. The table is short, and a repository that defines no review agent can skip it. The two rules that went with it, `HST-REV-4` and `HST-REV-6`, stay retired. The names are a recommendation, and no rule asks a repository to use them.

**Why frontmatter.** A version in a line of prose can only be read by a person, or by a script that matches its exact wording. A key in frontmatter can be read by any tool that reads YAML. [DEC-38](DEC-38.md) expected that a repository which pins this document could check by script that its `docs/STANDARDS.md` names the pinned version. With both versions in frontmatter, that check compares two keys. The key in a repository's file is `target-version`, not `version`, so that it cannot be mistaken for the version of the file itself or of the repository's software.

**How this amends earlier decisions.**

- **[DEC-41](DEC-41.md) and [DEC-36](DEC-36.md):** the recommended names are in the standard again. DEC-41's other cuts stand.
- **[DEC-38](DEC-38.md):** a repository's `docs/STANDARDS.md` also begins with the `target-version` key. The rest of what the file gives is unchanged.

Two alternatives were considered:

- **Leaving the table out, as a practice.** The standard stays shorter. But each repository that wants the names has to find them in an old version, and the names drift.
- **Giving the repository's version as `version`.** It matches this document. But a reader of the file could take it to be the file's own version, or the repository's.

This has two costs:

- **The document grows by about 1,200 bytes.** It stays well within 64 KiB.
- **Every repository with a `docs/STANDARDS.md` changes it** when it moves to this version, by adding the key.

**What checks this.** The reviewer checks that `version` changes with each version, and that a repository's `target-version` matches the version its decisions adopt. A repository that pins this document can check the second by script. No tool here checks either.

**Whether any repository already follows it.** None yet gives its version in frontmatter. Repositories that define review agents already use names from the table.

**Obligations.**

- **Give this document's version in its `version` key**, and change it in every pull request that makes a new version.
- **Begin a repository's `docs/STANDARDS.md` with a `target-version` key**, and change it when the repository moves to a new version.
- **Keep `STANDARDS.md` within 65,536 bytes.** It is 41,081 bytes at this version.
