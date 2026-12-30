# Changelog of the heruhane engineering standards

Each entry says what changed in one version of [`STANDARDS.md`](STANDARDS.md), with the newest version first. From version 2026-12-01.2, an entry also names the code of each rule that the version adds, changes or retires. Earlier entries are left as they were written. In the entries before 2026-12-01.2, "this document" means `STANDARDS.md`, which held this history until then. From then until version 2026-12-09.4, the history was a table in [`README.md`](README.md).

A repository that moves to a newer version reads every entry after its current version ([Adopting the standards](STANDARDS.md#adopting-the-standards)).

## 2026-12-30.2

A correction to how one rule describes a package. No rule was added or retired, and none asks for anything new.

Changed one rule of the tooling standard.

- `HST-TLG-24` says that actionlint is pinned through the `actionlint-py` package, where it said wheel. The newest release on PyPI, 1.7.12.25, has a source distribution and no wheel.

A repository that follows version 2026-12-30.1 already follows this one.

## 2026-12-30.1

An alert with no fixed version is not dismissed until someone has checked whether the dependency can be removed. No rule was added or retired.

Changed one rule of the security standard, which now asks more.

- `HST-SEC-5` adds a step before an alert is dismissed. Where an advisory names no fixed version, a newer release of the package that depends on the vulnerable one may have replaced or dropped it. Updating that package then removes the vulnerable one. Dependabot does not suggest this, because it looks for a fixed version of the vulnerable package itself.

As before, nothing checks how an alert is resolved. A repository that moves to this version has nothing to change in its files. It follows the new step from its next alert.

## 2026-12-29.1

A development container holds only the secrets that everyday work needs, and no production credential ([DEC-48](decisions/DEC-48.md)). No rule was added or retired.

Changed one rule of the tooling standard, which now asks more.

- `HST-TLG-38` says which secrets a container may be given, where it said only how they reach it. A production credential stays out: one that can itself change a hosting account, a package registry or a live service. A GitHub token for everyday work may stay. When a person needs a production credential, such as to roll a site back, their own command passes it to that one task, on their own machine and outside the container. It should write the value to no file. `.env.example` names each secret the container reads, and the reviewer checks those names.

The tooling standard's "Checked by" line now says that nothing checks that a container holds only the secrets `.env.example` names.

A repository that moves to this version checks which secrets its container reads. If one is a production credential, it first checks that a person can still roll back, and deploy while CI is down, from the provider's dashboard or their own machine. It then removes the name from `.env.example` and the container's configuration, and updates its documentation. DEC-48 says why a person runs such a task from a fresh clone, and not from their usual checkout. Each person takes the value out of the file that fills their container, and creates the container again. The credential is then renewed, because a copy may already have been taken. Removing the value from a container does not affect CI's own copy. Renewing it does, if CI holds the same one, so CI gets the new value before the old one is deleted.

## 2026-12-17.1

The hostname for private sites may have a homepage at its root, and a private site's deploy checks which Access application refuses a request ([DEC-47](decisions/DEC-47.md)). No rule was added or retired.

Changed two rules of the site standard.

- `HST-WEB-12` lets the hostname's root hold a homepage: one page on a route for the root alone, built by the private repository that records the hostname. The application that covers the whole hostname then admits the homepage's readers, where it admitted nobody. It still admits nobody where there is no homepage. The rule asks two new things of every private site. Its configuration records its application's audience tag. Its deploy checks that the refusal of each route names that application. On the hostname for private sites, the deploy also checks which application refuses a path that no site uses. For the homepage it is its own, and for a site at a path it is another.
- `HST-WEB-13` asks two new things. The homepage admits only people who may read every site on the hostname, and a decision of the repository that builds it names them. After a change to whom an application admits, its existing tokens are revoked.

The site standard's "Checked by" line now names the application that refuses a request, and says that nothing checks that tokens were revoked.

A repository that moves to this version and serves a private site checks itself against both rules. It records its application's audience tag, and adds the comparison to its deploy's check. It reads again any exception it has to `HST-WEB-12`: one that lets the hostname's application admit the readers of a homepage ends with the move, once the repository meets the rule as it now stands.

## 2026-12-15.2

A site that will never be public is served from one hostname kept for private sites, behind Cloudflare Access, and every private site admits only named people ([DEC-46](decisions/DEC-46.md)). No rule was changed or retired.

Added two rules to the site standard.

- `HST-WEB-12` (new): a site that its repository has decided will never be public is served from the organisation's hostname for private sites, at a path named for its repository. One Access application covers the whole hostname and admits nobody, and each site there has an application of its own. The standards do not name the hostname, and a private repository records it. A site that may become public later is served at the address it will then have, behind Access until it launches. A private site has no `workers.dev` or preview address. Before and after it deploys, its deploy checks that Access itself refuses a request without sign-in to each of its routes, and on the hostname for private sites to a path that no site uses. A missing page or an error is not a refusal. That check shows that Access is in front of the site, and the reviewer checks the rest.
- `HST-WEB-13` (new): a private site admits named people, each by their own account or exact email address. A decision names the identity provider they sign in with, and the application accepts no other. A service token may admit CI. Nothing checks whom an application admits.

The site standard's "Checked by" line now names the deploy's check, and says that nothing checks whom an application admits.

A repository that moves to this version and serves a private site checks itself against both rules. One heruhane repository already serves a site at its future public address behind Access, with the deploy check. No site is served from the hostname for private sites yet.

## 2026-12-15.1

An approval now covers one named commit, tests must be able to fail, and a branch may merge while it is behind `main` ([DEC-45](decisions/DEC-45.md)). No rule was added or retired.

Changed five rules, each of which now asks more.

- `HST-REV-1` says that the review is of the pull request's final commit. A push after the review needs a new one.
- `HST-TST-1` asks that each new or changed test fails when the behaviour it covers is broken. It asked this only of the test for a bug fix.
- `HST-REV-2` has the reviewer break what a new or changed test covers, in a copy of the work, and check that the test fails.
- `HST-REV-7` asks that either verdict comes with what the agent ran, and what it did not check. A limit never covers what `HST-REV-2` asks for.
- `HST-CTG-10` asks a pull request's description to say what was run to check the change, and what was not checked.

Changed two rules, each of which now asks less of a branch that is behind `main`. `HST-CTG-12` also asks for two new things.

- `HST-CTG-12` lets any pull request merge while its branch is behind `main`. The branch is updated first only where it conflicts with `main`, or where `main` has changed something the change relies on. It newly asks that whoever merges a branch that is behind should first run `make check` on it merged with `main`, in a local copy and not in CI. It also newly asks that a failure of CI on `main` is fixed before anything else merges. A dependency update that merges automatically may still merge, as before, and its merge may get no CI run of its own.
- `HST-TLG-20` no longer says that branch protection should require a branch to be up to date before it merges.

The contributing standard's "Checked by" line now names CI on `main`, for the merged result, and the two things that nothing checks. The review standard's names the reviewed commit. [`CONTRIBUTING.md`](CONTRIBUTING.md) follows the two contributing rules.

A repository that moves to this version checks itself against the five rules that ask more, and against the two new things that `HST-CTG-12` asks: the local check before merging a branch that is behind, and fixing `main` first when CI fails on it. It reads again any exception it has to `HST-CTG-12`: one that lets a branch merge while behind ends with the move.

## 2026-12-11.1

A standard now changes when two or more repositories need the same lasting exception, and this version makes the first changes by that test ([DEC-44](decisions/DEC-44.md)). No rule was added or retired. A repository that follows version 2026-12-09.8 already follows this one.

Changed six rules, each of which now asks less.

- `HST-JPL-2` asks for known answers from software that scores or marks Japanese, or generates explanations of it. Prose that a person writes, such as a book or an article, is checked under `HST-JPL-1`.
- `HST-TLG-17` still asks `make check` and CI to run the same checks on each push, and now names two exceptions. CI may also run a check that `HST-TST-3` keeps out of `make check`. `make check` may also run a check that needs data CI cannot have. A decision names each one, and each has a `make` target of its own.
- `HST-TLG-20` no longer asks CI to run a part of `make check` that needs data CI cannot have.
- `HST-TLG-42` asks that the checks `main` requires include every part of `make check` that CI runs.
- `HST-TLG-28` leaves a tool that a decision chose for a job to be judged by that decision.
- `HST-CTG-12` lets a dependency update that merges automatically merge while its branch is behind. Every other pull request is still brought up to date first.

These parts have no codes, and also changed.

- [Exceptions](STANDARDS.md#exceptions) counts the lasting exceptions that repositories need. It counted any exception that appeared in more than one repository.
- [Core tools](STANDARDS.md#core-tools): for a job with no tool named there, a repository chooses its own tool by a decision that weighs the six criteria. Where the tool misses a criterion, the decision names it and says why the tool is still the choice. It also gives a date to look again within a year. That is no longer an exception.

A repository reads again any exception it has to one of these six rules. It also reads again any exception it has to one of the criteria, `HST-TLG-1` to `HST-TLG-6`, for a tool of its own. Where the new wording allows what the exception allowed, the exception ends with the move to this version.

## 2026-12-09.8

The review standard again recommends four names for review agents, and versions are given in frontmatter ([DEC-43](decisions/DEC-43.md)). No rule was added, changed or retired.

- The review standard has the table of recommended agent names again: `engineer-review`, `architect-review`, `sre-review` and `cyber-assurance`, with the question each answers and what each reviews. The table now also names the profession each one stands for: software engineering, software architecture, site reliability and platform engineering, and cybersecurity. An agent should review as a member of its profession would, with a definition written for its own repository. `HST-REV-4` and `HST-REV-6` stay retired.
- `STANDARDS.md` gives its version as the `version` key in frontmatter, in place of the italic line under its title.
- A repository's `docs/STANDARDS.md` begins with frontmatter whose `target-version` key gives the version it follows. A repository adds the key when it moves to this version.

## 2026-12-09.7

A convenience tool now takes its latest version, with no pin ([DEC-42](decisions/DEC-42.md)). A convenience tool is one that no check, build, deployment or release runs, such as the GitHub CLI or an editor extension. Added one rule. `HST-TLG-44` (new): a convenience tool should have no pin, and is installed at its latest version. In a development container it should come from a feature. The feature itself is still locked, as `HST-TLG-31` asks. A tool that the checks use, or that runs with the secrets of a deployment or a release, is never a convenience tool. Changed one rule. `HST-TLG-7`: a convenience tool is the one exception to the rule of one pin for each tool. No rule was retired. A repository with an exception to `HST-TLG-7` or `HST-TLG-31` reads it again.

## 2026-12-09.6

The standards were cut to what a repository needs written down, from 70,540 bytes to 39,265, and the size limit returns from 128 KiB to 64 KiB ([DEC-41](decisions/DEC-41.md)). All fifteen standards stay, with 104 of the 127 coded rules. Every kept rule was reworded more briefly, and keeps its code. No rule was added, and no kept rule asks more than it did. A repository that follows version 2026-12-09.5 already follows this one. When it moves, it reads again each place where it cites a code named below.

Retired 23 rules.

- Joined into another rule: `HST-CTG-5`, `HST-CTG-6`, `HST-CTG-7` and `HST-CTG-8` into `HST-CTG-4`; `HST-TLG-15` into `HST-TLG-14`; `HST-TLG-30` and `HST-TLG-35` into `HST-TLG-31`; `HST-TLG-32` into `HST-TLG-8`.
- Now practice, and no longer rules: `HST-CTG-3`, `HST-TLG-33`, `HST-TLG-34`, `HST-TLG-36`, `HST-TLG-37`, `HST-TLG-39`, `HST-TLG-40`, `HST-TLG-41`, `HST-TLG-43`, `HST-REV-4`, `HST-REV-6`, `HST-WEB-10`, `HST-SVC-2`, `HST-SVC-3` and `HST-SVC-4`.

Changed 23 rules, each of which now asks less, or holds what a joined rule asked.

- `HST-CTG-4` holds the steps for making a change, without the Git commands for each.
- `HST-TLG-3` no longer says when a small tool may have one maintainer.
- `HST-TLG-7` holds the rule of one pin for each tool, which was a principle with no code.
- `HST-TLG-8` and `HST-TLG-14` hold the rules joined into them.
- `HST-TLG-18` no longer says how to configure pre-commit and Lefthook.
- `HST-TLG-27` no longer repeats that an update merges only once CI passes, which `HST-CTG-11` says.
- `HST-TLG-29` no longer mentions manual steps.
- `HST-TLG-31` no longer recommends a base image.
- `HST-TLG-38` no longer asks the repository to create the secrets file when it is missing.
- `HST-TLG-42` no longer says which other packages a repository may keep for a person.
- `HST-REV-5` lets a gate of any name check what `HST-REV-2` asks, or check that another agent did.
- `HST-REV-8` no longer covers an agent that fixes what it finds.
- `HST-AGT-6` no longer covers a password manager's prompt.
- `HST-JPL-5` no longer asks for a trial on a slow connection.
- `HST-WEB-1`, `HST-WEB-4` and `HST-WEB-9` no longer name the configuration file, the schema library or Astro's support for a Content Security Policy.
- `HST-WEB-2` no longer asks for a message where a feature needs JavaScript, or for a reason in the pull request.
- `HST-WEB-11` no longer gives the file's encoding.
- `HST-PRV-5` no longer covers what people put in bug reports.
- `HST-SEC-5` and `HST-SEC-6` no longer say what the organisation's owners set.

These parts had no codes, and also changed.

- The policy for reporting a vulnerability left the security standard. [`SECURITY.md`](SECURITY.md) is now the policy.
- The service standard asks the decision behind a service to say how it is backed up, restored, monitored and supported, and how an incident is handled.
- The review standard no longer has a table of recommended agent names.
- The tooling standard no longer has its principles for running tools, or the lists "Not yet covered" and "Tools to watch".
- Each "Checked by" line now names the tools that check a standard's rules, and the rules that nothing checks. The reviewer checks the rest.
- The form of a decision file moved to [`README.md`](README.md).

The text that left is still in [version 2026-12-09.5](https://github.com/heruhane/.github/blob/fb16a96d57d02de2e0678be777fdfeee8e9f7589/STANDARDS.md).

## 2026-12-09.5

The version history moved from `README.md` to this file, [`CHANGELOG.md`](CHANGELOG.md), with one heading for each version in place of a row of a table ([DEC-40](decisions/DEC-40.md)). The entries are as they were written. A pull request to the standards now adds its entry here, at the top. The standards are not published as GitHub releases, and their versions are not tagged, for the time being. No rule was added, changed or retired.

## 2026-12-09.4

A development container is now named after its repository ([DEC-39](decisions/DEC-39.md)). Added one rule. `HST-TLG-43` (new): `devcontainer.json` should pass Docker `--name` with the repository's own name, through `runArgs`, so that the container can be told from another project's. It is a default: a person who opens two checkouts of a repository at once changes the name in one of them. No rule was changed or retired.

## 2026-12-09.3

Each repository now states what it has adopted in a file of its own, and CI needs one run for each push ([DEC-38](decisions/DEC-38.md), [DEC-37](decisions/DEC-37.md)). [Adopting the standards](STANDARDS.md#adopting-the-standards) asks a repository that has adopted standards to keep `docs/STANDARDS.md`. The file gives the version it follows, the standards it has and has not adopted, and each exception still open, with a link to the decision behind each. Decisions stay the record of why. The file holds no rules of the repository's own. A repository writes the file when it moves to this version. This part has no rule code, because it is outside the fifteen standards. Changed one rule. `HST-TLG-20`: CI runs every part of `make check` on every push. Every commit of a pull request arrives by a push, so CI need not run again for the pull request. A repository that takes pull requests from forks runs CI on those too. A repository that runs CI once should have branch protection require a branch to be up to date before it merges. A repository whose CI runs on both may keep both. No rule was added or retired.

## 2026-12-09.2

Added [Review agents](STANDARDS.md#review-agents) to the review standard, for a repository that defines coding agents to review work ([DEC-36](decisions/DEC-36.md)). It recommends four names, each with the question it answers: `engineer-review`, `architect-review`, `sre-review` and `cyber-assurance`. Added five rules. `HST-REV-4`: an agent with one of those names answers that name's question in every repository. `HST-REV-5`: an agent's definition says what its verdict means, and the repository's instruction files name the gate, which should be `engineer-review`. `HST-REV-6`: an agent is taken from the repository being worked in, and a copied definition is rewritten and reviewed there. `HST-REV-7`: a review agent returns APPROVE or REQUEST CHANGES, with no conditional approval. `HST-REV-8`: a review agent starts with no memory of how the work was written, never commits or merges, and should change nothing but its own report. No rule was changed or retired.

## 2026-12-09.1

Raised the size limit of `STANDARDS.md` from 64 KiB to 128 KiB, which is 131,072 bytes ([DEC-35](decisions/DEC-35.md)). The document was 10 bytes under the old limit. The next limit, if a later decision raises it again, is 256 KiB. No rule was added, changed or retired.

## 2026-12-08.1

Developer secrets are now kept in a password manager, and stay out of the working tree ([DEC-34](decisions/DEC-34.md)). Added two rules. `HST-SEC-6`: each person keeps their own tokens in a password manager. No file that a person maintains by hand holds a token's value, and their own command reads it. Every token expires, within the organisation's maximum lifetime where one is set. It has the fewest permissions that work, and the organisation's owners decide which repositories it reaches. A value that an AI tool or a log has seen has leaked. `HST-AGT-6`: a coding agent never runs a command that reads a password manager, and never prints a secret. A person starts such a command, and approves a prompt only when they expect it. Changed one rule. `HST-TLG-38`: a container reads its secrets from a file that should be outside the working tree, and the person's own command fills it from their password manager. The repository names no password manager, and creates the file empty when it is missing, so the container opens without the secrets. `.env.example` still names each secret. The rule no longer asks for an ignored `.env`, and leaves the limits on a token to `HST-SEC-6`. No tool is added. A repository that has adopted the tooling, security or coding agent standard moves to this version in the usual way.

## 2026-12-05.1

Routine dependency updates now merge without waiting for a person, and dependency alerts are on in every repository ([DEC-33](decisions/DEC-33.md)). Added two rules. `HST-TLG-42`: a workflow turns on GitHub's auto-merge for a Dependabot pull request that is a security update, or a minor or patch update, to packages pinned in a lockfile, and that moves no package to a new major version. It merges once every required check passes. A person merges the other updates, and any update to a package the repository keeps for a person: one that its required checks never run, or a tool that runs with the secrets of a deployment or a release. `HST-SEC-5`: the dependency graph, Dependabot alerts, Dependabot security updates and malware alerts are on in every repository, private or public. An alert is resolved within a week, and a malware alert at once. Changed six rules. `HST-TLG-27`: Dependabot should check weekly, and groups minor and patch updates. It no longer asks for every update to be reviewed, because `HST-TLG-42` says which are. `HST-TLG-25`: Dependabot has a cooldown in every ecosystem, of at least three days, which should be seven. `HST-TLG-21`: a fix to something a site or service runs or serves is released within the audit's week. `HST-REV-1`: an update that merges automatically is the one exception to the review, and its required checks stand in for it. `HST-REV-3`: the security fixes a person should read no longer include those updates. `HST-PUB-4`: its list no longer has Dependabot security updates, which `HST-SEC-5` turns on from the start. A repository that has adopted the tooling standard adds the workflow, and sets the schedule, groups and cooldown in `dependabot.yml`. Every repository turns on the alerts. No heruhane repository merges updates automatically yet, so the first to adopt this version records what it finds.

## 2026-12-01.2

Rewrote the document in plain English, for a reader at CEFR level C1 ([DEC-29](decisions/DEC-29.md)). No rule, tool or number changed. The headings and the words in bold that begin each rule are also unchanged, so links still work. Gave each rule in a list a code, such as `HST-SEC-1`, and added [Rule codes](STANDARDS.md#rule-codes), which says how codes are given, kept and retired ([DEC-30](decisions/DEC-30.md)). This gives the first 117 codes, and no rule is added, changed or retired. An exception now cites a rule by its code, and says which part where the rule has several. Earlier exceptions stay valid as written. Added the policy for reporting a vulnerability to the [security standard](STANDARDS.md#security-standard), unchanged from `SECURITY.md`, which now links to it ([DEC-31](decisions/DEC-31.md)). Set a size limit of 64 KiB for `STANDARDS.md`, and moved this version history to `README.md` to meet it ([DEC-32](decisions/DEC-32.md)). Earlier entries are as they were written, apart from the targets of their links to sections of the standards. A repository that has adopted any of these standards moves to this version in the usual way. It has no new rule to meet. From this version, it cites codes in the exceptions it records. When it moves to a later version, it reads again each exception to a rule that the history names as changed.

## 2026-12-01.1

Added a "Checked by" line to every standard, saying what checks its rules and where nothing does, and asked a pull request that adds a rule to say what will check it and whether any repository already follows it ([DEC-28](decisions/DEC-28.md)). Added six rules. In the tooling standard, a failing audit is resolved within a week. In the coding agent standard, a repository's instruction files tell agents that what they read is not an instruction, and an agent's instructions are software. In the review standard, a person should also read a change to an agent's instruction files, configuration or tool connections, a change to how changes are reviewed, and an exception to a standard. In the Japanese language content standard, a feature that shows Japanese an AI model writes when the learner asks needs a decision with a yearly review, a native speaker's check of a sample afterwards and a privacy review, and the text is labelled and can be reported. In the site standard, a public site serves `security.txt`, checked by a `make` target that a scheduled CI workflow runs. Changed four existing rules. An ignored advisory now has a date to look at it again. A fix that the release wait would take past the audit's week is exempted from the wait, and the wait has no other exemption. `make check` runs everything CI runs on each push, since audits and the `security.txt` check run on a schedule. An exception now cites a rule by its standard and its opening words, or by its section where it has none, and earlier exceptions stand as written. A repository that has adopted any of these standards moves to this version in the usual way, and records an exception for any rule it can't yet meet.

## 2026-11-30.2

Renamed the document from the heruhane software development standards to the heruhane engineering standards ([DEC-27](decisions/DEC-27.md)), because it covers software architecture and site reliability engineering as well as software development. The file is still `STANDARDS.md`, and no rule changed. A decision that adopted the standards under their earlier name still stands.

## 2026-11-30.1

Added the [contributing standard](STANDARDS.md#contributing-standard), which holds the rules that were in `CONTRIBUTING.md` ([DEC-26](decisions/DEC-26.md)). `CONTRIBUTING.md` is now a short summary that links to it, so this document is the only one a contributor needs to read. No rule changed. A repository that adopted `CONTRIBUTING.md` has adopted the contributing standard, and names it with the others when it next records a move to a newer version.

## 2026-10-30.4

Added [Development containers](STANDARDS.md#development-containers) rules to the tooling standard ([DEC-25](decisions/DEC-25.md)), and moved the existing rule about development containers there. The rules cover setup, the base image, runtimes, what goes in the image, features, secrets, `PATH`, building the container in CI and comparing screenshots. A repository that has adopted the tooling standard moves to this version in the usual way, and records an exception for any rule it can't yet meet.

## 2026-10-30.3

Made the Git hook tool depend on the language, with Lefthook for TypeScript and pre-commit for Python ([DEC-24](decisions/DEC-24.md)). A repository with both languages uses the tool for the language of its main build, and one with neither uses pre-commit. The standard file checks are the same in both tools. A repository that has adopted the tooling standard moves to this version in the usual way, and one on pre-commit whose main build is TypeScript moves to Lefthook when it does.

## 2026-10-30.2

Recorded the decisions behind version 2026-10-30.1, [DEC-4](decisions/DEC-4.md) to [DEC-23](decisions/DEC-23.md), and linked them from the standards. Allowed a tool to join the tooling standard through a decision that records an exception to a criterion, as [DEC-8](decisions/DEC-8.md) does for Starlight, which has no stable release. No other rule changed.

## 2026-10-30.1

Moved the tooling standard into this document, `STANDARDS.md`, as the first of a set of separate standards with one version between them. It keeps the rules of version 2026-10-28.3, apart from moving the Node.js pin from `devEngines.runtime` to `.node-version`. A repository can adopt any of the standards, and one that adopted an earlier version has adopted the tooling standard, and moves to this version in the usual way. Added standards for testing, review, coding agents, Japanese language content, sites, accessibility, privacy, security, licensing, releases, documentation, services and public repositories, with principles behind them all. The whole document is now reviewed once a quarter, a change that sets a policy adds a decision, and every version ends in a count that starts from 1 each day. In the tooling standard, added Astro and Cloudflare hosting to the core tools, and Starlight and React to the conditional tools. Added a principle that rules are enforced wherever possible, private-key detection in the standard file checks, a minimum Ruff rule set, type-aware linting, one line width, Python tool settings in `pyproject.toml`, a six-month window for moving to new runtimes, ES modules for TypeScript, a development container by default, telemetry turned off, a ten-minute target for CI, and no dependency for what the platform or a few lines of code already does. Added six jobs to the list not yet covered.

## 2026-10-28.3

Split the principles into criteria for choosing a tool, each with a test, and principles for running tools, with the maintenance a tool needs scaled to the cost of replacing it; moved the Pyrefly rationale to [DEC-1](decisions/DEC-1.md), the first file in [`decisions/`](decisions/). Added a scope section covering repositories of every kind, rules for moving to a newer version, and what a decision record contains. Grouped the rules, and added [Supply chain](STANDARDS.md#supply-chain) rules: actions pinned to a commit SHA, least-privilege workflow permissions, a minimum release age for pnpm and a matching Dependabot cooldown. Required runtime versions to be kept in step, rule sets to be spelled out, file-fixing hooks to be kept off prose, and coverage floors only to rise. Changed updates from monthly to at least monthly. Added ShellCheck as a conditional tool ([DEC-2](decisions/DEC-2.md)), a list of jobs not yet covered, and a review process for the tools to watch. Allowed lasting exceptions with a yearly review.

## 2026-10-28.2

Made Pyrefly the standard Python type checker, in place of Pyright, and replaced version numbers with the merge date.

## Version 1

28 October 2026. First version.
