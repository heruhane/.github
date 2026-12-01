---
id: DEC-30
title: "Each rule in a standard has a code that is never reused"
date: 2026-12-01
topics: process
holding: "Each rule in a standard has a code such as HST-SEC-1: HST for the heruhane standards, three letters for the standard, and a number. A code is given once and never reused, and rules are never renumbered. A new rule takes the next unused number, a changed rule keeps its code, and a removed rule's code is retired and listed. An exception cites a rule by its code."
amended_by:
superseded_by:
amends: DEC-28
supersedes:
applies:
codified_in: STANDARDS.md, Rule codes
---

## 30. Each rule in a standard has a code that is never reused

*Decided 1 December 2026, in standards version 2026-12-01.2.*

**Decided.** Each rule in a standard has a code, such as `HST-SEC-1`. `HST` stands for the heruhane standards. The three letters name the standard, and the number names the rule. [Rule codes](../STANDARDS.md#rule-codes) lists the letters for each standard and says how codes are given, kept and retired.

Until now a rule was cited by its standard and the words in bold that begin it ([DEC-28](DEC-28.md)). That works, but it is long, and it ties a citation to the rule's wording. A rule's opening words could not be improved without breaking every exception that cited them. A code is short, it can be searched for, and it stays the same when the words change.

**Numbers work as decision numbers do.** A decision's number is given once and never reused. Rule codes follow the same practice:

- **A code is given once**, and rules are never renumbered. An exception or a commit message that cites `HST-SEC-3` always means the same rule.
- **A new rule takes the next unused number**, wherever it is placed in its standard. The numbers stop matching the reading order over time. That is the cost of never renumbering.
- **A rule keeps its code when it changes**, in its wording or in what it asks. Giving a changed rule a new code would break citations on every real change. A decision that cites a code already names the version of the standards it follows, so the version history shows what the rule said then.
- **A rule that moves to another standard gets a new code**, and a removed rule's code is retired. Retired codes are listed in the document, so that a reader who meets one can find out what happened to it.

**What has a code.** The 125 rules in the fifteen standards: every item that begins with words in bold, and the five steps of "Making a change". The tooling standard has one run of numbers for its criteria, its principles and its rules, because a code should not change when a rule moves between subsections. The tools in the tables have no code, because an exception already names the tool. The opening paragraphs of a standard or section have none either, and are cited by standard and section, as before. The principles, the scope and the other parts outside the standards are not rules that an exception can cite.

**How this amends [DEC-28](DEC-28.md), in two respects.** DEC-28 had an exception cite a rule by its standard and its opening words. It now cites the code. Exceptions recorded before this version stay valid as written. DEC-28 also considered numbering every rule and rejected it, for two reasons: it touches every line, and every later insertion renumbers what follows. The first is a cost paid once, in this change. The second does not arise, because a new rule takes the next unused number and nothing is renumbered.

Three alternatives were considered:

- **The prefix `HES`**, for the heruhane engineering standards. It matches the document's full name. `HST` was preferred by the owner, and reads as "heruhane standards".
- **A run of numbers for each subsection of the tooling standard.** The codes would be shorter, but a rule would need a new code whenever the subsections were rearranged.
- **A new code whenever a rule changes what it asks.** It would make every code mean exactly one text. It was rejected because the version already does that job.

**One change.** The contributing standard asks for one change per pull request (`HST-CON-9`). The codes were added in the same pull request as the plain English rewrite of [DEC-29](DEC-29.md), because the owner chose to review and merge them together. Both touch every rule, and the codes are what allow the rule names to be reworded later.

**What checks this, and whether it has been tried.** The reviewer of a pull request to the standards checks that a new rule has the next unused code and that no code is reused or renumbered. No tool checks it yet. No repository has cited a code yet.

**Obligations.**

- **Give a new rule the next unused number in its standard**, and never reuse or renumber a code.
- **List a retired code** under "Retired codes" in `STANDARDS.md`, with the version that retired it and the code that replaced it, if there is one.
- **Cite a rule by its code** in an exception recorded from this version on.
