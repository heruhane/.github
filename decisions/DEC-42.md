---
id: DEC-42
title: "A convenience tool takes its latest version, with no pin"
date: 2026-12-09
topics: tooling
holding: "A convenience tool is one that no check, build, deployment or release runs, such as the GitHub CLI or an editor extension. It should have no pin, and is installed at its latest version. In a development container it should come from a feature, and the feature itself is still locked. A tool that the checks use, or that runs with the secrets of a deployment or a release, is never a convenience tool."
amended_by:
superseded_by:
amends: DEC-25, DEC-41
supersedes:
applies:
codified_in: STANDARDS.md, Installing and pinning
---

## 42. A convenience tool takes its latest version, with no pin

*Decided 9 December 2026, in standards version 2026-12-09.7.*

**Decided.** One rule is added to the tooling standard, `HST-TLG-44`, as a default. A convenience tool should have no pin, and is installed at its latest version. `HST-TLG-7` changes to name this as the one exception to its rule of one pin for each tool. No tool is added to the standard.

**What a convenience tool is.** It is a tool that no check, build, deployment or release runs. A person or a coding agent uses it while working, and its version cannot change what a commit produces. The GitHub CLI is one. So is an editor extension.

**Why.** Every tool has one pin so that a commit gives the same results on any machine. A convenience tool is outside that purpose: whatever its version, `make check` gives the same answer and the site builds the same way. A pin on it still has a cost:

- **Each new release is a pull request.** A pin that no lockfile holds is updated by a person (`HST-TLG-42`). That means a review, a CI run and a merge, for a change that cannot affect the software.
- **Without those pull requests, the pin goes stale.** A system package can be years behind its project. A person then works without fixes and features that the project released long ago.
- **Repositories already do this for editor extensions.** A development container installs each extension at its latest version, and some extensions have more access to the container than a command-line tool has. Pinning one kind and not the other is not consistent.

**Why a feature, and why it is still locked.** A development container feature can install a tool at its latest version when the container is built. So a rebuild brings the tool up to date, with no change to the repository. A feature is also code that runs as root while the image builds, which an extension is not. So the feature stays locked in `devcontainer-lock.json`, as `HST-TLG-31` asks, and Dependabot updates the lock. Only the version of the tool inside it floats.

**Where the line is.** A tool is not a convenience tool if either of these is true:

- **A check, a build, a deployment or a release runs it.** Runtimes, package managers, linters, type checkers, test runners and browsers for tests all stay pinned. A feature that installs one of these at its latest version breaks `HST-TLG-7`.
- **It runs with the secrets of a deployment or a release.** A deployment tool stays pinned, even where no check runs it.

**How this amends earlier decisions.**

- **[DEC-25](DEC-25.md)** preferred the Dockerfile to a feature. For a convenience tool, a feature is now the default. For everything else, DEC-25 stands.
- **[DEC-41](DEC-41.md)** put the rule of one pin in `HST-TLG-7`. That rule now has this one exception.

Two alternatives were considered:

- **An exact pin, with a scheduled workflow that opens a pull request for each release.** Every version would be reviewed. But it is a workflow to maintain in each repository, and it brings back the pull requests that this decision removes. Dependabot cannot update a version held in a feature's options or in a Dockerfile argument.
- **An exception in each repository.** The standards say that the same exception in more than one repository is a sign that the standard is wrong. The owner wants every repository to work this way, so it is a rule.

This has three costs:

- **Two machines may have different versions of a tool.** If a release breaks something, a repository names the last good version in the feature's options until it is fixed, and says why.
- **A new release is installed with no wait.** The wait in `HST-TLG-25` covers packages, and does not cover these tools. A convenience tool can read a developer's token, as anything in the container can (`HST-SEC-6`).
- **A container that is never rebuilt keeps its old version.** Nothing brings it up to date but a rebuild.

**What checks this.** The reviewer checks that a tool installed with no pin is a convenience tool, and that a feature is locked. No tool checks either.

**Whether any repository already follows it.** Repositories with a development container already install editor extensions this way. None yet installs a command-line tool this way.

**Obligations.**

- **Install a convenience tool at its latest version**, through a locked feature where the repository has a development container.
- **Keep a pin on every tool that a check, build, deployment or release runs.**
- **Keep `STANDARDS.md` within 65,536 bytes.** It is 39,878 bytes at this version.
