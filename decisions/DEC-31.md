---
id: DEC-31
title: "The policy for reporting a vulnerability is in the security standard, and SECURITY.md repeats it for the person reporting"
date: 2026-12-01
topics: process, security
holding: "The policy for reporting a vulnerability is part of the security standard in STANDARDS.md. SECURITY.md repeats it for the person reporting, links to the standard and adds no rule of its own. A change to the policy is made in both, in the same pull request."
amended_by: DEC-41
superseded_by:
amends: DEC-18
supersedes:
applies:
codified_in: STANDARDS.md, Security standard
---

## 31. The policy for reporting a vulnerability is in the security standard, and SECURITY.md repeats it for the person reporting

*Decided 1 December 2026, in standards version 2026-12-01.2.*

**Decided.** The policy for reporting a vulnerability is added to the [security standard](../STANDARDS.md#reporting-a-vulnerability). [`SECURITY.md`](../SECURITY.md) stays, and still gives the whole policy to the person reporting. The policy itself does not change.

`STANDARDS.md` is the one document that holds everything. [DEC-26](DEC-26.md) made this so for the contributing rules. Until now the reporting policy was the one piece of security text that was only in `SECURITY.md`, so it was in no version of the standards.

**`SECURITY.md` is not shortened to a summary**, as `CONTRIBUTING.md` was. GitHub shows it as the security policy of every heruhane repository that has none of its own, so someone who has found a problem arrives there first. That person is not a contributor. They should not have to open a long engineering document to learn what to put in a report, how far to test, and what to expect. So the page still says all of that, and speaks to its reader as "you". The standard has the same policy, written as the other standards are. If the two ever differ, the standard is right.

This keeps one short policy in two places. [DEC-26](DEC-26.md) avoided that for the contributing rules, because two texts can become different. It is accepted here because the policy is short, and because its reader comes from outside.

Two details of the page follow from who reads it:

- **Its links to the standard are full web addresses.** GitHub shows the page on other repositories, so a link must not depend on where the page is shown.
- **It does not summarise the four rules of the security standard.** The standard's "Checked by" line says that nothing checks several of them. A public page should not state as fact what nothing checks.

The policy has no rule codes. It is the organisation's policy towards people outside it, and not a rule that a repository follows or records an exception to.

This amends [DEC-18](DEC-18.md) in one respect: the security standard gains the reporting policy as a subsection. Its four rules are unchanged. DEC-18 notes that `SECURITY.md` says plainly that no response time is promised. It still does, and the standard now says so too.

Two alternatives were considered:

- **Keeping the policy only in `SECURITY.md`.** That leaves text that is in no version of the standards.
- **Shortening `SECURITY.md` to a summary with the link for reporting.** This was drafted, and rejected on review. The person reporting would have had to open the standards to learn what to include and what to expect.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). This change does not depend on the others of this version. It is in the same pull request because the owner chose to review and merge them together.

**What checks this.** Nothing checks how a report is handled, and the standard's "Checked by" line now says so. The reviewer of a pull request checks that `SECURITY.md` still matches the standard. No tool compares them.

**Obligations.**

- **Change the reporting policy in `STANDARDS.md` and in `SECURITY.md`** in the same pull request.
- **Keep in `SECURITY.md` only what the person reporting needs**, with no rule that is not in the standard, and with full web addresses in its links.
