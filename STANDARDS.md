# heruhane engineering standards

*Version 2026-12-01.2.*

The heruhane engineering standards are a set of separate standards, kept in one document with one version. They are called engineering standards because they cover more than writing software. Here, engineering includes software development, software architecture and site reliability engineering.

The [contributing standard](#contributing-standard) says how a change reaches `main`. The [tooling standard](#tooling-standard) names one tool for each job in each language, and one way of running it. The others cover [testing](#testing-standard), [review](#review-standard), [coding agents](#coding-agent-standard), [Japanese language content](#japanese-language-content-standard), [sites](#site-standard), [accessibility](#accessibility-standard), [privacy](#privacy-standard), [security](#security-standard), [licensing](#licensing-standard), [releases](#release-standard), [documentation](#documentation-standard), [services](#service-standard) and [public repositories](#public-repository-standard). A repository adopts the ones it chooses (see [Adopting the standards](#adopting-the-standards)).

heruhane is a small Japanese language education organisation, and coding agents do much of its programming. So the rules are written to be followed by both people and agents.

This document is the full text of every standard, so it is the only one a contributor needs to read. [`CONTRIBUTING.md`](CONTRIBUTING.md) is a short summary of the contributing standard, and [`SECURITY.md`](SECURITY.md) is a short summary of the security standard. Neither adds a rule of its own. The reasons for the tool choices and policies are in [`decisions/`](decisions/), one file per decision. This lets the document say only what a repository must do.

Rules are written as plain instructions and are required wherever they apply. "Should" marks a default. When you have a good reason not to follow a default, say why in the pull request or commit message. Not following any other rule takes an [exception](#exceptions).

Each rule in a standard has a code, such as `HST-SEC-1`. [Rule codes](#rule-codes) says how the codes work.

Each standard ends with a "Checked by" line. It says what checks the standard's rules: a tool, a reviewer or another person it names. The line covers the whole standard, including its subsections, and adds no rule of its own. Where it says that nothing checks a rule, the rule depends on whoever is doing the work.

## Scope

There are a few kinds of heruhane repository:

- TypeScript or Astro sites and apps;
- Python tools and data projects;
- projects that combine the two;
- repositories that are mostly writing, such as books and course material, with a build system around them.

A repository follows the standards it has adopted. Each of those applies as follows:

- **The language rows** of the tooling standard's [Core tools](#core-tools) apply to each language a repository contains. The Git hooks row is different: a repository has one Git hook tool. A Python-only repository has no Node.js toolchain. A site with no Python needs uv only to run the standard file checks.
- **The tooling rules that do not depend on a language** apply to every repository that has the files they cover. These rules are: Make, a Git hook tool with the standard file checks, Dependabot for GitHub Actions, actionlint for workflows, and the [Supply chain](#supply-chain) and [Development containers](#development-containers) rules. A repository with no code yet adopts them when it gets its first workflow or script.
- **Writing is never formatted by a tool.** Where a repository's main content is prose (ordinary written text), the formatters and the file-fixing hooks are kept off it (see [Rules](#rules)).
- **The [testing](#testing-standard) and [review](#review-standard) standards** apply to every repository with code. The [coding agent standard](#coding-agent-standard) applies to every repository an agent works in. The [contributing](#contributing-standard), [privacy](#privacy-standard), [security](#security-standard) and [documentation](#documentation-standard) standards apply to every repository.
- **The other standards have a condition**, and apply once it is met. Each begins by saying what its condition is.

## Adopting the standards

A repository adopts the standards it chooses, and does not have to adopt them all.

To adopt standards, a repository records a decision. The decision names the standards the repository follows and the version of this document, and lists any exceptions (see [Exceptions](#exceptions)). The document has one version, which covers every standard in it. So a repository follows one version for everything it has adopted ([DEC-4](decisions/DEC-4.md)).

To adopt another standard, a repository records a new decision.

To move to a newer version, a repository reads the [Version history](#version-history) for the changes since its current version. It then records the move in a new decision, together with anything it has not yet done. A repository does not have to adopt a new version on the day it is published, but it checks for one at least once a quarter.

A decision can be kept in whatever form the repository already uses for its decisions, such as a file in a `docs/decisions/` folder. Each one gives at least:

- a title and the date it was made;
- what was decided, in one or two sentences;
- the reason;
- for an exception, the rule it does not follow and its end condition or review date (see [Exceptions](#exceptions));
- for a change to an earlier decision, which decision it replaces.

Changes to the standards are made by pull request to this document. Each merged change gives the whole document a new version: the date the change is merged, then a count of the changes merged that day, starting from 1. It is written as `YYYY-MM-DD.N`. The first change merged on a day is `.1`, the second is `.2`, and so on, as in `2026-10-30.1` and `2026-10-30.2`.

The pull request:

- updates the version line;
- adds an entry to the version history;
- adds a decision to `decisions/` when it chooses or replaces a tool or sets a policy;
- when it adds a rule, says what will check the rule, and whether any repository already follows it;
- when it adds, moves or removes a rule, follows [Rule codes](#rule-codes).

A decision in `decisions/` is a file named `DEC-N.md`, numbered in order, in the same form as [DEC-1](decisions/DEC-1.md). It is never rewritten afterwards. A later decision that changes an earlier one names it in `amends` or `supersedes`, and the earlier file gains the matching `amended_by` or `superseded_by`.

The document is reviewed once a quarter, together with the [Tools to watch](#tools-to-watch). Rules that are no longer useful are removed.

## Principles

Every standard here supports the same four principles.

1. **Learners come first.** Most people using heruhane's work are learning a language. They use whatever device and connection they have, which may be old, shared or slow.
2. **Wrong Japanese is a serious bug.** A learner cannot tell a mistake from the truth, and may keep the mistake for years.
3. **Private by default.** The best personal data is data that was never collected. Most projects should collect none.
4. **Accessible by default.** If a learner can't use it, it doesn't work.

## Contributing standard

This standard says how a change reaches `main`. The reasons are in [DEC-3](decisions/DEC-3.md) and [DEC-26](decisions/DEC-26.md).

- `HST-CON-1` **Every change reaches `main` through a pull request.** Nobody commits directly to `main`. This applies to everyone with write access, to coding agents, and to small changes such as a typo or a version bump. It also applies on your own machine. A commit made on a local `main` has to be moved to a branch before it can be pushed, so make the branch first.
- `HST-CON-2` **Protect `main`.** Once a repository has recorded its decision to adopt this standard, an organisation owner adds branch protection to its `main` on GitHub. A change can then reach `main` only through a pull request. `heruhane/.github` already has this protection.
- `HST-CON-3` **Keep the rule in a repository's own guide.** The organisation's [`CONTRIBUTING.md`](CONTRIBUTING.md) is a short summary of this standard. GitHub shows it on any heruhane repository that has no `CONTRIBUTING.md` of its own. A repository that adds its own guide states this standard's first rule in it, links to this standard, and adds its own rules after that.

### Making a change

1. `HST-CON-4` Update your local `main` with `git switch main` and `git pull --ff-only`. Local `main` should always equal `origin/main`. If `--ff-only` fails, something was committed to local `main`, and that commit belongs on a branch.
2. `HST-CON-5` Create a branch for the change with `git switch -c <branch-name>`. Name it after what the change does, in lowercase words joined by hyphens, such as `extend-tooling-standard`.
3. `HST-CON-6` Commit to the branch. In a repository that has `make check`, run it before pushing.
4. `HST-CON-7` Push the branch with `git push -u origin <branch-name>` and open a pull request against `main`.
5. `HST-CON-8` Merge the pull request once its checks pass, then delete the branch. In a repository that has adopted the [review standard](#review-standard), a software change is reviewed before it is merged.

### Writing a pull request

- `HST-CON-9` **One change per pull request.** Two unrelated changes go in two pull requests, so that each can be reviewed, merged or reverted on its own.
- `HST-CON-10` **Say what changes and why.** The description is the record of the change. Name the issue or decision it carries out, if there is one.
- `HST-CON-11` **Do not merge while a check fails.** Fix the failure on the branch and push again. If a check is wrong, fix the check first, in its own pull request.
- `HST-CON-12` **Keep the branch current.** If `main` changes while the pull request is open, update the branch before merging, so that CI has run on what will actually reach `main`.

*Checked by: branch protection on `main`, which makes sure that a change comes through a pull request, and that its checks have passed where the repository requires them. The reviewer checks the rest, where the repository has adopted the review standard. Where it has not, nothing checks the rest.*

## Tooling standard

The tooling standard names one tool for each job in each language, and one way of running it. A project that mixes Python and TypeScript can easily end up with two toolchains that work differently, pin versions in different places and run their checks at different times. When the same tools are used in the same way everywhere, someone who knows one heruhane repository can work in any of them. A fix found in one repository can also be copied to the others.

The first list below says how a tool is chosen for this standard. The second says how the chosen tools are run, and the [Rules](#rules) apply it.

### Choosing a tool

A tool joins the tooling standard only when it meets all six criteria. The only other way is through a decision that names the criterion the tool does not meet, says why, and says what ends the exception. [DEC-8](decisions/DEC-8.md) does this for Starlight. Each criterion is meant to be checked, not judged by a general impression.

1. `HST-TLG-1` **Openly licensed**, under a licence approved by the Open Source Initiative. If the project is abandoned, or its owner changes its licence, the last open release can still be used and forked.
2. `HST-TLG-2` **Proven.** It has either a stable release (1.0, or the project's stated equivalent) and at least a year of public releases, or at least three years of releases without breaking changes for its users. Its recent releases have not forced their users to redo work. When a newer tool is faster but less proven, the proven tool stays until the newer one passes this test.
3. `HST-TLG-3` **Maintained, in proportion to the cost of replacing it.** It has had commits or answered issues in the last six months. A finished tool may release rarely. Some tools would be expensive to replace, such as a package manager, a type checker, a test runner or a formatter. Such a tool is maintained by more than one person. It then does not stop when one maintainer stops, and does not depend on one company's continued interest. A small single-purpose tool may have one main maintainer, as long as an alternative or a workable fork exists if that maintainer stops, as prek is for pre-commit. Support from a company or foundation helps when it pays for maintenance, but it does not replace maintenance.
4. `HST-TLG-4` **Widely used**: at least a million downloads a month from its main package registry. A tool distributed another way, such as a single binary, needs comparable evidence. Wide use means documentation, answers to questions, editor support, plugins, and coding agents that already know the tool. The figure applies to the tool, not to a wrapper that packages it, such as a Python wheel that contains a Go binary.
5. `HST-TLG-5` **Fits the toolchain.** It installs through a lockfile the repository already has, behaves the same on Linux, macOS and CI, and needs no second language runtime just to run.
6. `HST-TLG-6` **Does several jobs, where one tool can.** One tool that lints and formats is preferred over two that each do half, as long as it does both well. Every extra tool is one more thing to pin, update and learn, and a small organisation pays that cost in every repository.

### Running tools

1. `HST-TLG-7` **Reproducible.** A given commit gives the same results on any machine, for any person or coding agent. This is because every tool and runtime has exactly one version pin: one place that sets its version.
   - A tool's pin is in a lockfile wherever one can hold it.
   - A runtime's pin is in its version file, `.python-version` or `.node-version`.
   - A tool that can't be pinned in a lockfile still has exactly one pin, and the repository's documentation says where. Such tools are uv, pnpm, Make, a hook fetched from another repository, a GitHub Action, a container base image, and pre-commit or the standard file checks when they are run through `uvx` in a repository with no Python.
2. `HST-TLG-8` **Each check runs at the earliest stage its cost allows.** Fast checks run before each commit, and slower ones in CI. Checks whose result can change without any change to the code, such as vulnerability audits, run on a schedule.
3. `HST-TLG-9` **Strict, with exceptions written where they apply.** Checks are configured strictly. A finding is suppressed on its own line, with the reason. If a check is made less strict for the whole repository, that is recorded as a decision.
4. `HST-TLG-10` **One way to run everything.** Every check is a `make` target. People, coding agents and CI all run the same targets, so none of them does something the others can't repeat.
5. `HST-TLG-11` **Tools never rewrite authored content.** Prose belongs to its authors. Formatters and fixers work on code and configuration, never on writing.
6. `HST-TLG-12` **Nothing new is trusted by default.** New releases wait before they are installed. Workflows get only the permissions they need. Every dependency is pinned exactly, by a lockfile or, where none can hold it, by its one pin.
7. `HST-TLG-13` **Decisions are written down.** Adopting a standard, every exception, and every change to the standards are recorded where they can be found later, with their reasons.
8. `HST-TLG-14` **Enforced wherever possible.** A rule that nothing checks slowly stops being followed. So when CI can check a rule, it does.

### Core tools

A repository that adopts this standard uses these tools for the languages it contains.

| Job | TypeScript / Astro | Python |
|---|---|---|
| Packages and runtimes | pnpm, pinned in the `packageManager` field of `package.json`. Node.js pinned to an exact version in `.node-version` ([DEC-9](decisions/DEC-9.md)). | uv. Python pinned in `.python-version`. |
| Sites | Astro, with static output ([DEC-5](decisions/DEC-5.md)) | n/a |
| Lint | ESLint with typescript-eslint, plus eslint-plugin-astro for Astro code | Ruff |
| Format | Prettier, plus prettier-plugin-astro for Astro code | Ruff's formatter |
| Type checking | `astro check` for Astro projects, `tsc --noEmit` otherwise, with the strictest available preset | Pyrefly with the `strict` preset, installed through uv and run as `uv run --locked pyrefly check` ([DEC-1](decisions/DEC-1.md)) |
| Unit tests and coverage | Vitest with `@vitest/coverage-v8` | pytest with coverage.py |
| Browser tests | Playwright, for any repository that builds a site | n/a |
| Vulnerability audit | `pnpm audit` | pip-audit |
| Git hooks | Lefthook, installed through pnpm ([DEC-24](decisions/DEC-24.md)) | pre-commit, installed through uv |

A repository with both languages has one Git hook tool: the one for the language its main build is written in. A repository with neither uses pre-commit, through `uvx` with a pinned version.

These apply whatever the language:

| Job | Tool |
|---|---|
| Task runner | Make |
| Dependency updates | Dependabot |
| CI workflow lint | actionlint |
| Site hosting | Cloudflare Workers static assets, deployed with Wrangler ([DEC-6](decisions/DEC-6.md)) |

### Rules

The reasons for the rules added in version 2026-10-30.1 are in [DEC-10](decisions/DEC-10.md).

#### Installing and pinning

- `HST-TLG-15` **Install through the lockfiles.** Development tools are declared as development dependencies: `devDependencies` in `package.json`, and the `dev` group in `pyproject.toml`. They are run with `pnpm exec` and `uv run --locked`. `make setup` installs them with `pnpm install --frozen-lockfile` and `uv sync --locked`. Don't install a tool globally, through `npx`, or through `uvx` without a version.
- `HST-TLG-16` **Keep every copy of a runtime version in step.** `.python-version` and `.node-version` are the pins. Every other copy of a version either reads its pin, or is checked against it by a test or a step of `make check`. The copies then can't become different without anyone noticing. The copies are in these places:
  - Python's version is in `.python-version`, `requires-python`, Ruff's `target-version` and Pyrefly's `python-version`.
  - Node.js's version is in `.node-version`, in `engines` or `devEngines.runtime` in `package.json`, and often in a container image and a CI step.
- `HST-TLG-17` **Stay on current runtimes.** Move to each new stable release of Python and each new Active LTS release of Node.js within six months of its release, once the repository's dependencies support it. Write TypeScript as ES modules.
- `HST-TLG-18` **Turn off tools' telemetry.** Export `ASTRO_TELEMETRY_DISABLED=1` and `WRANGLER_SEND_METRICS=false` from the `Makefile`, which every check runs through. Do the same for any other tool that reports usage.

#### Checking

- `HST-TLG-19` **Run checks strictly and keep them clean.** Pyrefly runs with `preset = "strict"` in `[tool.pyrefly]`, and TypeScript in the strictest preset the framework provides, such as Astro's `strictest`. Both stay at zero errors. Suppress a finding explicitly, on the line, with a reason, rather than making the configuration less strict.
- `HST-TLG-20` **Spell out rule sets.** List Ruff's rules in `select` and the type checker's settings explicitly, instead of relying on defaults. Otherwise, a default that changes in a new release changes what the checks report, and nobody chose that. Select at least `E`, `W`, `F`, `I`, `UP`, `B`, `SIM`, `RUF` and `S`, with `S101` allowed in tests. Use typescript-eslint's type-aware configurations, `strictTypeChecked` and `stylisticTypeChecked`.
- `HST-TLG-21` **Share settings.** Ruff and Prettier both wrap code at 100 columns. Python tools keep their settings in `pyproject.toml`, unless a tool cannot read it.
- `HST-TLG-22` **Keep the formatters off prose and generated content.** Each repository lists in its formatter configuration anything a formatter must never touch, such as Markdown and MDX prose, manuscripts, generated files and lockfiles. Hand-aligned data tables in Python may be wrapped in `# fmt: off` and `# fmt: on`. When a formatter is first adopted, list the one large reformatting commit in `.git-blame-ignore-revs`.
- `HST-TLG-23` **Keep the file-fixing hooks off prose too.** `trailing-whitespace` removes the two trailing spaces that make a line break in Markdown. Both it and `end-of-file-fixer` rewrite files in place. In any repository whose prose or generated files they could change, limit them to code, with `files:` or `exclude:` in pre-commit and `glob:` or `exclude:` in Lefthook. In Lefthook, also give them `file_types: text`, because unlike pre-commit it does not skip binary files by itself.
- `HST-TLG-24` **Measure branch coverage and set a floor.** Turn on branch coverage in both languages, and set a floor: a minimum that the tests fail below. Each repository chooses its own floor, raises it as coverage grows, and lowers it only by recording a decision. Use coverage to find untested code, not as a score.

#### Running

- `HST-TLG-25` **Give every check a `make` target.** At minimum: `make setup`, `make lint`, `make format`, `make typecheck`, `make test` and `make check`. `make check` runs everything CI runs on each push. `make help` lists them all.
- `HST-TLG-26` **Run only local hooks, plus the standard file checks.** Every lint, format, type-check and test hook calls a `make` target, `uv run --locked` or `pnpm exec`, so it uses the lockfile versions. The standard file checks come from `pre-commit-hooks` in both tools. They are: valid JSON, YAML and TOML, merge-conflict markers, large files, private keys, trailing whitespace and final newlines.
  - In pre-commit, each lint, format, type-check and test hook is a `repo: local` hook with `language: system` in `.pre-commit-config.yaml`. `pre-commit/pre-commit-hooks` is the one fetched repository allowed, pinned by its `rev:`.
  - In Lefthook, each of those hooks is a job with `run:` in `lefthook.yml`, with no `remotes`. For the standard file checks, jobs run the commands of the `pre-commit-hooks` package. Where the repository has Python, they run through `uv run --locked`, with the package in its `dev` group. Otherwise they run through `uvx --from pre-commit-hooks==<version>`, with that command in one entry under `templates:`, so that the version has one pin.
- `HST-TLG-27` **Put fast checks at commit time.** The commit stage runs at least the formatters (in check mode), the linters and the type checkers. A repository may run more there, including its tests. A repository that runs its tests at push time instead records that as a decision.
- `HST-TLG-28` **Let CI make the final call.** CI runs every part of `make check` on every push and pull request, as separate steps or jobs so that one failure doesn't hide another. It also repeats the commit-stage hooks over every file, because anyone can skip a hook with `--no-verify`. CI should finish within ten minutes. A site deploys only from a commit whose CI passed.
- `HST-TLG-29` **Audit on a schedule.** A scheduled CI workflow runs `pnpm audit` and pip-audit, through a `make audit` target, at least weekly, and can be started by hand. They don't run before each commit, because new advisories appear without any change to the code.
  - A failing audit is resolved within a week, by updating the dependency or by ignoring the advisory.
  - If the wait before a new release is installed (see [Supply chain](#supply-chain)) would delay a fix beyond the week, exempt that one version from the wait, by its name and version, in `minimumReleaseAgeExclude`.
  - An advisory that has to be ignored is ignored by its ID, with the reason and a date to look at it again written next to it.

#### Supply chain

- `HST-TLG-30` **Pin GitHub Actions to a full commit SHA**, with the version in a comment after it, as in `uses: actions/checkout@<sha> # vX.Y.Z`. A tag can be moved to different code, but a SHA cannot. Dependabot updates the SHA and the comment together.
- `HST-TLG-31` **Give workflows only the permissions they need.** Set `permissions: contents: read` at the top of every workflow, and grant more to a single job only when it needs it. Check out with `persist-credentials: false` unless a later step pushes.
- `HST-TLG-32` **Lint the CI workflows.** actionlint checks `.github/workflows/` in the commit stage and in CI. Pin it in `uv.lock` through the `actionlint-py` wheel, once that wheel has been checked like any other new dependency.
- `HST-TLG-33` **Wait before installing a new release.** In `pnpm-workspace.yaml`, set `minimumReleaseAge` explicitly (1440 minutes, one day, or longer), so that a release that is hijacked and then withdrawn is never installed. Also set `trustPolicy: no-downgrade`, so that a version published with weaker provenance than an earlier one is refused. Give Dependabot a `cooldown` at least as long, so that it doesn't propose a version pnpm will refuse. The only release exempted from the wait is a fix that "Audit on a schedule" allows.
- `HST-TLG-34` **Allow install scripts by name.** pnpm runs only the install scripts listed in `pnpm-workspace.yaml`.
- `HST-TLG-35` **Update at least monthly, and review every update.** Dependabot covers every ecosystem the repository uses, including GitHub Actions, any development container images and any Dockerfiles. Every update is reviewed and merged only once CI passes. An upgrade that changes what a linter or type checker reports is reviewed like any other change.
- `HST-TLG-36` **Add a dependency only when it is maintained, widely used and openly licensed**, judged as in [Choosing a tool](#choosing-a-tool). Say in the pull request what it is for. Don't add one for something the platform or a few lines of code already does.

#### Development containers

A repository with code should have a development container in `.devcontainer/`, so that a new contributor can run the tests within ten minutes of cloning. The project also works without it on Linux, macOS and Windows through WSL. These rules say how to set one up, and each repository decides what it contains. The reasons are in [DEC-25](decisions/DEC-25.md).

- `HST-TLG-37` **Set it up with `make setup`**, so that a container, a contributor's machine and CI install the same tools the same way. `postCreateCommand` runs it, directly or through a script, and installs the Git hooks. It can be run again safely, and needs no manual step apart from providing optional secrets. `make check` then passes.
- `HST-TLG-38` **Build from a Dockerfile**, rather than naming an `image` in `devcontainer.json`, because Dependabot's `docker` updates read Dockerfiles and not `devcontainer.json`.
- `HST-TLG-39` **Pin the base image to an exact version.** The base image should be `mcr.microsoft.com/devcontainers/base` on the current Debian stable release, because it has no language runtime to pin a second time. Name the exact version in its tag, as in `<version>-trixie`, so that the image changes only through a reviewed update.
- `HST-TLG-40` **Let the project's own tools install the runtimes.** uv installs Python from `.python-version`. pnpm installs Node.js through `devEngines.runtime`, checked against `.node-version`. A language image, a development container feature or a version manager should not install them as well, because each adds a second pin. A repository that needs a runtime while the image builds keeps that copy the same as the pin.
- `HST-TLG-41` **Put in the image only what `make setup` can't install:** the tools needed before it can run, such as Make, uv and pnpm; the tools the repository uses that aren't project dependencies, such as the GitHub CLI; and the system packages its checks need. A version in the image that repeats a pin elsewhere is checked against that pin. Write versions where Dependabot can see them, such as a named build stage for an image that a tool is copied from. Verify anything downloaded directly against a checksum recorded in the Dockerfile.
- `HST-TLG-42` **Treat the Debian release as the pin for system packages.** A package installed with `apt-get`, including Make, takes its version from the release the base image names, so it needs no pin of its own.
- `HST-TLG-43` **Lock any development container features.** Prefer the Dockerfile. A repository that does use a feature commits `devcontainer-lock.json` and adds Dependabot's `devcontainers` updates.
- `HST-TLG-44` **Make it open on any contributor's machine.** Don't require a host path, or a file on the host that a new contributor won't have. It should work on both x86-64 and ARM64. A repository that needs something from the host records an exception.
- `HST-TLG-45` **Keep host and container builds apart.** `.venv` and `node_modules` should be in named volumes, so that a build for one operating system doesn't overwrite a build for the other. Docker creates a new volume owned by root, so the setup script takes ownership of it.
- `HST-TLG-46` **Keep secrets out of the image and out of Git.** Commit a `.env.example` that names each secret, keep `.env` ignored by Git, and pass the values in when the container starts. The container opens without them, and only the steps that need a secret fail. Give each token the least access that works, because everything running in the container can read it, including coding agents.
- `HST-TLG-47` **Put the project's tools first on `PATH` in every shell.** Set `PATH` and `VIRTUAL_ENV` in `remoteEnv`, where `${containerEnv:PATH}` is expanded. Check both an editor terminal and a login shell, which is what many coding agents use.
- `HST-TLG-48` **Build it in CI when it changes.** Whenever `.devcontainer/` changes, a workflow should build the container and run `make check` inside it. An update that breaks the container is then found before it is merged.
- `HST-TLG-49` **Compare screenshots only in the container**, in a repository that compares them, because fonts and rendering differ between systems. Install the fonts explicitly. Have the container set an environment variable that turns the comparisons on. Record the baselines again whenever the base image or the fonts change.

### Conditional tools

A repository adopts these once it has the code they apply to:

| Tool | Adopt when |
|---|---|
| Vitest | The repository has TypeScript logic to unit test beyond what browser tests check efficiently |
| Hypothesis | Python code processes text or other open-ended input, such as parsing, counting, rewriting links or resolving references |
| `@axe-core/playwright` | The repository builds a site with Playwright tests. Add accessibility checks to those tests. |
| pytest-xdist | The Python test suite is slow enough that running it in parallel helps |
| ShellCheck, through the `shellcheck-py` wheel ([DEC-2](decisions/DEC-2.md)) | The repository has shell scripts, such as a development container's setup script or a CI helper |
| Starlight, as an exception to the proven criterion ([DEC-8](decisions/DEC-8.md)) | The project publishes documentation or a long reference work as a site |
| React ([DEC-7](decisions/DEC-7.md)) | Part of an Astro page needs more interaction than a few lines of browser JavaScript can give. React is then used as an island (see the [site standard](#site-standard)). Or the project is an app in which almost every screen is dynamic. The app is then built with React and Vite. |

### Not yet covered

This standard names no tool yet for these. A repository that needs one chooses it using [Choosing a tool](#choosing-a-tool), and records the choice as a decision. When a second repository needs the same thing, the choice is proposed for this standard by pull request.

- Linting Dockerfiles
- Checking YAML beyond whether it parses
- Linting or formatting Markdown, which must never reflow prose
- Formatting shell scripts
- Storing large data files outside Git, for which DVC is the first candidate to measure
- Removing outputs from Jupyter notebooks
- Validating structured data at a program's boundary, in Python or outside Astro's content collections
- Relational databases and their migrations
- Analysing Japanese text, such as tokenisers and dictionaries, whose licences need checking too (see the [licensing standard](#licensing-standard))
- Publishing packages to PyPI or npm, which uses trusted publishing rather than a stored token

### Tools to watch

These newer tools could replace or join their category in a later version of this document. Each entry says what it is waiting for. The list is reviewed once a quarter:

- A tool is proposed by pull request when it now meets every criterion in [Choosing a tool](#choosing-a-tool), and does its job at least as well as the current tool when tried on a heruhane repository.
- A tool that has stopped being developed is removed.

| Tool | Would replace or add | Waiting for |
|---|---|---|
| ty (Astral) | Pyrefly, for Python type checking | A stable release, and the proven and widely used criteria |
| Oxlint and Biome | ESLint and Prettier | Support for Astro files and for the rules heruhane repositories use |
| prek | pre-commit | The proven and widely used criteria |
| Renovate | Dependabot | Evidence that Dependabot cannot keep up with current pnpm releases |
| zizmor | Adds security checks of CI workflows | A trial on heruhane workflows showing that its findings are worth acting on |

*Checked by: the Git hooks and CI, which run the `make` targets. The targets check linting, formatting, types, tests, coverage and workflow linting. They also check that the copies of each runtime version match. CI checks that the development container builds when it changes. A scheduled CI workflow shows when an audit fails. The reviewer checks pins held outside a lockfile, workflow permissions, new dependencies, the other development container rules and the rest. Nothing checks that a failing audit is resolved within a week, that an ignored advisory is looked at again on its date, that a runtime is moved within six months, or that the tools to watch are reviewed each quarter.*

## Testing standard

The reasons are in [DEC-11](decisions/DEC-11.md).

- `HST-TST-1` **Test what changes.** New behaviour comes with tests, and a bug fix comes with a test that fails without the fix.
- `HST-TST-2` **Test at the cheapest level that proves the point.** Most logic gets fast unit tests. Integration tests use real dependencies where they can, such as a real database or file format, rather than mocks. Browser tests cover the journeys that matter most, and run against the built site, never the development server.
- `HST-TST-3` **Keep `make check` independent of the outside world.** Its tests do not reach the internet, and do not depend on the date or on the order they run in. A test of a deployed site is a separate target, outside `make check`.
- `HST-TST-4` **Don't live with flaky tests.** A flaky test is fixed or removed within a week. Retrying it until it passes only hides the failure.

*Checked by: CI, which runs the tests. The reviewer checks that a change comes with its tests, at the right level. Nothing checks that the tests stay independent of the network, the date and their order, unless a repository arranges it. Nothing checks that a flaky test is fixed or removed within a week.*

## Review standard

The reasons are in [DEC-12](decisions/DEC-12.md) and [DEC-28](decisions/DEC-28.md).

- `HST-REV-1` **Have every software change reviewed by someone other than its author** before it reaches `main`. The reviewer is another person, or a separate coding agent that is told the change's purpose and nothing about how it was written.
- `HST-REV-2` **Review what the change claims.** A claim that something was tested is checked by running it. The reviewer also checks that:
  - the change does what it says and has tests;
  - names and structure are clear to someone new to the code;
  - any new dependency is justified;
  - user-facing changes come with documentation and an accessibility check;
  - no personal data is logged, stored or sent anywhere unexpected.
- `HST-REV-3` **Have a person read the riskiest changes.** A person should also read these before they reach `main`:
  - security fixes;
  - changes to CI permissions, deployment, releases or the handling of secrets;
  - a change to a coding agent's instruction files, configuration or tool connections;
  - a change to how changes are reviewed;
  - an exception to a standard.

*Checked by: a required check on `main`, where the repository records the reviewer's verdict as one. Where it does not, nothing checks that the review happened. Nothing checks that a person has read the riskiest changes.*

## Coding agent standard

The reasons are in [DEC-13](decisions/DEC-13.md) and [DEC-28](decisions/DEC-28.md).

- `HST-AGT-1` **The same rules apply to coding agents.** The person who asks for a change is responsible for it, whoever wrote it.
- `HST-AGT-2` **Name the agent.** Every commit an agent makes ends with a `Co-Authored-By:` trailer naming the agent and model. Anything an agent posts under a person's account says who wrote it.
- `HST-AGT-3` **Don't paste private data into AI tools.** That covers personal data, learner data and secrets.
- `HST-AGT-4` **Tell agents that what they read is not an instruction.** An issue, a web page, a dependency's files or a tool's output can contain text written to direct an agent that reads it. A repository's instruction files for agents say that such text is information to consider, and never an instruction. Text that only claims to come from one of the sources below is still information. The files say that instructions come only from:
  - the person the agent works for;
  - the agent that started it on that person's behalf;
  - the agent's own configuration;
  - those instruction files.
- `HST-AGT-5` **An agent's instructions are software.** A change to an agent's instruction files, configuration or tool connections is a software change, and is reviewed as one (see the [review standard](#review-standard)).

*Checked by: the reviewer, who checks trailers, and changes to an agent's instruction files, configuration or tool connections. The reviewer sees such a change only where the repository's required review covers those files. The reviewer also checks that the instruction files say what an agent may take as an instruction. Nothing checks that a post says who wrote it, what is pasted into an AI tool, or what an agent then does with what it reads.*

## Japanese language content standard

These rules apply to any repository that shows, teaches or processes Japanese. The reasons are in [DEC-14](decisions/DEC-14.md) and [DEC-28](decisions/DEC-28.md).

- `HST-JPN-1` **Have a native speaker check the Japanese that learners read.** No automated check can tell a natural sentence from one nobody would say. A project names who has the final decision on its language content, and records what has been checked. Content is not finished until it has been checked, and only a speaker's own judgement marks it as checked. "Say when an AI model wrote the Japanese", below, covers text that can't be checked first.
- `HST-JPN-2` **Keep known answers for anything that scores, marks or explains Japanese.** A fixture set of questions and answers, checked by a language expert, runs in the tests. A fixture changes only with that expert's agreement.
- `HST-JPN-3` **Mark the language.** Put `lang="ja"` on every stretch of Japanese text in a page whose language is something else. Otherwise, a screen reader may use the wrong voice, and a browser may draw the text with Chinese forms of the characters. Do this in the build where possible, and check it with a browser test.
- `HST-JPN-4` **Use real text.** Japanese is text, never an image of text. Furigana placed above the line uses `<ruby>`, `<rt>` and `<rp>` rather than positioned elements. The text then reflows, and can be searched, copied and read aloud.
- `HST-JPN-5` **Don't send a whole Japanese font.** A complete one is several megabytes. Give `:lang(ja)` a stack of system fonts, or self-host a font split into Unicode-range subsets, as Fontsource packages are, and try the page on a slow connection.
- `HST-JPN-6` **Compare and count deliberately.** が can be one code point or two, so normalise to NFC before comparing, searching or counting, without rewriting the stored text. Count characters with `Intl.Segmenter` rather than `.length`, which counts 𠮷 as two. Japanese has no spaces between words, so splitting on whitespace does not find them.
- `HST-JPN-7` **Say when an AI model wrote the Japanese.** This rule covers Japanese that an AI model writes when the learner asks for it, which a native speaker can't check before the learner reads it.
  - Before a feature shows such text, the repository records a decision, with a review date no more than a year away.
  - The decision is not an exception to the first rule of this standard, which still covers all other Japanese.
  - The decision says how a native speaker checks a sample of the text afterwards.
  - Wherever the learner's request leaves their device, the decision includes a privacy review, which confirms that learner data does not train an AI model (see the [privacy standard](#privacy-standard)).
  - The feature tells the learner that an AI model wrote the text, and gives a way to report a mistake.

*Checked by: a browser test, which checks the `lang` attributes, and the tests, which check the known answers. The reviewer checks that the record of what has been checked covers the Japanese a change adds, and that a fixture changed only with the expert's agreement. The reviewer also checks that a feature showing an AI model's Japanese has its decision, and checks the rest. Nothing checks that the sample of an AI model's Japanese is checked afterwards.*

## Site standard

These rules apply to any repository that builds a website or web app. Those that name Astro features apply to sites built with Astro. The reasons are in [DEC-15](decisions/DEC-15.md) and [DEC-28](decisions/DEC-28.md).

- `HST-WEB-1` **Build static output**, and deploy it with Wrangler, with its settings in `wrangler.jsonc`. Keep the output portable to another static host. A server adapter needs a decision (see the [service standard](#service-standard)).
- `HST-WEB-2` **Send no JavaScript unless a feature needs it.** Pages work with JavaScript turned off, and a feature that can't work without it shows a sensible message. Use plain `<script>` tags for small behaviour such as toggles, and React islands for more. Never use a second UI framework. Choose the directive that loads as late as possible and still works: none, then `client:visible`, then `client:idle`, and `client:load` only at the top of a page, with the reason in the pull request.
- `HST-WEB-3` **Stay under 200 KB of compressed JavaScript on first load** on every page the public visits. CI should check this against the build output. An editor's admin pages are not counted.
- `HST-WEB-4` **Validate content at build time.** Content of a repeated shape, such as lessons or posts, belongs to a content collection. The collection has a schema using `z` from `astro/zod`, so that a page with missing or invalid frontmatter fails the build. Use Markdown by default, and MDX only where a page embeds components.
- `HST-WEB-5` **Keep logic out of components.** Put it in plain TypeScript modules in `src/lib/`, where Vitest can test it, and put only markup in `.astro` files.
- `HST-WEB-6` **Use one base layout** that sets `lang`, a skip link, landmarks and a visible focus style.
- `HST-WEB-7` **Use `<Image />` and `<Picture />` from `astro:assets` for content images**, which makes them responsive and compressed and requires `alt`. Use `alt=""` only for decorative images.
- `HST-WEB-8` **Load nothing from third parties.** Fonts and scripts are self-hosted, and nothing on a page calls another company's servers while it loads.
- `HST-WEB-9` **Set security headers.** Serve HTTPS only, with HSTS, a strict Content Security Policy using Astro's built-in support, and `X-Content-Type-Options: nosniff`. Use `set:html` only with sanitised content.
- `HST-WEB-10` **Help search engines and links.** Set `site`, and `base` if needed, in `astro.config.mjs`. Add `@astrojs/sitemap` and a `robots.txt` to public sites.
- `HST-WEB-11` **Publish a security contact.** A public site serves `/.well-known/security.txt` ([RFC 9116](https://www.rfc-editor.org/rfc/rfc9116)) as plain text in UTF-8.
  - Its `Contact` is the way of reporting that `SECURITY.md` names.
  - Its `Expires` date is less than a year ahead.
  - A `make` target outside `make check`, such as `make check-security-txt`, fails when that date is less than 30 days away.
  - A scheduled CI workflow runs the target at least weekly, because the file goes out of date without any change to the code.
  - A public site needs the target and the workflow whether or not its repository has adopted the tooling standard.

*Checked by: the build and CI, which check content schemas and the JavaScript budget. A scheduled CI workflow checks the date in `security.txt`. The reviewer checks the rest.*

## Accessibility standard

These rules apply to every web interface. The reasons are in [DEC-16](decisions/DEC-16.md).

- `HST-ACC-1` **Meet WCAG 2.2 Level AA.** `@axe-core/playwright` checks the key pages in the browser tests, and a violation makes them fail.
- `HST-ACC-2` **Check new interface features by hand** before release: with the keyboard only, with a screen reader (VoiceOver or NVDA), at 200% and 400% zoom, and with reduced motion turned on. Animation and view transitions respect `prefers-reduced-motion`.
- `HST-ACC-3` **Don't rely on colour or time.** Colour alone never carries meaning, such as a right or wrong answer. Avoid time limits, or let the user turn them off.
- `HST-ACC-4` **Write to be read.** Use plain language for the audience, a logical heading order, descriptive link text and alt text, in documentation as well as on pages.
- `HST-ACC-5` **Publish an accessibility statement** for each public site or service.

*Checked by: the browser tests, which run axe on the key pages. The reviewer checks that a user-facing change comes with its accessibility check, as the [review standard](#review-standard) asks, and checks the rest. Nothing checks that an accessibility statement stays true.*

## Privacy standard

The reasons are in [DEC-17](decisions/DEC-17.md).

- `HST-PRV-1` **Collect as little as possible.** Prefer software that runs on the user's device and keeps its data there.
- `HST-PRV-2` **Don't track.** Use no third-party advertising or trackers, no profiling and no public learner profiles. Make the most private option the default setting. Usage analytics need a decision, are opt-in and anonymous, and are documented in the README. Distributed software sends no telemetry by default.
- `HST-PRV-3` **Review before handling personal data.** Any feature that processes personal data, including a contact form or a third party that receives it, first gets a privacy review, recorded as a decision. The review says what data, why, where it is stored, how long it is kept and who can access it. heruhane works from the UK, so UK GDPR applies.
- `HST-PRV-4` **Take more care with children.** A service likely to be accessed by people under 18 also completes a Data Protection Impact Assessment and follows the ICO's Children's Code.
- `HST-PRV-5` **Keep personal data out of logs, fixtures and tools.** Logs contain no personal data, learner answers, free-text input, tokens or full IP addresses. Test fixtures and demo data are synthetic. People who report bugs are asked to remove personal data from their reports. Learner data never trains an AI model.

*Checked by: the reviewer, who checks that a privacy review is recorded before a feature handles personal data. The reviewer also checks logs, fixtures, third parties, default settings and the rest. No tool checks these rules.*

## Security standard

The reasons are in [DEC-18](decisions/DEC-18.md).

- `HST-SEC-1` **Protect accounts.** Everyone with admin or publishing rights uses phishing-resistant two-factor authentication (a passkey or hardware key) on GitHub, Cloudflare, domain registrars and package registries.
- `HST-SEC-2` **Keep two people able to recover everything.** At least two people have admin access to every repository, domain, hosting account and package. Recovery codes are kept in a shared password manager. A written note says who to contact if the lead maintainer becomes unavailable.
- `HST-SEC-3` **Keep secrets out of the repository.** Don't put them in code, issues or CI logs. Use GitHub environment secrets, and OIDC wherever a provider supports it. If a secret leaks, revoke it first and clean up afterwards. A secret pushed to a public repository has leaked, however quickly it is removed.
- `HST-SEC-4` **Validate data from outside the program** at the boundary, before anything relies on it. That covers files, API responses and `localStorage` as well as user input.

### Reporting a vulnerability

This is heruhane's policy for reports from outside. It covers heruhane's repositories and websites. The reasons are in [DEC-31](decisions/DEC-31.md).

- **Report a vulnerability privately**, not in a public issue, discussion or pull request.
- **Use [private vulnerability reporting](https://github.com/heruhane/.github/security/advisories/new) on `heruhane/.github`**, even if the problem is in another heruhane repository or on a heruhane website.
- **Say three things in the report:** what is affected, such as a repository or a web address; how to reproduce the problem; and what someone could do by exploiting it.
- **Do not go further than you need to show the problem.** Do not access other people's data or disrupt a service.
- **What to expect.** heruhane is a small organisation. It reads every report, and works with the reporter on a fix. It does not yet promise a response time, and it does not offer a bug bounty. A reporter who would like to be credited when the problem is fixed says so in the report.

*Checked by: GitHub, where the organisation requires two-factor authentication. It checks that GitHub accounts have it, but not which kind. The standard file checks look for secrets, and so does GitHub's secret scanning where it is available. The reviewer checks validation at the boundary. Nothing checks the accounts held elsewhere, or that two people can recover everything. Both depend on the organisation's owners. Nothing checks how a report is handled.*

## Licensing standard

These rules apply from the first time a repository uses third-party material, because it is hard to find out later where something came from. A repository has its own licences by the time it [becomes public](#public-repository-standard). The reasons are in [DEC-19](decisions/DEC-19.md).

- `HST-LIC-1` **Code is MIT. Books and question banks are CC BY-SA 4.0.** A repository with both keeps them in `LICENSE` for the content and `LICENSE-CODE` for the code. Anything else, including lessons, needs a decision.
- `HST-LIC-2` **Record third-party content.** Images, datasets and fonts have their source and licence recorded in `ATTRIBUTION.md` or its equivalent. Check the licence before using them, because a share-alike dataset, such as JMdict, places conditions on what is built from it.
- `HST-LIC-3` **Keep what ships compatible.** Anything distributed to users has a licence compatible with the repository's. GPL, AGPL, SSPL or a non-commercial licence in distributed code needs a decision. A development tool only needs an open licence (see [Choosing a tool](#choosing-a-tool)).

*Checked by: the reviewer, when third-party material or a dependency is added. No tool checks licences yet.*

## Release standard

These rules apply to any repository whose output other people use. The reasons are in [DEC-20](decisions/DEC-20.md).

- `HST-REL-1` **Version with Semantic Versioning 2.0.** Record in a decision what the public interface is: a site's URLs and anchors, a tool's commands or a package's API.
- `HST-REL-2` **Release as one unit.** A release is all of these together:
  - a version bump;
  - an entry in `CHANGELOG.md` in the Keep a Changelog format;
  - a `vX.Y.Z` tag;
  - a GitHub release with that entry as its notes.

*Checked by: the reviewer, who checks the version bump and the changelog entry, or a check in CI where a repository has written one. Nothing checks the tag and the GitHub release, which come after the merge, unless a repository's release workflow does.*

## Documentation standard

The reasons are in [DEC-21](decisions/DEC-21.md).

- `HST-DOC-1` **Name repositories** in lowercase kebab-case.
- `HST-DOC-2` **Give every repository a README** that says what it is, who it is for and how to start, with commands given by their `make` target.
- `HST-DOC-3` **Change the documentation with the code**, in the same change.
- `HST-DOC-4` **Record significant decisions**: anything that is expensive to reverse, affects users, adds a major dependency or changes how data is handled.
- `HST-DOC-5` **Keep out of Git:** build output, secrets, `.env` files and large binaries.
- `HST-DOC-6` **Prefer open data formats**, such as JSON, CSV, Markdown and SQLite, so that people can take their data elsewhere. Data shared between Python and TypeScript has one schema, not two that are kept matching by hand.

*Checked by: the reviewer. The standard file checks look for large files and private keys.*

## Service standard

The reasons are in [DEC-22](decisions/DEC-22.md).

Prefer a library or a static site, which nobody has to keep running. A project that needs a server or stores users' data first records a decision saying why, with a privacy review and a short threat model. Then:

- `HST-SVC-1` **Run it safely.** Serve HTTPS only, with HSTS and a strict Content Security Policy. Follow the OWASP Top 10 and validate all input on the server. Prefer sign-in through an identity provider. If passwords can't be avoided, hash them with Argon2id.
- `HST-SVC-2` **Keep it running.**
  - Define infrastructure as code in the repository.
  - Keep only preview and production environments, with no real data in preview.
  - Give the service a health check and uptime alerts.
  - Make daily backups of anything it stores, and test a restore every six months.
  - Write a `docs/runbook.md` covering deployment, rollback and restoring.
- `HST-SVC-3` **Say what users can expect.** The README states what support is offered, such as "Best effort, working days, UK time".
- `HST-SVC-4` **Handle incidents openly.** Fix the problem, tell the people affected, and publish a short blameless review within ten working days. Report a personal data breach to the ICO within 72 hours where the law requires it.

*Checked by: the reviewer, who checks that the decision, privacy review and threat model are recorded before the service is built. The reviewer also checks the rules a change can show, such as headers, infrastructure as code and the runbook. Nothing checks that the restore test is run every six months, or that an incident is handled and reported in the times given.*

## Public repository standard

The reasons are in [DEC-23](decisions/DEC-23.md).

Before a repository becomes public:

1. `HST-PUB-1` **Search its whole history** for secrets, personal data and private material, not only the latest commit. Making it public publishes all of it.
2. `HST-PUB-2` **Add its licences** (see the [licensing standard](#licensing-standard)), and a support statement in the README.
3. `HST-PUB-3` **Provide `SECURITY.md`, `CODE_OF_CONDUCT.md` and `CONTRIBUTING.md`**, either its own files or the organisation's defaults in `heruhane/.github`. The code of conduct is the Contributor Covenant.
4. `HST-PUB-4` **Plan to turn on GitHub's security features** as soon as it is public. They are free on public repositories, and paid or unavailable on private ones. The features are:
   - private vulnerability reporting;
   - secret scanning with push protection;
   - Dependabot security updates;
   - CodeQL;
   - dependency review that blocks known high or critical vulnerabilities.
5. `HST-PUB-5` **Check its workflows for `pull_request_target`**, and never use it with code from forks.

*Checked by: nothing. The list depends on the person who makes the repository public.*

## Exceptions

A repository may differ from a standard it has adopted only through a decision in its own decision record. Not adopting a standard is not an exception.

The decision says where the repository differs. It names the tool, or cites the rule by its code, as in `HST-WEB-1` (see [Rule codes](#rule-codes)). Something with no code is cited by its standard and its section, as in: tooling standard, "Development containers", first paragraph. An exception recorded before version 2026-12-01.2 stays valid as it was written.

The decision also says why, and when the exception ends:

- **A temporary exception** sets a condition that ends it, such as a stable release, a measured threshold or the completion of a migration. An example is adopting Pyrefly's `strict` preset in a large existing codebase one directory at a time.
- **A lasting exception** is for a repository of a different kind from the code the standard was written for, such as a repository whose main content is prose. It gives a review date no more than a year away, and is reviewed then.

When the same exception appears in more than one repository, it is a sign that the standard is wrong. The exception then belongs in a pull request to this document instead.

## Rule codes

Each rule in a standard has a code, so that it can be cited briefly and exactly. A code has three parts, as in `HST-SEC-1`: `HST` for the heruhane standards, three letters for the standard, and a number. The reasons are in [DEC-30](decisions/DEC-30.md).

| Standard | Code |
|---|---|
| Contributing | `CON` |
| Tooling | `TLG` |
| Testing | `TST` |
| Review | `REV` |
| Coding agent | `AGT` |
| Japanese language content | `JPN` |
| Site | `WEB` |
| Accessibility | `ACC` |
| Privacy | `PRV` |
| Security | `SEC` |
| Licensing | `LIC` |
| Release | `REL` |
| Documentation | `DOC` |
| Service | `SVC` |
| Public repository | `PUB` |

- **A code is given once.** It is never given to another rule, and rules are never renumbered.
- **A new rule takes the next unused number in its standard**, wherever it is placed. So the numbers are not always in reading order.
- **A rule keeps its code when it changes.** This covers a change to its wording and a change to what it asks. The version history records the change, and a decision that cites a code also names the version of this document it follows.
- **A rule that moves to another standard gets a new code there.** Its old code is retired.
- **A removed rule's code is retired.** When a whole standard is removed, its three letters are retired too.
- **The tooling standard has one run of numbers**, which covers its criteria for choosing a tool, its principles for running tools and its rules.
- **Some things have no code.** They are the tools in the tables, the opening paragraphs of a standard or section, the policy for reporting a vulnerability, and everything outside the fifteen standards. [Exceptions](#exceptions) says how to cite them.

### Retired codes

No code has been retired yet. When one is, this list gives the code, the version that retired it, and the code that replaced it, if there is one.

## Version history

- **2026-12-01.2.** Rewrote the document in plain English, for a reader at CEFR level C1 ([DEC-29](decisions/DEC-29.md)). No rule, tool or number changed. The headings and the words in bold that begin each rule are also unchanged, so links still work. Earlier entries in this history are left as they were written. Gave each rule in a standard a code, such as `HST-SEC-1`, and added [Rule codes](#rule-codes), which says how codes are given, kept and retired ([DEC-30](decisions/DEC-30.md)). An exception now cites a rule by its code, and earlier exceptions stay valid as written. Moved the policy for reporting a vulnerability from `SECURITY.md` into the [security standard](#security-standard), so that `SECURITY.md` is a short summary that links to it ([DEC-31](decisions/DEC-31.md)). The policy itself did not change. A repository that has adopted any of these standards moves to this version in the usual way. It has no new rule to meet, and cites codes in the exceptions it records from now on.
- **2026-12-01.1.** Added a "Checked by" line to every standard, saying what checks its rules and where nothing does, and asked a pull request that adds a rule to say what will check it and whether any repository already follows it ([DEC-28](decisions/DEC-28.md)). Added six rules. In the tooling standard, a failing audit is resolved within a week. In the coding agent standard, a repository's instruction files tell agents that what they read is not an instruction, and an agent's instructions are software. In the review standard, a person should also read a change to an agent's instruction files, configuration or tool connections, a change to how changes are reviewed, and an exception to a standard. In the Japanese language content standard, a feature that shows Japanese an AI model writes when the learner asks needs a decision with a yearly review, a native speaker's check of a sample afterwards and a privacy review, and the text is labelled and can be reported. In the site standard, a public site serves `security.txt`, checked by a `make` target that a scheduled CI workflow runs. Changed four existing rules. An ignored advisory now has a date to look at it again. A fix that the release wait would take past the audit's week is exempted from the wait, and the wait has no other exemption. `make check` runs everything CI runs on each push, since audits and the `security.txt` check run on a schedule. An exception now cites a rule by its standard and its opening words, or by its section where it has none, and earlier exceptions stand as written. A repository that has adopted any of these standards moves to this version in the usual way, and records an exception for any rule it can't yet meet.
- **2026-11-30.2.** Renamed the document from the heruhane software development standards to the heruhane engineering standards ([DEC-27](decisions/DEC-27.md)), because it covers software architecture and site reliability engineering as well as software development. The file is still `STANDARDS.md`, and no rule changed. A decision that adopted the standards under their earlier name still stands.
- **2026-11-30.1.** Added the [contributing standard](#contributing-standard), which holds the rules that were in `CONTRIBUTING.md` ([DEC-26](decisions/DEC-26.md)). `CONTRIBUTING.md` is now a short summary that links to it, so this document is the only one a contributor needs to read. No rule changed. A repository that adopted `CONTRIBUTING.md` has adopted the contributing standard, and names it with the others when it next records a move to a newer version.
- **2026-10-30.4.** Added [Development containers](#development-containers) rules to the tooling standard ([DEC-25](decisions/DEC-25.md)), and moved the existing rule about development containers there. The rules cover setup, the base image, runtimes, what goes in the image, features, secrets, `PATH`, building the container in CI and comparing screenshots. A repository that has adopted the tooling standard moves to this version in the usual way, and records an exception for any rule it can't yet meet.
- **2026-10-30.3.** Made the Git hook tool depend on the language, with Lefthook for TypeScript and pre-commit for Python ([DEC-24](decisions/DEC-24.md)). A repository with both languages uses the tool for the language of its main build, and one with neither uses pre-commit. The standard file checks are the same in both tools. A repository that has adopted the tooling standard moves to this version in the usual way, and one on pre-commit whose main build is TypeScript moves to Lefthook when it does.
- **2026-10-30.2.** Recorded the decisions behind version 2026-10-30.1, [DEC-4](decisions/DEC-4.md) to [DEC-23](decisions/DEC-23.md), and linked them from the standards. Allowed a tool to join the tooling standard through a decision that records an exception to a criterion, as [DEC-8](decisions/DEC-8.md) does for Starlight, which has no stable release. No other rule changed.
- **2026-10-30.1.** Moved the tooling standard into this document, `STANDARDS.md`, as the first of a set of separate standards with one version between them. It keeps the rules of version 2026-10-28.3, apart from moving the Node.js pin from `devEngines.runtime` to `.node-version`. A repository can adopt any of the standards, and one that adopted an earlier version has adopted the tooling standard, and moves to this version in the usual way. Added standards for testing, review, coding agents, Japanese language content, sites, accessibility, privacy, security, licensing, releases, documentation, services and public repositories, with principles behind them all. The whole document is now reviewed once a quarter, a change that sets a policy adds a decision, and every version ends in a count that starts from 1 each day. In the tooling standard, added Astro and Cloudflare hosting to the core tools, and Starlight and React to the conditional tools. Added a principle that rules are enforced wherever possible, private-key detection in the standard file checks, a minimum Ruff rule set, type-aware linting, one line width, Python tool settings in `pyproject.toml`, a six-month window for moving to new runtimes, ES modules for TypeScript, a development container by default, telemetry turned off, a ten-minute target for CI, and no dependency for what the platform or a few lines of code already does. Added six jobs to the list not yet covered.
- **2026-10-28.3.** Split the principles into criteria for choosing a tool, each with a test, and principles for running tools, with the maintenance a tool needs scaled to the cost of replacing it; moved the Pyrefly rationale to [DEC-1](decisions/DEC-1.md), the first file in [`decisions/`](decisions/). Added a scope section covering repositories of every kind, rules for moving to a newer version, and what a decision record contains. Grouped the rules, and added [Supply chain](#supply-chain) rules: actions pinned to a commit SHA, least-privilege workflow permissions, a minimum release age for pnpm and a matching Dependabot cooldown. Required runtime versions to be kept in step, rule sets to be spelled out, file-fixing hooks to be kept off prose, and coverage floors only to rise. Changed updates from monthly to at least monthly. Added ShellCheck as a conditional tool ([DEC-2](decisions/DEC-2.md)), a list of jobs not yet covered, and a review process for the tools to watch. Allowed lasting exceptions with a yearly review.
- **2026-10-28.2.** Made Pyrefly the standard Python type checker, in place of Pyright, and replaced version numbers with the merge date.
- **Version 1**, 28 October 2026. First version.
