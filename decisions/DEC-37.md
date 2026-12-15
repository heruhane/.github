---
id: DEC-37
title: "CI runs once for each push, and need not run again for the pull request"
date: 2026-12-09
topics: tooling
holding: "CI runs every part of make check on every push. One run for each push is enough: every commit of a pull request arrives by a push, so CI need not run again for the pull request. A repository that takes pull requests from forks runs CI on those too. A repository that runs CI once should have branch protection require a branch to be up to date before it merges. A repository may still run CI on both."
amended_by: DEC-44, DEC-45
superseded_by:
amends:
supersedes:
applies:
codified_in: STANDARDS.md, Rules
---

## 37. CI runs once for each push, and need not run again for the pull request

*Decided 9 December 2026, in standards version 2026-12-09.3.*

**Decided.** `HST-TLG-20` asked that CI run every part of `make check` "on every push and pull request". It now asks for a run on every push, and says that one run for each push is enough. No tool is added, and no other rule changes.

**Why.** On GitHub Actions, a workflow that runs on both `push` and `pull_request` runs twice for each push to a branch that has a pull request open. Both runs check out the same work and run the same checks. In one repository, in just over a week, those second runs used about four in every ten of the minutes that CI used.

GitHub includes a fixed amount of Actions usage each month for an organisation's private repositories, and they share it. When it runs out, CI stops for every private repository until the next month, unless more is paid for. `HST-TLG-20` is then met nowhere.

The rule's aim is in its name: CI makes the final call. That needs every commit that can reach `main` to be checked, and it needs `main` to be checked after each merge. One run for each push gives the first, and gives the second for every merge that a person or a coding agent makes:

- **Every commit of a pull request arrives by a push.** GitHub shows that run's result on the pull request, and branch protection can require it there.
- **A merge to `main` is a push to `main`,** so the merge commit has its own run. There is one exception. GitHub starts no workflow run for an event that a workflow's own token caused. So where a workflow turns on auto-merge with that token, as it may for a routine dependency update (`HST-TLG-42`), the merge commit gets no run. That was already so before this decision, with either trigger.

**What a run on `pull_request` adds, and why it is not needed.**

- **It checks the branch merged with `main`,** where a run on `push` checks the branch as it is. `HST-CTG-12` already asks that a branch be brought up to date with `main` before it merges. The push that does so is checked, and the merge commit is checked again on `main`, except where a workflow's own token made the merge.
- **It is the only run a fork's commits get,** because a fork's commits are not pushed to the repository. So a repository that takes pull requests from forks still runs CI on them. No private repository does. A public repository reads `HST-PUB-5` first.

**What changes for a repository.** Nothing has to. A repository whose CI runs on both events still meets the rule. One that wants to spend fewer minutes removes the `pull_request` trigger from its CI workflow, and keeps `push` for every branch. A workflow that needs the pull request itself, such as one that reads its title or turns on auto-merge (`HST-TLG-42`), keeps its own trigger: this rule is about the run of `make check`.

**How this fits earlier decisions.** No earlier decision gives a reason for the words "and pull request", so this amends none. The rule keeps its code, because an exception to the old wording would still make sense against the new one.

Three alternatives were considered:

- **Keeping both runs.** It needs no change, and a pull request is checked as merged. It uses about twice the minutes on every branch.
- **Running on `pull_request` and on pushes to `main` only.** It saves the same minutes. But a branch that has no pull request yet would get no run, and work is often pushed before its pull request is opened, for another person or agent to build on.
- **Skipping CI where only documents change.** Prose is checked too, by the formatter and the commit-stage hooks. A required check that never runs also blocks the merge.

This has two costs:

- **A pull request is no longer checked as merged with `main`** before it merges, where a repository drops the second run. A branch that is behind `main` can pass and then fail on `main`. `HST-CTG-12` is what prevents that. The reviewer checks it, and an update that merges automatically has no reviewer. So a dependency update on a branch that is behind `main` can merge with no run on the merged result, before or after. GitHub's branch protection setting "Require branches to be up to date before merging" closes that gap for every pull request, and a repository that drops the second run should turn it on for `main`. It costs a further run each time a branch has to be updated, and [DEC-33](DEC-33.md) says how it bears on updates that merge automatically. A repository that leaves it off accepts the gap, and relies on the next push to `main` to show a failure.
- **The rule now names a case,** pull requests from forks, that a repository has to notice for itself when it becomes public.

**What checks this.** The reviewer, who reads a change to a CI workflow's triggers. Branch protection checks that a branch is up to date, where that setting is on. Branch protection checks that a required result exists on a pull request's head commit, whichever event produced it.

**Whether any repository already follows it.** Every repository whose CI runs on `push` for all branches meets the new wording, as it met the old. One repository has removed its `pull_request` trigger in a pull request that was open when this was decided. That pull request's own check came from its push run alone, which shows that branch protection accepts it.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). This rule is in the same pull request as [DEC-38](DEC-38.md), which has each repository state what it has adopted. They are separate rules that came from one piece of work in one repository. The owner asked for them in one pull request and one version. The cost is that the two cannot be merged or reverted separately: taking one back means a new pull request that removes it by hand.

**Obligations.**

- **Run CI on every push,** to every branch.
- **Run CI on pull requests as well** in a repository that takes them from forks.
- **Keep a branch up to date with `main` before merging** (`HST-CTG-12`), because the push run does not check the merge. Where the repository runs CI once, it should have branch protection require this.
