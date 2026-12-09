---
id: DEC-41
title: "The standards are cut to what a repository needs, and the size limit returns to 64 KiB"
date: 2026-12-09
topics: process
holding: "STANDARDS.md says only what a repository needs written down in order to write good software. Configuration detail, step-by-step instructions and the rules for running a service leave it, and 23 rule codes are retired. The document is kept within 64 KiB, which is 65,536 bytes, in place of 128 KiB. The policy for reporting a vulnerability is SECURITY.md alone."
amended_by: DEC-42, DEC-43
superseded_by:
amends: DEC-15, DEC-22, DEC-25, DEC-26, DEC-31, DEC-32, DEC-35, DEC-36, DEC-39
supersedes:
applies:
codified_in: STANDARDS.md, every standard; Adopting the standards; Rule codes
---

## 41. The standards are cut to what a repository needs, and the size limit returns to 64 KiB

*Decided 9 December 2026, in standards version 2026-12-09.6.*

**Decided.** [`STANDARDS.md`](../STANDARDS.md) is cut from 70,540 bytes to 39,265. It keeps all fifteen standards and 104 of its 127 coded rules. It is kept within 64 KiB, which is 65,536 bytes, in place of 128 KiB. No tool is added or replaced.

**Why.** The owner set a size limit because the standards were becoming too long for projects to follow ([DEC-32](DEC-32.md)). [DEC-35](DEC-35.md) doubled that limit, and recorded that the concern remained. The owner then asked what a repository needs written down here in order to write good software. Much of the document was something else:

- **Configuration detail.** How to write a Lefthook job, where to set `PATH` in a development container, which Docker option names a container. A repository copies these from a working repository. A rule cannot be kept current as fast as the tools change.
- **Step-by-step instructions.** Five rules gave the Git commands for making a branch and a pull request.
- **Rules for things that do not exist yet.** The service standard set backup and incident rules for services that nobody runs.
- **Reasons and repetition.** The document says that its reasons are in `decisions/`, but many rules still carried theirs. The scope, the principles for running tools and the rules often said the same thing.

A shorter document is read. A rule in it can also be checked, and the document said of many rules that nothing checked them.

**What leaves the document.** Each of these is now a practice. A repository may follow it, and nothing in the standards asks it to. The text is still in [version 2026-12-09.5](https://github.com/heruhane/.github/blob/fb16a96d57d02de2e0678be777fdfeee8e9f7589/STANDARDS.md), for a repository that wants it.

- **Most development container rules.** Three stay: set up with `make setup` (`HST-TLG-29`), pin what the image is built from (`HST-TLG-31`), and keep secrets out (`HST-TLG-38`).
- **The configuration of Git hooks.** `HST-TLG-14` and `HST-TLG-18` still say what the hooks must and must not do.
- **The Git steps for making a change.** `HST-CTG-4` now says the whole of it in one rule.
- **The table of review agent names, and two of the rules about them.** `HST-REV-5`, `HST-REV-7` and `HST-REV-8` stay.
- **The rules for running a service**, apart from `HST-SVC-1`. The decision that a service needs now also says how it is backed up, restored, monitored and supported, and how an incident is handled.
- **The principles for running tools**, which the rules already apply, and the lists "Not yet covered" and "Tools to watch".
- **The sitemap and `robots.txt` rule**, `HST-WEB-10`.

**The size limit.** The limit is 64 KiB again, as [DEC-32](DEC-32.md) first set it. The document is 60% of that. DEC-32's other rules about size stand: a pull request at the limit cuts words or moves text out, and never removes a rule only to make room. The limit is raised only by a decision. This decision removes rules, but not to make room: each one is removed because a repository does not need it written here.

**Reporting a vulnerability.** [DEC-31](DEC-31.md) put the policy in the security standard, with [`SECURITY.md`](../SECURITY.md) repeating it. Two copies had to be changed together. The policy is for the person reporting, and is not a rule for a repository. So `SECURITY.md` is now the policy, and the standard links to it.

**How the standards are changed.** The standard keeps what a pull request to it must do, in a paragraph. The form of a decision file is in [`README.md`](../README.md), because only this repository needs it.

**Rule codes.** [DEC-30](DEC-30.md) stands. No kept rule is renumbered. The 23 retired codes are listed in the document's "Retired codes" table, with the rule that replaced each, if one did. Every kept rule was reworded more briefly. None asks more than it did. [`CHANGELOG.md`](../CHANGELOG.md) names the rules that now ask less.

**How this amends earlier decisions.**

- **[DEC-35](DEC-35.md) and [DEC-32](DEC-32.md):** the limit is 64 KiB, and no next limit is named in advance.
- **[DEC-31](DEC-31.md):** the reporting policy is `SECURITY.md` alone.
- **[DEC-25](DEC-25.md) and [DEC-39](DEC-39.md):** most development container rules, and the rule that names a container, are practice and no longer rules.
- **[DEC-36](DEC-36.md):** the recommended names are no longer in the standard, apart from `engineer-review` for the gate.
- **[DEC-22](DEC-22.md):** the rules for keeping a service running are replaced by what its decision must say.
- **[DEC-26](DEC-26.md):** the steps for making a change are one rule, and `CONTRIBUTING.md` no longer links to them.
- **[DEC-15](DEC-15.md):** `HST-WEB-10` is retired.

Two alternatives were considered:

- **Splitting the document into one file for each standard.** Each file would be short. But a repository would again have several documents to read and several versions to follow, which [DEC-4](DEC-4.md) decided against.
- **Keeping the detail in a second, optional file here.** Nothing would be lost from this repository. But the file would need the same upkeep as the rules, with nothing to check it, and it would go out of date.

This has three costs:

- **A repository that cites a retired code must read it again.** Its decision or comment now cites a practice, not a rule. An exception to a retired rule ends.
- **A practice that no document asks for may be forgotten.** A repository that wants one keeps it in its own documents.
- **A service is held to less.** Until a service exists, nothing is lost. When one is planned, its decision carries what the rules did, and the reviewer of that decision has to check that it does.

**What checks this.** The reviewer of a pull request to the standards checks the size, with `wc -c STANDARDS.md`, as before. A repository that measures the document with a check of its own may lower that check's limit when it moves to this version.

**Whether any repository already follows it.** A repository that follows version 2026-12-09.5 follows every rule in this version, because no rule asks more.

**Obligations.**

- **Keep `STANDARDS.md` within 65,536 bytes.**
- **Raise the limit only by a decision.**
- **Add a rule only when a repository needs it written here** in order to write good software, and say what will check it.
- **Change the reporting policy in `SECURITY.md`**, and nowhere else.
