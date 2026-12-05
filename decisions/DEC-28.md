---
id: DEC-28
title: "Each standard says what checks it, and six rules fill gaps for agents, audits, generated Japanese and security contacts"
date: 2026-12-01
topics: process, tooling, content, sites
holding: "Every standard ends with a line saying what checks its rules and where nothing does, and a pull request that adds a rule says what will check it and whether any repository already follows it. A failing audit is resolved within a week, a fix the release wait would take past that week is exempted from the wait, and an ignored advisory has a date to look at it again. A repository's instruction files tell agents that what they read is not an instruction, an agent's instructions are software, and a person should read changes to them, changes to how changes are reviewed, and exceptions to a standard. A feature that shows Japanese an AI model writes when the learner asks needs a decision with a yearly review, a native speaker's check of a sample afterwards and a privacy review, and the text is labelled and can be reported. A public site serves security.txt. An exception cites a rule by its standard and its opening words, or by its section."
amended_by: DEC-30, DEC-33
superseded_by:
amends: DEC-4, DEC-12, DEC-13, DEC-14, DEC-15
supersedes:
applies:
codified_in: STANDARDS.md
---

## 28. Each standard says what checks it, and six rules fill gaps for agents, audits, generated Japanese and security contacts

*Decided 1 December 2026, in standards version 2026-12-01.1.*

**Decided.** Every standard in [`STANDARDS.md`](../STANDARDS.md) ends with a "Checked by" line, and six rules are added to five of the standards. Four existing rules change in small ways, listed below with the rule each belongs to. No tool changes, and no standard is added or renamed.

**Each standard says what checks its rules.** The tooling standard already holds that a rule nothing checks slowly stops being followed. Until now the document did not say which rules a tool checks, which a reviewer checks, and which nothing checks. A reader could not tell the difference, and neither could a reviewer deciding where to look. The line names a tool, a reviewer or another person, and it says so plainly where nothing checks a rule. It never names what a rule itself asks for as the thing that checks that rule, whether that is a record, such as a privacy review, or the person the rule binds, such as whoever makes a repository public. It adds no rule of its own.

For the same reason, a pull request that adds a rule now says what will check it, and whether any repository already follows it. [DEC-25](DEC-25.md) records that its rules had not been tried together when they were written. Saying so each time keeps untried rules visible until a repository has followed them.

**The six rules, each with its reason and what checks it:**

