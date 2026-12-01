---
id: DEC-31
title: "The policy for reporting a vulnerability is in the security standard, and SECURITY.md is a summary of it"
date: 2026-12-01
topics: process
holding: "The policy for reporting a vulnerability is part of the security standard in STANDARDS.md. SECURITY.md is a short summary of the security standard that keeps the link for reporting, links to the full text and adds no rule of its own."
amended_by:
superseded_by:
amends: DEC-18
supersedes:
applies:
codified_in: STANDARDS.md, Security standard
---

## 31. The policy for reporting a vulnerability is in the security standard, and SECURITY.md is a summary of it

*Decided 1 December 2026, in standards version 2026-12-01.2.*

**Decided.** The policy for reporting a vulnerability moves from `SECURITY.md` into the [security standard](../STANDARDS.md#reporting-a-vulnerability). [`SECURITY.md`](../SECURITY.md) stays, as a short summary of the security standard. The policy itself does not change.

`STANDARDS.md` is the one document that holds everything. [DEC-26](DEC-26.md) made this so for the contributing rules, and left `CONTRIBUTING.md` as a summary. Until now the reporting policy was the one piece of security text that was only in `SECURITY.md`. It now has the same arrangement as the contributing rules: the full text in the standard, and a short page that links to it.

`SECURITY.md` is kept because GitHub shows it as the security policy of every heruhane repository that has none of its own. Someone who has found a problem arrives there first. So the summary still says to report privately and still gives the link for reporting. The site standard's `security.txt` rule (`HST-WEB-11`) points to the way of reporting that `SECURITY.md` names, and that still works.

The policy has no rule codes. It is the organisation's policy towards people outside it, and not a rule that a repository follows or records an exception to.

This amends [DEC-18](DEC-18.md) in one respect: the security standard gains the reporting policy as a subsection. Its four rules are unchanged.

The alternative was to keep the policy only in `SECURITY.md` and add a summary of the standard below it. That leaves text that is in no version of the standards.

**What checks this.** Nothing checks how a report is handled, and the standard's "Checked by" line now says so. The reviewer of a pull request checks that `SECURITY.md` still matches the standard.

**Obligations.**

- **Change the reporting policy in `STANDARDS.md`**, and update `SECURITY.md` in the same pull request if its summary no longer matches.
- **Keep `SECURITY.md` short**, with the link for reporting, and with no rule that is not in the standard.
