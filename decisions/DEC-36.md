---
id: DEC-36
title: "Review agents: recommended names, and what a shared name means"
date: 2026-12-09
topics: process
holding: "The review standard recommends four names for review agents, each with the question it answers: engineer-review, architect-review, sre-review and cyber-assurance. An agent with one of those names answers that question in every repository. Its definition says what its verdict means, and the repository's instruction files name the gate, which should be engineer-review. An agent is taken from the repository being worked in, and a copied definition is rewritten and reviewed there. A review agent returns APPROVE or REQUEST CHANGES, starts with no memory of how the work was written, never commits or merges, and should change nothing but its own report."
amended_by: DEC-41, DEC-43, DEC-45
superseded_by:
amends: DEC-12
supersedes:
applies:
codified_in: STANDARDS.md, Review standard, Review agents
---

## 36. Review agents: recommended names, and what a shared name means

*Decided 9 December 2026, in standards version 2026-12-09.2.*

**Decided.** The review standard gains a section, [Review agents](../STANDARDS.md#review-agents). It recommends four names for the coding agents that a repository defines to review work, and adds five rules. No tool is added.

**Why.** `HST-REV-1` lets the reviewer of a change be "a separate coding agent that is told the change's purpose and nothing about how it was written". The standards said nothing more about such an agent: not what to call it, what it judges, or what its verdict means.

Three of heruhane's repositories now define review agents, and two names are in all three. Repositories copy such definitions from one another. The names have stayed the same while the jobs have changed. In one repository, an approval from `engineer-review` is what a merge waits for. In another, the same name gives advice, and a different agent is the gate. A person or an agent who moves between them can take an approval to mean more than it does.

The copying is useful, and will go on. So the standards say what a copy keeps and what it may change. The name keeps its question. Everything else is the repository's own choice, and the definition says what was chosen.

**The names.** Each of the four is in use in at least one repository. The questions in the table are the ones those agents already answer.

- **`engineer-review` and `architect-review`** are in all three repositories. One judges code, and the other judges structure.
- **`sre-review` and `cyber-assurance`** are in one repository, which holds infrastructure. They are named here so that the next repository to need one starts from the same question.

The names are recommended, and none is required. A site with no service to run has no use for `sre-review`. A repository may define other agents, for review or for other work, and these rules say nothing about an agent that does not review.

**The rules, each with what checks it.**

- **`HST-REV-4`, a shared name means a shared question.** This is the one thing a copy keeps. It lets a person read "`architect-review` approved" in any repository and know what was judged, though not what the approval allows. Nothing checks it. The reviewer of a change to a definition sees only one repository.
- **`HST-REV-5`, an agent's definition says what its verdict means.** Whether a merge waits for a verdict is the fact most likely to be assumed wrongly, so the definition states it, and the instruction files name the gate. The gate should be `engineer-review`, because `HST-REV-2` describes that agent's job. "Should" marks a default: a repository with a reason to choose another gate says why, and needs no exception. Whatever the gate is, what `HST-REV-2` asks is still checked. The reviewer checks this rule when a definition or the instruction files change.
- **`HST-REV-6`, take an agent from the repository you are working in.** This is the other half of `HST-REV-5`. A definition that states its own authority helps only if that definition is the one read. A copied definition holds another repository's facts, such as its tools, its paths and its decisions, so it is rewritten and then reviewed as new (`HST-AGT-5`). It has no duty to stay in step with its source. The reviewer checks a copy when it arrives. Nothing checks what an agent or a person assumes.
- **`HST-REV-7`, a review agent returns one of two verdicts.** Every review agent in use already does. Two fixed verdicts mean that a report from any repository can be read the same way, and that a required check can record it. A conditional approval is left out because it leaves the author to decide whether the condition was met. The standards do not fix the sections of a report, which differ with the agent's job.
- **`HST-REV-8`, a review agent only reviews.** The first part restates `HST-REV-1` for an agent that has a definition. The rest keeps the reviewer and the author apart: an agent that could commit the work, or merge it, would be passing something it had a hand in. So it never does either. Changing nothing but its own report is a default, marked by "should". One repository lets its `engineer-review` make a small fix that its own test has shown to be right, and list it for the author to read and commit. That keeps the author responsible for every line, so the rule allows it where a repository says why. A verdict that the gate records is also allowed. The reviewer checks this when a definition changes. Nothing stops an agent from doing more than its definition allows.

**How this amends [DEC-12](DEC-12.md), in one respect.** The review standard gains the section and its five rules. `HST-REV-1` to `HST-REV-3` are unchanged.

**Whether any repository already follows these.** In the three repositories with review agents:

- `HST-REV-4` and `HST-REV-7` are already met by the agents with these names. Each answers its name's question, and each returns one of the two verdicts.
- `HST-REV-8` is met. No review agent commits or merges. In two repositories a review agent changes nothing but its own report. In the third, `engineer-review` may make a small fix, under a decision of that repository's own.
- `HST-REV-5` is met in two repositories, where each definition says whether a merge waits for its verdict, and the instruction files say which agent a merge waits for. The third was not checked against it.
- `HST-REV-6` describes how the definitions are meant to be made. Whether each copy was reviewed where it arrived was not checked.

So these rules mostly write down a practice. The first repository to adopt this version checks its definitions and instruction files against each rule.

Three alternatives were considered:

- **Shared definitions, kept in this repository.** Every repository would use the same text. But this repository is public, and a definition holds detail about its own repository. Most of each definition is about one repository's tools, so little could be shared.
- **A different name wherever a definition differs.** No two definitions are the same, so every agent would have its own name. The shared names are useful because they say what is judged.
- **Making the name fix the authority as well.** `engineer-review` would then be the gate everywhere. But a repository that runs a service has reason to make another agent the gate, so the gate is a default and not a rule.

This has two costs:

- **A name can still mislead.** The rules make a definition say what its verdict means. They do not make anyone read it.
- **Four names is more than most repositories need.** The table may read as a list of agents to have. It is a list of names to use when the job is needed.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). The names and the five rules are one change: the rules are about the names, and the names mean nothing without them.

**Obligations.**

- **Use a name in the table only for its question.** Rename an agent that answers a different one.
- **Say in each review agent's definition** whether a merge waits for its verdict, and what it writes and where.
- **Name the gate** in the repository's instruction files.
- **Rewrite a copied definition** for the repository it arrives in, and have it reviewed there.
- **Say why,** in a decision or the definition, where a review agent may change more than its own report.
