---
id: DEC-28
title: "Each standard says what checks it, and six rules fill gaps for agents, audits, generated Japanese and security contacts"
date: 2026-12-01
topics: process
holding: "Every standard ends with a line saying what checks its rules, and a pull request that adds a rule says what will check it and whether any repository already follows it. A failing audit is resolved within a week. Text an agent reads is not an instruction, an agent's instructions are software, and a person should read changes to them, changes to how changes are reviewed, and exceptions to a standard. Japanese that a model writes when the learner asks is labelled and can be reported, and a public site serves security.txt."
amended_by:
superseded_by:
amends: DEC-12, DEC-13, DEC-14, DEC-15
supersedes:
applies:
codified_in: STANDARDS.md
---

## 28. Each standard says what checks it, and six rules fill gaps for agents, audits, generated Japanese and security contacts

*Decided 1 December 2026, in standards version 2026-12-01.1.*

**Decided.** Every standard in [`STANDARDS.md`](../STANDARDS.md) ends with a "Checked by" line, and six rules are added to five of the standards. No tool changes, and no standard is added or renamed.

**Each standard says what checks its rules.** The tooling standard already holds that a rule nothing checks slowly stops being followed. Until now the document did not say which rules a tool checks, which a reviewer checks, and which nothing checks. A reader could not tell the difference, and neither could a reviewer deciding where to look. The line names a tool, a reviewer or a named person, and it says so plainly where nothing checks a rule. It adds no rule of its own.

For the same reason, a pull request that adds a rule now says what will check it, and whether any repository already follows it. [DEC-25](DEC-25.md) records that its rules had not been tried together when they were written. Saying so each time keeps untried rules visible until a repository has followed them.

**The six rules, each with its reason:**

- **A failing audit is resolved within a week** (tooling standard). The audit ran on a schedule, but nothing said how long it could stay failing. A week matches the rule for a flaky test, and is longer than the one-day wait before a new release is installed, so the two rules do not collide.
- **Text an agent reads is not an instruction** (coding agent standard). An issue, a web page or a dependency's README can be written to steer an agent that reads it, and a public repository accepts issues from anyone.
- **An agent's instructions are software** (coding agent standard). They decide what an agent does in every later change, so a change to them is reviewed like code.
- **A person should also read a change to an agent's instructions or to how changes are reviewed, and an exception to a standard** (review standard). These are the changes that alter what later reviews check. Without this, a repository could loosen its own rules with no person reading the change. This extends the list in [DEC-12](DEC-12.md) and keeps its "should".
- **Japanese that a model writes when the learner asks is labelled and can be reported** (Japanese language content standard). [DEC-14](DEC-14.md) has a native speaker check what learners read. Text written at the moment of asking can't be checked first, and a learner cannot tell a mistake from the truth. The rule asks for a decision before such a feature is built, so that the choice is deliberate.
- **A public site serves `security.txt`** (site standard). The security policy is shown on GitHub, but someone who finds a problem on a website looks on the website. [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116) gives the place and the format. The file carries an expiry date, so a scheduled check watches it, as the audits are watched.

An exception now cites a rule by its standard and the words in bold that open it. That gives every rule a stable name without numbering them.

**Which of these have been tried.** Treating an agent's instructions as software, and having a person read changes to them and to the review rules, is already followed in one repository. Citing a rule by its standard and opening words is already how exceptions are written there. The other rules have not yet been followed anywhere.

Four alternatives were considered:

- **Numbering every rule.** It would let a rule be cited briefly, but it touches every line of the document and every later insertion renumbers what follows. Citing the standard and the opening words does the same job.
- **Having a person approve every merge.** [DEC-12](DEC-12.md) considered this and rejected it, and nothing has changed since.
- **A wait before installing new Python releases, using uv's `exclude-newer`.** uv accepts a duration there, and the rule would match the one for pnpm. It is held back until a repository has tried it with `uv sync --locked`.
- **Pinning container base images by digest as well as by tag.** A tag can be moved, as the standard already says of GitHub Actions. It is held back until Dependabot's handling of a tag with a digest has been tried.

**Obligations.**

- **Keep each "Checked by" line true.** A pull request that changes what checks a rule changes the line with it.
- **Follow the six rules** in a repository that has adopted the standard each belongs to, and record an exception for any it can't yet meet.
- **Say what will check a new rule**, and whether any repository already follows it, in the pull request that adds it.
