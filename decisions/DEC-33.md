---
id: DEC-33
title: "Routine dependency updates merge without waiting for a person, and dependency alerts are on in every repository"
date: 2026-12-05
topics: tooling, security, process
holding: "A workflow turns on GitHub's auto-merge for a Dependabot pull request that is a security update, or a minor or patch update, to packages pinned in a lockfile, and that moves no package to a new major version. It merges once every required check passes, and those checks stand in for the review. A person merges major updates, updates to GitHub Actions and container images, and updates to the packages a repository keeps for a person. Dependabot should check weekly, groups minor and patch updates, and has a cooldown of at least three days, which should be seven. The dependency graph, Dependabot alerts, Dependabot security updates and malware alerts are on in every repository, private or public. An alert is resolved within a week, and a malware alert at once. A fix to something a site or service runs or serves is released within the audit's week."
amended_by:
superseded_by:
amends: DEC-12, DEC-18, DEC-23, DEC-28
supersedes:
applies:
codified_in: STANDARDS.md, Supply chain; Review standard; Security standard; Public repository standard
---

## 33. Routine dependency updates merge without waiting for a person, and dependency alerts are on in every repository

*Decided 5 December 2026, in standards version 2026-12-05.1.*

**Decided.** A Dependabot pull request merges automatically when it is a security update, or a minor or patch update, to packages pinned in a lockfile, and moves no package to a new major version. A person merges the other updates, and any update to a package that the repository keeps for a person. GitHub's dependency alerts are turned on in every repository, and not only in public ones. Two rules are added and six are changed, in four of the standards in [`STANDARDS.md`](../STANDARDS.md). No tool changes.

**Why.** The standards asked for every update to be reviewed, and then merged by whoever did the review. In a small organisation, that means a fix waits until someone remembers it. Three things make that wait the larger risk:

