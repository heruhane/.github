---
id: DEC-45
title: "An approval covers one commit, tests must be able to fail, and a branch may merge while behind"
date: 2026-12-15
topics: process, testing, tooling
holding: "A review is of the pull request's final commit, and a push after the review needs a new one. Each new or changed test fails when the behaviour it covers is broken, and the reviewer breaks what the test covers, in a copy of the work, to check. A review agent's verdict comes with what it ran and what it did not check, and a pull request's description says how the change was checked. A pull request may merge while its branch is behind main. Whoever merges it should first run make check on the merged result in a local copy, and CI on main checks it after the merge. When CI fails on main, main is fixed before anything else merges, apart from a dependency update that merges automatically."
amended_by:
superseded_by:
amends: DEC-11, DEC-12, DEC-36, DEC-37, DEC-44
supersedes:
applies:
codified_in: STANDARDS.md, Contributing standard; Rules; Testing standard; Review standard
---

## 45. An approval covers one commit, tests must be able to fail, and a branch may merge while behind

*Decided 15 December 2026, in standards version 2026-12-15.1.*

**Decided.** Seven rules change, so that an approval means what it says, at a cost the organisation can pay. No rule is added or retired, and no tool changes.

- **`HST-REV-1`** says which commit a review covers: the pull request's final commit. A push after the review needs a new one.
- **`HST-TST-1`** asks that each new or changed test fails when the behaviour it covers is broken. **`HST-REV-2`** has the reviewer break what the test covers, in a copy of the work, and check that the test fails.
- **`HST-REV-7`** asks that either verdict comes with what the agent ran, and what it did not check. **`HST-CTG-10`** asks the same of a pull request's description.
- **`HST-CTG-12`** lets any pull request merge while its branch is behind `main`. Whoever merges it should first run `make check` on the merged result, in a local copy and not in CI. When CI fails on `main`, `main` is fixed before anything else merges, apart from a dependency update that merges automatically. **`HST-TLG-20`** no longer says that branch protection should require an up-to-date branch.

Five of the rules ask more than they did. `HST-CTG-12` and `HST-TLG-20` ask less of a branch that is behind `main`. `HST-CTG-12` also asks for two new things: the local check before the merge, and fixing `main` first when CI fails on it.

**Why.** The standards let a coding agent be the only reviewer of a change (`HST-REV-1`). So an APPROVE has to be worth trusting. Three gaps let an approval say more than it knew:

- **Nothing said which commit was approved.** A change could be approved, gain more commits, and merge, and still follow the rule as written.
- **A test could check nothing.** `HST-TST-1` asked a bug fix for a test that fails without the fix. It asked new behaviour only for "tests". `HST-TLG-16` sets a coverage floor. A test that runs the code and asserts nothing meets both. An author who is held to a floor, and above all an agent, is the likeliest to write one.
- **Every APPROVE read the same,** whether the reviewer had run everything or very little.

**`HST-REV-1`: the review is of the final commit.** The reviewed commit is the head of the branch that merges. The review covers the branch, and not its combination with a newer `main`. CI checks that combination after the merge, and only CI does. Where a repository records the verdict as a required check on that commit, GitHub checks this: a new commit has no verdict, and cannot merge until it has one. The rule has no exception for a small push. Who would decide that a push was small enough is the author, and the rule exists because the author is not the reviewer.

**`HST-TST-1` and `HST-REV-2`: a test must be able to fail.** A test is evidence only if it fails when the code is wrong. The surest way to learn that is to make the code wrong and run the test. So the reviewer does that for whatever each new or changed test covers: code, data or configuration. The break is made in a copy of the work, so that it can never be committed (`HST-REV-8`).

The check is the reviewer's and not the author's. The usual advice is that an author watches each test fail before writing the code. That is a good habit, but nobody can check afterwards that an author kept it. A reviewer can break the code of any change, however it was written. One repository's review agent already does this.

No tool is added. A mutation testing tool would break the code automatically, and would need a long run in CI for each push.

**`HST-REV-7` and `HST-CTG-10`: say what was checked, and what was not.** A reader of a review should know what stands behind the verdict. So the agent says what it ran, and what it did not check. The author does the same in the description. `HST-REV-2` already has the reviewer check what a change claims, and now the description says what to check.

A stated limit is not a conditional approval, and `HST-REV-7` says so. Where the reviewer could not check something that `HST-REV-2` asks for, the verdict is still REQUEST CHANGES, for missing evidence. The limits are for what lies beyond that, such as a check that needs a deployed site.

A review's findings are not sorted into kinds, such as defect, risk and improvement. The two verdicts, and "a finding that blocks", already say what a reader needs to know.

**`HST-CTG-12`: a branch may merge while it is behind.** The rule asked that every branch be brought up to date with `main` before it merged. The one exception was a dependency update that merges automatically ([DEC-44](DEC-44.md)). With `HST-REV-1` as it now reads, bringing a branch up to date has a price. The push that does it makes a new final commit. That commit needs a CI run, and it needs a new review, for a commit that holds nothing new from the author.

GitHub includes a fixed amount of Actions usage each month for an organisation's private repositories ([DEC-37](DEC-37.md)). A review by an agent has a cost too. The owner weighed these against what the rule bought, and decided that a branch may merge while it is behind. The standards aim for good software at a cost the organisation can pay, and not for the most checking that is possible.

What the rule bought was a check of the merged result before it reached `main`. Two things now stand in for it.

**A local check before the merge.** Whoever merges a branch that is behind should first merge it with `main` in a local copy, and run `make check` there, not in CI. That uses no Actions minutes. It pushes no commit, so `HST-REV-1` asks for no new review. It is a default, and nothing checks that it was done. It does not run a check that only CI runs (`HST-TLG-17`).