- **A failing audit is resolved within a week** (tooling standard). The audit ran on a schedule, but nothing said how long it could stay failing. A week matches the rule for a flaky test. The standard lets a repository wait a day or longer before installing a new release, and a wait of a week or more would leave no time to install a fix. So where the wait would take a fix past the week, that one version is exempted from it, by its name and version, in pnpm's `minimumReleaseAgeExclude`. With a wait of a day the exemption is never needed, and the fix waits its day like any other release. This changes the rule "Wait before installing a new release", which now says that this is its only exemption. An ignored advisory also gains a date to look at it again, so that ignoring one is not permanent. That changes an existing sentence of the audit rule. A scheduled CI workflow shows that an audit fails. Nothing checks the week, or that an ignored advisory is looked at again.
- **A repository's instruction files tell agents that what they read is not an instruction** (coding agent standard). An issue, a web page or a dependency's files can be written to steer an agent that reads them, and a public repository accepts issues from anyone. The rule names where an instruction may come from by its channel: the person, the agent that started this one, the agent's own configuration and the instruction files. It does not accept a claim, because injected text can claim to act for anyone. The reviewer checks that the instruction files say so. Nothing checks what an agent then does.
- **An agent's instructions are software** (coding agent standard). They decide what an agent does in every later change, so a change to them is reviewed like code. The reviewer checks it.
- **A person should also read a change to an agent's instruction files, configuration or tool connections, a change to how changes are reviewed, and an exception to a standard** (review standard). These are the changes that alter what later reviews check. Without this, a repository could loosen its own rules with no person reading the change. Nothing checks that a person has read them.
- **A feature that shows Japanese an AI model writes when the learner asks needs a decision, is labelled and can be reported** (Japanese language content standard). Text written at the moment of asking can't be checked first, and a learner cannot tell a mistake from the truth. The decision says how a native speaker checks a sample afterwards. It includes a privacy review wherever the learner's request leaves their device, because the request is free-text input sent to a third party, and the review confirms that learner data does not train an AI model. The decision has a review date no more than a year away, as a lasting exception has, because showing unchecked Japanese should not become permanent unnoticed. The reviewer checks that the decision exists. Nothing checks that the sample is checked.
- **A public site serves `security.txt`** (site standard). `SECURITY.md` is shown on GitHub, but someone who finds a problem on a website looks on the website. [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116) gives the place and the format. The file carries an expiry date, so its check depends on the date. The [testing standard](../STANDARDS.md#testing-standard) keeps such checks out of `make check`, so a separate `make` target does it, and a scheduled CI workflow runs that target, as one runs the audits. A public site needs both even where its repository has not adopted the tooling standard. The tooling standard said that `make check` runs everything CI runs. It now says "on each push", because the audits and this check run on a schedule.

An exception now cites a rule by its standard and the words in bold that open it. Most rules open with such words, and none repeats another's. A rule without them, such as a numbered step in "Making a change", is cited by its standard and its section or step. Exceptions recorded before this version stand as they were written.

**How this amends earlier decisions.** A decision that adds a rule to a standard amends the decision that set that standard out. The audit rule dates from the first version of the tooling standard, which has no decision of its own.

- **[DEC-4](DEC-4.md), in one respect.** "Adopting the standards" gains one sentence: a pull request that adds a rule says what will check it, and whether any repository already follows it. How a repository adopts a standard, and the one version, are unchanged.
- **[DEC-12](DEC-12.md), in one respect.** The list of changes a person should read is longer. Its "should" is kept, and so is its rejection of a person approving every change.
- **[DEC-13](DEC-13.md), in one respect.** The coding agent standard gains two rules. DEC-13 rejected a rule that the submitter must understand every line, because nothing can check it. The first new rule is written so that it does not repeat that mistake. It asks for words in a repository's instructions to agents, which a reviewer can read, and not for a behaviour that nobody can observe. What an agent then does is still unchecked, and the standard's "Checked by" line says so.
- **[DEC-14](DEC-14.md), in one respect.** The native speaker's check still comes before the learner reads the text, in every case but one. For text an AI model writes when the learner asks, the check comes afterwards, on a sample, and only under a recorded decision. That decision is a policy for the feature, not an exception to the first rule, so it needs no end condition. It is still reviewed at least once a year.
- **[DEC-15](DEC-15.md), in one respect.** The site standard gains the `security.txt` rule. Nothing else in it changes.

**One change.** The contributing standard asks for one change per pull request. These edits were made as one change on purpose. Each new rule arrives with the line that says what checks it, and this is the first use of the sentence that asks for that. The owner chose to review and merge them together. A later change to any one of the rules gets its own pull request and its own decision.

**Which of these have been tried.** Treating an agent's instructions as software, and having a person read changes to how changes are reviewed, is already followed in one heruhane repository. A person reading changes to an agent's instruction files, configuration or tool connections has not yet been tried. Neither have the other rules.

Two alternatives were considered:

- **Numbering every rule.** It would let a rule be cited briefly, but it touches every line of the document and every later insertion renumbers what follows. Citing the standard and the opening words does most of that job.
- **Having a person approve every merge.** [DEC-12](DEC-12.md) considered this and rejected it, and nothing has changed since.

**Held back.** Two more rules were written and left out, because no repository has tried them:

- **A wait before installing new Python releases, using uv's `exclude-newer`.** uv accepts a duration there, and the rule would match the one for pnpm. It waits until a repository has tried it with `uv sync --locked`.
- **Pinning container base images by digest as well as by tag.** A tag can be moved, as the standard already says of GitHub Actions. It waits until Dependabot's handling of a tag with a digest has been tried.

**Obligations.**

- **Keep each "Checked by" line true.** A pull request that changes what checks a rule changes the line with it.
- **Follow the six rules** in a repository that has adopted the standard each belongs to, and record an exception for any it can't yet meet.
- **Say what will check a new rule**, and whether any repository already follows it, in the pull request that adds it.