- **Known vulnerabilities are used quickly.** Rapid7 [reports](https://www.rapid7.com/blog/post/tr-q3-2026-threat-update-attackers-exploiting-vulnerabilities-within-3-days/) that the high-severity vulnerabilities it tracked in the third quarter of 2026 were exploited three days after they became public, on average, and that 71% of that exploitation came within seven days. VulnCheck [found](https://www.vulncheck.com/blog/state-of-exploitation-2026) that about 29% of the exploited vulnerabilities it identified in 2025 were exploited on or before the day of publication.
- **There are more of them each year.** About 48,000 CVEs were published in 2025, a fifth more than in 2024 ([Jerry Gamblin's count](https://jerrygamblin.com/2026/01/01/2025-cve-data-review/)). Most are never exploited, but nobody can read them all, so a process that needs a person for each fix falls behind.
- **Dependabot already proposes the fix at once.** A security update opens when an advisory matches, whatever the schedule, and the cooldown does not delay it. The only delay left is the merge.

GOV.UK's developer documentation cites the advice of the UK's National Cyber Security Centre: apply updates as soon as possible, and ideally automatically. For that reason GOV.UK [merges some Dependabot pull requests automatically](https://docs.publishing.service.gov.uk/manual/manage-dependencies.html).

**What makes it safe to merge without a review.** A reviewer adds little to a lockfile update that passes its checks. CI has already run the new package by the time anyone reads the pull request, so reading it does not protect the build. Three things do, and none of them needs a person:

- **The required checks.** The update merges only once every check that `main` requires has passed, and those include everything `make check` runs. Automatic merging is only as good as these checks.
- **The waits.** Dependabot's cooldown keeps a routine update back for days after its release, and pnpm refuses a release less than a day old. Many hijacked releases are found and withdrawn in that time. William Woodruff [listed ten such attacks](https://blog.yossarian.net/2025/11/21/We-should-all-be-using-dependency-cooldowns), and in eight the bad release was withdrawn within a week of being published. So the cooldown should be seven days, and is at least three, which is GitHub's default. Setting it in every ecosystem means that a change to the default changes nothing here.
- **The install-time rules.** pnpm refuses a version with weaker provenance than an earlier one, and runs only the install scripts a repository has named.

These guard packages that a lockfile pins. Nothing like them guards a GitHub Action or a container image, whose pins the reviewer checks. So a person still merges updates to those, and they are few. A person also merges a major update, because it often needs changes to the code. That includes a security update whose fix is only in a new major version. A person merges any update that needs another change before its checks pass.

**Packages a repository keeps for a person.** The required checks protect only what they run. A lockfile can also pin packages that no required check runs, such as the dependencies of an occasional job. An update to one would merge untested, so a person merges it. A lockfile can also pin a tool that runs with the secrets of a deployment or a release. Such a tool is guarded like any other locked package, but it reaches secrets that the required checks never use, and `HST-REV-3` already asks a person to read changes to deployment. So a person merges it too. Some exposure is left and is accepted: an update to one of the tool's own dependencies still merges automatically, and so does an update to anything else that runs in the same job before the tool. A repository may keep other packages for a person without recording an exception. The usual case is a package below version 1.0, whose minor releases may break. The workflow recognises these packages by name, from one list. A group does not identify them, because a security update does not carry the name of a group made for routine updates. The repository's `dependabot.yml` may still give them a group of their own, only so that they do not hold up the rest.

**How this differs from what [DEC-12](DEC-12.md) rejected.** DEC-12 rejected letting an author merge their own work after a waiting period, because time passing is not a review. That still holds for work a person or agent writes. An update from Dependabot is a different kind of change. Nobody in the repository wrote it, it changes only versions, and its checks say whether it works. The wait is not counted as a review here. It gives others time to find a bad release.

**The rules, each with what checks it:**

- **`HST-TLG-42`, new: merge routine updates without waiting for a person.** A workflow turns on GitHub's auto-merge for a Dependabot pull request that meets the four conditions in the rule. It runs again on each push, and turns auto-merge off if someone other than Dependabot has pushed. GitHub does that itself only when the push comes from someone without write access. The job that turns auto-merge on or off is the only one with write permission, and it never checks out or runs the pull request's code. Branch protection checks that the update passed its required checks. The reviewer checks the workflow when it is added or changed.
- **`HST-TLG-27`, changed: update weekly, in groups.** Dependabot should check weekly, and still checks at least monthly. Weekly updates are smaller, and easier to trace when one breaks something. Minor and patch updates are grouped, one pull request for each ecosystem, so that weekly checks do not mean many pull requests. Each major update has its own, so that it does not hold up the others. The rule no longer asks for every update to be reviewed, because `HST-TLG-42` now says which are. The reviewer checks `dependabot.yml`.
- **`HST-TLG-25`, changed: a cooldown in every ecosystem.** It was asked for only where pnpm had a wait. The reviewer checks `dependabot.yml`.
- **`HST-TLG-21`, changed: the audit's week includes the release.** A fix on `main` protects nobody until it is deployed. Where a fix changes what a site or service runs or serves, it is released within the same week. Nothing checks this.
- **`HST-SEC-5`, new: turn on dependency alerts in every repository.** The public repository standard turned on Dependabot security updates only when a repository became public. GitHub offers them, and the alerts they depend on, for every repository. A private repository is built and deployed in the same way as a public one, so it needs them as much. Alerts arrive when an advisory is published, and not at the next weekly audit, and they are what opens the security updates that `HST-TLG-42` merges. Malware alerts say that a dependency is a known malicious package. Such a package has usually read the secrets it could reach by the time the alert arrives, so those are treated as leaked. Nothing checks that the alerts are on, or that an alert is resolved in time.
- **`HST-PUB-4`, changed.** Its list no longer has Dependabot security updates, which are now on from the start.
- **`HST-REV-1`, changed.** It gains its one exception: a dependency update that merges automatically, where the required checks stand in for the review.
- **`HST-REV-3`, changed.** A person should read security fixes. That no longer covers a dependency update that merges automatically, because waiting for a person is the delay this decision removes.

A repository may add an automated review to its required checks. A repository that records its reviewer's verdict as a required check then keeps a review of every update, and must arrange for that review to run without a person starting it.

**How this amends earlier decisions.** The rules for updates and the cooldown date from early versions of the tooling standard, which have no decision of their own.

- **[DEC-12](DEC-12.md), in two respects.** Every software change is still reviewed by someone other than its author, with the one exception above. A person should still read security fixes, other than the updates that merge automatically.
- **[DEC-18](DEC-18.md), in one respect.** The security standard gains `HST-SEC-5`. Its other rules are unchanged.
- **[DEC-23](DEC-23.md), in one respect.** Dependabot security updates leave the list of features turned on when a repository becomes public. The rest of the list is unchanged.
- **[DEC-28](DEC-28.md), in two respects.** The week it gave for a failing audit now includes releasing the fix. The list of changes a person should read, which it lengthened, has the one exception above.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). These edits are one change: they move dependency fixes from waiting for a person to arriving automatically. The alerts open the pull requests, the workflow merges them, and the cooldown and groups make that safe and manageable. None of the parts does its job without the others.

**Which of these have been tried.** One heruhane repository already has Dependabot security updates on while it is private, and sets the cooldown in every ecosystem, at three days. Nothing else here has been tried in a heruhane repository. The first repository to adopt this version checks four things in particular:

- **A security update that arrives less than a day after its release.** pnpm's wait fails its checks, and they must run again the next day before it can merge.
- **Workflows that run on each merge to `main`.** GitHub does not start a workflow for an event made with a workflow's own token. A repository that deploys or runs checks on each merge confirms that they still run after an automatic merge.
- **Groups and the cooldown together.** A grouped pull request should hold no release newer than the cooldown allows.
- **A required check that needs an up-to-date branch.** Where `main` requires that, a pull request cannot merge while it is behind `main`. The repository confirms how soon Dependabot brings its branch up to date, so that a fix does not wait with nobody looking at it.

Four alternatives were considered:

- **Keeping a review of every update, and starting it automatically.** It keeps the review standard whole, and a repository may still do it. As a rule for every repository, it would make each one run a reviewing agent on a schedule. That costs more than the checks it would add to.
- **Merging every update automatically, including GitHub Actions and container images.** It is simpler. But an action runs with the workflow's token, and nothing checks its pin at install time as a lockfile is checked.
- **Renovate, which merges updates itself.** GitHub's own auto-merge does the same job with Dependabot. Renovate would be a second tool with write access to every repository, and it stays in the [Tools to watch](../STANDARDS.md#tools-to-watch).
- **A shorter time limit for vulnerabilities that are known to be exploited.** It would match how quickly they are used. But nothing would check it, and automatic merging already brings most fixes in within a day. It can be added once this has been tried.

**Held back.** [DEC-28](DEC-28.md) held back a wait before installing new Python releases, using uv's `exclude-newer`, until a repository has tried it. It is still held back. Until it is added, no install-time wait holds a security update to a Python package, and its required checks are its only guard.

**Obligations.**

- **Add the workflow that turns on auto-merge**, with write permission in that one job, and require the checks of `make check` on `main`.
- **Set a weekly schedule, groups and a cooldown** for each ecosystem in `dependabot.yml`, or say in the pull request why the schedule is monthly.
- **Turn on the dependency alerts** in every repository, and as the organisation's default for new ones.
- **Keep merging by hand** major updates, updates to GitHub Actions and container images, and updates to the packages the repository keeps for a person, each reviewed like any other change.
- **Name the packages kept for a person**: those the required checks never run, and tools that run with the secrets of a deployment or a release.
- **Record what the first trial finds**, in the decision that adopts this version.
