---
id: DEC-38
title: "Each repository states what it has adopted in its own docs/STANDARDS.md"
date: 2026-12-09
topics: process
holding: "A repository that has adopted standards keeps a file, docs/STANDARDS.md. It gives the version of the standards the repository follows, the standards it has and has not adopted, and each exception still open, with a link to the decision behind each. The file says where the repository stands now, and its decisions stay the record of why. The file changes with a decision, or when an exception ends as its decision says. Where the file and the decisions disagree, the decisions are right, and any pull request may correct the file. It holds no rules of the repository's own."
amended_by: DEC-43
superseded_by:
amends: DEC-4
supersedes:
applies:
codified_in: STANDARDS.md, Adopting the standards; Exceptions
---

## 38. Each repository states what it has adopted in its own docs/STANDARDS.md

*Decided 9 December 2026, in standards version 2026-12-09.3.*

**Decided.** A repository that has adopted standards says so in a file of its own, `docs/STANDARDS.md`. The file gives the version it follows, the standards it has and has not adopted, and each exception that is still open. [Adopting the standards](../STANDARDS.md#adopting-the-standards) and [Exceptions](../STANDARDS.md#exceptions) say so. No rule in a standard changes, and no tool is added.

**Why.** [DEC-4](DEC-4.md) has a repository adopt the standards by recording a decision, and move to each newer version by recording another. An exception is a decision too. That keeps the reason for everything. It also means that the answer to a plain question, "which version does this repository follow, and where does it differ?", is spread over a chain of decisions. In one repository, the answer took several decisions and a section of another document.

Three kinds of reader need that answer quickly:

- **A person or a coding agent starting work,** who needs to know which rules apply before changing anything.
- **A reviewer,** including a review agent, who cites a rule by its code and needs to know whether an exception covers it.
- **A check.** A file with a fixed place and shape can be read by a script. A chain of decisions cannot.

Each repository also kept the answer in a different place. A file with the same path everywhere removes the search.

**The file and the decisions.** The file says where the repository stands now. The decisions say why, and how it got there. So the two do not compete:

- **The file links to a decision for everything in it.** It gives no reason of its own beyond a line.
- **The file changes with a decision,** in the same pull request, or when an exception ends as its decision already says.
- **Where the two disagree, the decisions are right,** read with each later decision that amends an earlier one. Any pull request may correct the file to match them, with no new decision: a correction decides nothing. A reviewer who finds a difference reports it.

**No rules of the repository's own.** An earlier form of this idea let the file also define standards that only one repository follows. The owner decided against that. A standard is shared, and a rule that one repository sets for itself is a decision of that repository. It already has a place, in the decision record. Keeping such rules out of the file also keeps its shape fixed, and leaves a good local rule one way to spread: a pull request to the standards. The same is already true of an exception that several repositories share.

One limit follows. An exception can only vary a rule that exists. Where a repository is stricter than the standards, the file does not show it. The file's job is to say where a repository differs from what it adopted.

**Exceptions that already exist.** An exception recorded before this version stays valid as it was written. When a repository writes the file, it lists every exception that is still open, whenever it was recorded. An exception that has ended is left to the decision record.

**The file's name.** `docs/STANDARDS.md` has the same file name as this document. The paths differ, and the name says what the file is about. That is no different from `README.md`: a repository may hold several under different paths, and readers are used to telling them apart by where they are. A repository's file begins by saying that it is that repository's statement, and links to this document, so that a reader who opens it knows which one they have.

**How this amends [DEC-4](DEC-4.md), in one respect.** DEC-4 has a repository record its adoption, its version and its exceptions in decisions. It still does. It now also keeps the file, and writes or updates it when it moves to a newer version.

Three alternatives were considered:

- **Decisions alone, as before.** Nothing new to keep in step. But the current state stays slow to find, and nothing can check it.
- **The file in place of the decisions.** One record, and no risk that two disagree. But a file that is edited in place loses the reasons and the history, which the decision record keeps.
- **A section of each repository's README.** No new file. But a README has no fixed shape, so a script could not read it, and its place in the README would differ in each repository.

This has two costs:

- **Two records can drift apart.** The file is a second copy of facts that decisions hold. The decisions are right where the two disagree, which limits the harm, and any pull request may put a difference right. Only a reviewer checks it.
- **Each repository has a file to write.** One that has moved through several versions has to collect its open exceptions from each decision.

**What checks this.** The reviewer checks that a pull request which records an adoption, a move or an exception also updates the file. A repository that pins this document, as a submodule or otherwise, can check by script that the file's version is the pinned one, and that no review date in it has passed. No tool here checks either.

**Whether any repository already follows it.** None does yet. The first repository to adopt this version writes its file from its existing decisions, and records in its adopting decision how well the file and the decisions could be kept in step.

**One change.** This is in the same pull request as [DEC-37](DEC-37.md). That decision says why.

**Obligations.**

- **Keep `docs/STANDARDS.md`** in every repository that has adopted standards. Write it when the repository moves to this version.
- **Give in it** the version followed, the standards adopted and not adopted, and each open exception, with a link to the decision behind each.
- **Begin it** by saying that it is the repository's own statement, with a link to the standards.
- **Change it with a decision,** or when an exception ends as its decision says. Correct it in any pull request where it disagrees with the decisions.
- **Keep the repository's own rules out of it.** They are decisions.