**CI after the merge:**

- **A merge to `main` is a push to `main`,** so CI runs on the merged result ([DEC-37](DEC-37.md)). The one exception is a merge made with a workflow's own token, which [DEC-44](DEC-44.md) describes.
- **A site deploys only from a commit whose CI passed** (`HST-TLG-20`), so a break is found before it is served.
- **Git catches overlap in the text.** A branch that conflicts with `main` cannot merge until it is updated.

What is left is two changes that each pass alone and fail together. How often that happens is not known. It is likelier for changes to code than for dependency updates, and likelier when several pull requests are open at once. The owner accepted it, to save the runs and the reviews. The run on `main` finds a break that the checks can see, and the rule then says what to do: fix `main` before merging anything else.

That duty does not bind a dependency update that merges automatically (`HST-TLG-42`). GitHub merges such an update when its own checks pass, whatever the state of `main`. Where a workflow's own token turned on auto-merge, the merge gets no run of its own. Stopping it would take a person or a workflow to turn auto-merge off each time `main` failed. So the update may still merge, as [DEC-44](DEC-44.md) already allowed, and the rule names it as the one exception. Every other merge waits, whether a person makes it, a coding agent makes it, or the author's own auto-merge does. A wrong result that passes every check is found by nobody.

A branch is still updated in two cases. The first is a conflict. The second is where `main` has changed something the change relies on, such as a function it calls or a check it must pass. The author judges the second. Either update is a push, so the review is done again, on a commit that does hold something new.

**`HST-TLG-20`.** The rule said that branch protection should require a branch to be up to date before it merges. That default is removed. A repository may still turn the setting on, where it judges that a broken `main` would cost more than the extra runs.

**An alternative for the update, which was not taken.** The gate could confirm that a push brought in nothing but `main`, and record its verdict again without a full review. That saves the review. It still costs the CI run, and it adds a second, lighter kind of review that each repository would have to define.

**How this amends earlier decisions.**

- **[DEC-11](DEC-11.md), in one respect.** Every new or changed test must be able to fail, and not only the test for a bug fix.
- **[DEC-12](DEC-12.md), in two respects.** The review is of the final commit. The reviewer breaks what a new or changed test covers, in a copy of the work.
- **[DEC-36](DEC-36.md), in one respect.** A review agent's verdict comes with what it ran and what it did not check.
- **[DEC-37](DEC-37.md), in one respect.** A repository that runs CI once for each push no longer needs an up-to-date branch. It accepts the gap that DEC-37 named, and relies on the run on `main`.
- **[DEC-44](DEC-44.md), in one respect.** What it allowed for a dependency update that merges automatically, `HST-CTG-12` now allows for every pull request.

`HST-CTG-10` has no decision of its own.

**The codes.** Each rule keeps its code. An exception to the old `HST-CTG-12` allowed a branch to merge while behind, which the rule now allows, so such an exception ends. No exception to the other six would stop making sense.

Four alternatives were considered:

- **Keeping an up-to-date branch, with a full review of each update.** It checks the merged result before it lands. It costs a CI run and a review each time `main` moves under an open pull request.
- **Asking the author to watch each test fail first.** Nothing can check it, as described above.
- **A mutation testing tool in CI.** It would check every test on every push, and would use the minutes this decision saves many times over.
- **Leaving the review rules as they were,** and trusting each repository's gate. One repository's gate already works this way. Another repository could follow every rule and still merge a commit that nobody reviewed.

This has five costs:

- **The merged result is checked after it lands,** and not before. `main` can be broken for the length of one CI run, and someone has to fix it.
- **A review takes longer,** because the reviewer breaks code and runs tests. That is the reviewer's time, and not CI's.
- **A push after an approval costs a whole review,** however small the push. So an author answers all of a review's findings in one push.
- **The author judges whether `main` has changed something the change relies on.** Nothing checks that judgement but the local run, where it is done, and the run on `main`.
- **An automatic update can merge onto a failing `main`.** Where a workflow's own token merged it, no run checks the result, and the next push to `main` is the first check of it.

**What checks this.** A required check on `main` checks that the final commit was reviewed, where the repository records the verdict on that commit. The reviewer checks that tests can fail, and that the description says how the change was checked. A person who reads a report can see whether it states its limits. CI on `main` checks the merged result, apart from a merge that a workflow's own token made. Nothing checks that `make check` was run on the merged result before the merge, or that `main` is fixed before the next merge. Nothing checks that a branch was updated where the change relied on something that `main` changed.

**Whether any repository already follows it.** One repository records its gate's verdict on the reviewed commit. Its gate breaks the code under each new test, and its reports state their limits. Each repository checks its own gate, and what it asks of a description, when it moves to this version. A repository that requires an up-to-date branch still follows `HST-CTG-12`, and may stop.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). These edits serve one purpose, and they depend on one another: the cost of `HST-REV-1` is what `HST-CTG-12` answers. The cost of one pull request is that the parts cannot be merged or reverted separately.

**Obligations.**

- **Review the final commit of each pull request,** and review again after any push.
- **Break what each new or changed test covers,** as the reviewer and in a copy of the work, and check that the test fails.
- **Say in each review report what was run, and what was not checked.**
- **Say in each pull request's description what was run to check the change, and what was not checked.**
- **Run `make check` on the merged result, in a local copy and not in CI,** before merging a branch that is behind `main`. This is a default.
- **Fix `main` before merging anything else** when CI fails on it, apart from a dependency update that merges automatically.
- **Keep `STANDARDS.md` within 65,536 bytes.** It is 43,665 bytes at this version.
