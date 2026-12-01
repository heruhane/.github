---
id: DEC-30
title: "Each rule in a list has a code, and a code is never reused"
date: 2026-12-01
topics: process
holding: "Each rule in a list in a standard has a code such as HST-SEC-1: HST for the heruhane standards, three letters for the standard, and a number. A code is given once and never reused, and rules are never renumbered. A new rule takes the next unused number, a changed rule keeps its code, and a removed rule's code is retired and listed. A version history entry names the code of each rule its version adds, changes or retires, and a repository that moves to that version reads again its exceptions to those rules. An exception cites a rule by its code."
amended_by:
superseded_by:
amends: DEC-4, DEC-28
supersedes:
applies:
codified_in: STANDARDS.md, Rule codes
---

## 30. Each rule in a list has a code, and a code is never reused

*Decided 1 December 2026, in standards version 2026-12-01.2.*

**Decided.** Each rule in a list in a standard has a code, such as `HST-SEC-1`. `HST` stands for the heruhane standards. The three letters name the standard, and the number names the rule. [Rule codes](../STANDARDS.md#rule-codes) lists the letters for each standard and says how codes are given, kept and retired.

Until now a rule was cited by its standard and the words in bold that begin it ([DEC-28](DEC-28.md)). That works, but it is long, and it ties a citation to the rule's wording. A rule's opening words could not be improved without breaking every exception that cited them. A code is short, it can be searched for, and it stays the same when the words change.

**Numbers work as decision numbers do.** A decision's number is given once and never reused. Rule codes follow the same practice:

- **A code is given once**, and rules are never renumbered. An exception or a commit message that cites `HST-SEC-3` always means the same rule.
- **A new rule takes the next unused number**, wherever it is placed in its standard. The numbers stop matching the reading order over time. That is the cost of never renumbering.
- **A rule keeps its code when it changes**, in its wording or in what it asks. Giving a changed rule a new code would break citations on every real change. But an exception recorded against a rule must not quietly cover whatever the rule asks later. So the version history entry for a change names the code of each rule it changes, and a repository that moves to that version reads again its exceptions to those rules.
- **A rule that changes too much is replaced.** The test is whether an exception to the old rule could sensibly apply to the new one. If it could not, the old code is retired and the new rule takes a new code.
- **A rule that moves to another standard gets a new code**, and a removed rule's code is retired. When a rule is split, one part keeps the code. When two rules are joined, the result keeps one of the codes and the other is retired. Retired codes are listed in the document, so that a reader who meets one can find out what happened to it.

**What has a code.** The 117 rules in lists in the fifteen standards. They are the list items that begin with words in bold, and the five steps of "Making a change", apart from the two lists named below. The tooling standard has one run of numbers for its criteria and its rules, because a code should not change when a rule moves between subsections.

**What has no code.**

- **The tools in the tables.** An exception already names the tool.
- **The eight principles for running tools.** The standard says that its rules apply them. A repository that cannot follow "One way to run everything" cannot follow `HST-TLG-17`, "Give every check a `make` target". With a code on each, an exception would have two codes to choose from. So an exception cites the rule. A few things are asked only by a principle, such as recording a decision when a check is made less strict for the whole repository. Those are cited by standard and section. The six criteria for choosing a tool keep their codes, because `HST-TLG-28` and "Not yet covered" ask a repository to apply them, and a decision such as [DEC-8](DEC-8.md) records an exception to one.
- **A requirement that is in a paragraph and not in a list.** An example is the start of the service standard: a project that needs a server first records a decision saying why. There are few of these. Giving each a code would mean rewriting it as a list item with a new name. They are cited by standard and section, as before.
- **The policy for reporting a vulnerability** ([DEC-31](DEC-31.md)). It is the organisation's policy towards people outside it, and not a rule for a repository.
- **The principles, the scope and the other parts outside the fifteen standards.** They are not rules that an exception can cite.

**The letters.** The three letters are chosen to be easy to recognise, and they are not always the first three letters of a standard's name. `CTG` is contributing, `TLG` is tooling and `LCG` is licensing, each ending in the G of the name. `SVC` is service, which keeps it apart from `SEC` for security. `JPL` is Japanese language content. `WEB` is the site standard, which covers websites and web apps. The letters name the subject and not the title, so a standard can be renamed and keep them. They cannot change after this version, because a code is never reused.

**How this amends earlier decisions.**

- **[DEC-28](DEC-28.md), in two respects.** DEC-28 had an exception cite a rule by its standard and its opening words. It now cites the code. Exceptions recorded before this version stay valid as written. DEC-28 also considered numbering every rule and rejected it, for two reasons: it touches every line, and every later insertion renumbers what follows. The first is a cost paid once, in this change. The second does not arise, because a new rule takes the next unused number and nothing is renumbered.
- **[DEC-4](DEC-4.md), in two respects.** A pull request to the standards now follows Rule codes, and names in its version history entry the code of each rule it adds, changes or retires. A repository that moves to a newer version now reads again its exceptions to the rules that the history names as changed.

Three alternatives were considered:

- **The prefix `HES`**, for the heruhane engineering standards. It matches the document's full name. `HST` was preferred by the owner, and reads as "heruhane standards".
- **A run of numbers for each subsection of the tooling standard.** The codes would be shorter, but a rule would need a new code whenever the subsections were rearranged.
- **A new code whenever a rule changes what it asks.** It would make every code mean exactly one text. It was rejected because most changes are small, and each would break every citation of the rule. Naming the changed codes in the version history protects an exception without that cost.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). The codes were added in the same pull request as the plain English rewrite of [DEC-29](DEC-29.md), because the owner chose to review and merge them together. Both touch every rule, and the codes are what allow the rule names to be reworded later.

**What checks this, and whether it has been tried.** The reviewer of a pull request to the standards checks three things: that a new rule has the next unused code, that no code is reused or renumbered, and that the version history entry names the codes. No tool checks them yet. Nothing checks that a repository reads its exceptions again when it moves to a newer version. That depends on whoever records the move. No repository has cited a code yet.

**Obligations.**

- **Give a new rule the next unused number in its standard**, and never reuse or renumber a code.
- **List a retired code** under "Retired codes" in `STANDARDS.md`, with the version that retired it and the code that replaced it, if there is one.
- **Name in each version history entry** the code of each rule that the version adds, changes or retires.
- **Cite a rule by its code** in an exception recorded from this version on, and say which part where the rule has several.
- **Read an exception again** when moving to a version whose history names its rule as changed.
