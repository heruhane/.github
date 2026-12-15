---
id: DEC-44
title: "A standard changes when two or more repositories need the same lasting exception"
date: 2026-12-11
topics: process, tooling, content
holding: "When two or more repositories need the same lasting exception, the standard is probably wrong, and the change belongs in a pull request to STANDARDS.md. By that test, HST-JPL-2 asks for known answers from software and not from prose, HST-TLG-17 lets a check run in only one of make check and CI where it can run in only one, and a repository's own tool for a job the tooling standard names no tool for is chosen by a decision that weighs the six criteria. HST-CTG-12 also lets a dependency update that merges automatically merge while its branch is behind."
amended_by: DEC-45
superseded_by:
amends: DEC-14, DEC-33, DEC-37
supersedes:
applies:
codified_in: STANDARDS.md, Exceptions; Contributing standard; Core tools; Rules; Japanese language content standard
---

## 44. A standard changes when two or more repositories need the same lasting exception

*Decided 11 December 2026, in standards version 2026-12-11.1.*

**Decided.** The test in [Exceptions](../STANDARDS.md#exceptions) for when a standard is probably wrong now counts the lasting exceptions that repositories need. Four changes are made in the same version. The first three apply the test, and the fourth has a reason of its own:

- **`HST-JPL-2`** asks for known answers from software, and not from prose.
- **`HST-TLG-17`** lets a check run in only one of `make check` and CI, where it can run in only one. `HST-TLG-20` and `HST-TLG-42` follow it.
- **A repository's own tool**, for a job the tooling standard names no tool for, is chosen by a decision that weighs the six criteria. `HST-TLG-28` follows it.
- **`HST-CTG-12`** lets a dependency update that merges automatically merge while its branch is behind.

No rule is added or retired, and no tool changes. Six rules change, and each asks less than it did.

**The test.** The Exceptions section said: "When the same exception appears in more than one repository, the standard is probably wrong." It now says: "When two or more repositories need the same lasting exception, the standard is probably wrong." Two words carry the change:

- **"Lasting."** A temporary exception is unfinished work, and several repositories can have the same work unfinished. That says nothing against the rule. A lasting exception says that the rule does not fit the repository, and never will. When it does not fit two, the rule was written too widely.
- **"Need."** The old test waited for the exception to appear twice. The second repository then recorded a lasting exception, with a review a year away, before anyone looked at the rule. Now the rule is looked at when the second repository finds the need.

The test does not change how an exception is recorded. A repository still differs from a standard only through a decision of its own. So a second repository that adopts before the change is merged records a temporary exception, which ends when it moves to a version that has the change.

The test is a sign, and the word "probably" stays. Each change below was also read against what its rule is for.

**`HST-JPL-2`: known answers are for software.** The rule asked for known answers "for anything that scores, marks or explains Japanese". It asks for a fixture set that runs in the tests, and only software can have one. A quiz that marks an answer can, and so can a tool that generates an explanation. A fixture set tests such software, because the same question must always get the checked answer.

Read word for word, the rule also covered prose that explains Japanese. A book or an article has no questions and answers to fix, and nothing for a test to run. What stands behind prose is the native speaker's check that `HST-JPL-1` asks for.

Two repositories met this. One holds a book that explains Japanese in prose, and has a lasting exception to the rule for it. Another publishes articles that explain Japanese, and found the same need when it adopted the standards.

The rule now names software. "Explains" became "generates explanations", because software that only shows an explanation a person wrote is showing prose. The rule's last sentence says where prose is checked.

**`HST-TLG-17`: a check that can run in only one place.** `HST-TLG-17` said that `make check` runs everything CI runs on each push. `HST-TLG-20` said the reverse, that CI runs every part of `make check`. `HST-TLG-42` said that the checks `main` requires include everything `make check` runs. Together they asked for one set of checks in both places. The aim is sound. A person who runs `make check` learns what CI will say, and CI makes the final call on everything.

Two kinds of check cannot be in both:

- **A check that reaches outside.** `HST-TST-3` keeps `make check` independent of the outside world, so a check that reads a deployed site or a hosted service has a target of its own. One repository runs two such checks in CI. The first compares each new build with the deployed site, so that a published address cannot disappear. The second reads the pull request through GitHub's API. `HST-TST-3` sent both out of `make check`, and `HST-TLG-17` then kept them out of CI's run for a push.
- **A check that needs data CI cannot have.** In another repository, `make check` compares data files with their pin. The data is kept only on a developer's machine, and CI will never hold it. That repository has a lasting exception to `HST-TLG-17` and `HST-TLG-20`.

These are one exception seen from two sides: the two sets cannot always be the same.

The rules still ask for the same set, and now name the two exceptions. A fact limits each one, and convenience does not. `HST-TST-3` already decides the first. The second is a check that CI cannot run at all. A check that is slow, or awkward to run in CI, is neither. A decision names each check, so that the list stays short and can be read in one place. Each has a `make` target of its own, so the first sentence of `HST-TLG-17` still holds.

An update that merges automatically is never checked by a check that only a developer's machine runs. `HST-TLG-42` already keeps for a person each package that the required checks never run, and that covers a package which only such a check uses.

**A repository's own tool is chosen by a decision that weighs the criteria.** The tooling standard said that, for a job with no tool named in it, a repository "chooses one by the criteria and records a decision". The six criteria are written as a gate. A tool that joins the standard must pass all of them, because every repository then has to use it. Read the same way for a repository's own tool, a tool that missed one criterion needed an exception.

Two repositories hold a lasting exception of this kind. One versions its data files with a tool that has one main maintainer, against `HST-TLG-3`. The other edits its site's content with a tool that is below the download figure in `HST-TLG-4`. The tools and the criteria differ, and the cause is the same. For each job, no tool passes all six, and the job still has to be done.

An exception describes that badly. A lasting exception is for a repository of a different kind, and neither repository is of a different kind in this respect. Each needs a tool for a job that the standard has not reached.

So the criteria stay a gate for a tool that joins the standard, and become what a repository weighs for a tool of its own. Where the tool misses a criterion, the decision names it and says why the tool is still the choice. It also gives a date to look again, no more than a year away. The yearly review of an exception asked a useful question, which is whether a better tool now exists. The date keeps that question.

`HST-TLG-28` asks that a dependency be maintained, widely used and openly licensed. A tool chosen this way is judged by its decision instead. Otherwise the same tool would pass under one sentence and fail under another.

This covers only a job with no tool named in the standard. A repository that uses a different tool for a job the standard does name, such as another package manager, still needs an exception.

**`HST-CTG-12`: an update that merges automatically may merge while behind.** This change does not come from the test. One repository holds the exception, and holds it as temporary. The change is made because two rules could not both be followed.

`HST-TLG-42` asks that a routine dependency update merge without waiting for a person. `HST-CTG-12` asked that every branch be brought up to date before it merges, and `HST-TLG-20` says that branch protection should require that. [DEC-33](DEC-33.md) saw that these might not work together, and asked the first repository that tried them to record what it found. It found three things:

- **Each merge leaves the other updates behind.** Updates arrive together, so the first to merge puts the rest behind `main`.
- **Dependabot did not bring them up to date.** GitHub's [documentation](https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference) lists when Dependabot checks whether to rebase a pull request. It checks when its schedule runs, when a closed pull request is reopened, and when its target branch is changed in the configuration. It also checks when a push to the target branch leaves the pull request in conflict. A push that only leaves it behind is not in that list. In that repository, one update was still behind after three requests to rebase it.
- **So an update with auto-merge on waited with nobody looking at it.** That is the delay `HST-TLG-42` exists to remove.

The repository turned the branch protection setting off, and recorded a temporary exception to `HST-CTG-12`. Nothing in sight ends it. A second repository requires an up-to-date branch, and has automatic merging still to turn on. A third will meet the same problem when its updates merge automatically.

The new sentence covers only an update that merges automatically. A Dependabot update that a person merges is still brought up to date first, like any other pull request.

`HST-TLG-20` is unchanged here. Requiring an up-to-date branch is a default, and GitHub's setting covers every pull request or none. A repository that turns it off for its automatic updates says why, as any default asks. It then keeps its other pull requests current by practice.

**What the change to `HST-CTG-12` gives up.** The tree that an automatic merge leaves on `main` is not checked before it lands. [DEC-37](DEC-37.md) named this gap: GitHub starts no CI run for a merge made with a workflow's own token. So the next run on `main` is the first check of that tree. Three things limit the risk:

- **Git catches overlap in the text.** Two updates that change the same lines conflict, and Dependabot then rebases.
- **A lockfile that disagrees with its manifest fails safe.** The next frozen install refuses it.
- **A site deploys only from a commit whose CI passed** (`HST-TLG-20`), so a break is found before it is served.

What is left is two changes that each pass alone and fail together. An update changes versions and not code, which is where that is least likely.

**How this amends earlier decisions.** The test in Exceptions and the sentence about a job with no tool named date from early versions of the standards. So do `HST-TLG-17` and `HST-TLG-28`. None has a decision of its own. `HST-CTG-12` came from the contributing guide, and no decision gives its reason.

- **[DEC-14](DEC-14.md), in one respect.** Known answers are kept for software that scores or marks Japanese, or generates explanations of it. Its other rules are unchanged.
- **[DEC-33](DEC-33.md), in two respects.** The checks that `main` requires include every part of `make check` that CI runs, and no longer everything `make check` runs. Its question about a required up-to-date branch is answered above.
- **[DEC-37](DEC-37.md), in two respects.** CI runs every part of `make check` apart from a check that needs data CI cannot have. And `HST-CTG-12`, which DEC-37 relied on to keep a branch current, now leaves out an update that merges automatically. DEC-37 said that a repository which leaves the setting off accepts the gap. The rule now allows that gap for these updates.

Six alternatives were considered:

- **Leaving each as an exception in two repositories.** Each repository would review the same exception every year, and a third would record it again. The standard would go on asking for what no repository of that kind can do.
- **Counting any exception, as before.** Two repositories with the same temporary exception would then call a rule into question. They only show that the same work is unfinished in both.
- **Putting no limit on why a check runs in one place**, and leaving each reason to its decision. It is simpler. But "awkward in CI" would then pass, and the rule's aim would be lost one check at a time.
- **Keeping the tool exceptions, for their yearly review.** The review is worth having, and the date to look again keeps it. The exception itself said that the repository was of a different kind, which was not true.
- **Letting every Dependabot update merge while behind**, including one a person merges. It would match the exception the first repository recorded. But a person already reads those updates, and they include major updates, where a break is likeliest.
- **A merge queue.** GitHub would test each update merged with `main` before merging it, which keeps `HST-CTG-12` with no wait. It adds a CI run for each merge, on top of the run for each push, and [DEC-37](DEC-37.md) removed that kind of cost. A repository that uses one does not need the new sentence.

This has four costs:

- **An automatic update's merged tree is checked after it lands**, and not before, as described above.
- **`make check` and CI are no longer one list.** A person has to read a decision to learn which checks run in only one place.
- **A tool that misses a criterion is no longer listed as an open exception** in a repository's `docs/STANDARDS.md`. Its decision is the only record of it.
- **A repository whose exception covers every Dependabot update keeps part of it**, for the updates that a person merges, or changes its practice.

**What checks this.** The reviewer checks that a check left out of `make check` or of CI is named in a decision, with one of the two reasons the rule gives. The reviewer checks that a tool decision names each criterion the tool misses and gives a date. Nothing checks that anyone looks again on that date. Branch protection still checks the required checks of an update that merges automatically, and nothing checks its merged tree before it lands. The tests still check the known answers, wherever software has them.

**Whether any repository already follows it.** A repository that follows version 2026-12-09.8 already follows this one, because each rule asks less. The repositories that hold the exceptions described above end them when they move to this version.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). These edits came from one piece of work: the test, applied for the first time to the exceptions that the repositories hold. The owner asked for them in one pull request and one version. The change to `HST-CTG-12` is the least like the others, and is here because the same reading found it. The cost is that the parts cannot be merged or reverted separately: taking one back means a new pull request that removes it by hand.

**Obligations.**

- **Propose a change to this document** when a second repository needs a lasting exception that another already holds.
- **Name in a decision each check that runs in only one of `make check` and CI**, with its reason, and give each a `make` target of its own.
- **Choose a tool for a job the standard names no tool for by a decision.** Where it misses a criterion, name the criterion, say why the tool is still the choice, and give a date to look again within a year.
- **Bring every pull request up to date before merging it**, apart from a dependency update that merges automatically.
- **Keep known answers for software** that scores or marks Japanese, or generates explanations of it.
- **Keep `STANDARDS.md` within 65,536 bytes.** It is 42,582 bytes at this version.
