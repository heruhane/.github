---
id: DEC-48
title: "A development container holds only the secrets that everyday work needs, and no production credential"
date: 2026-12-29
topics: tooling, security
holding: "A development container is given only the secrets that everyday work in it needs. A production credential, which is one that can itself change a hosting account, a package registry or a live service, stays out of it. A GitHub token for everyday work may stay. When a person needs a production credential, such as to roll a site back, their own command reads it from their password manager and passes it to that one task on their own machine and outside the container, or they use the provider's dashboard. The command should write the value to no file. CI keeps its own copy, as an environment secret or through OIDC. A production credential that a container has held is renewed."
amended_by:
superseded_by:
amends: DEC-34
supersedes:
applies:
codified_in: STANDARDS.md, Development containers
---

## 48. A development container holds only the secrets that everyday work needs, and no production credential

*Decided 29 December 2026, in standards version 2026-12-29.1.*

**Decided.** `HST-TLG-38` changes. It already said how a secret reaches a development container. It now also says which secrets may. No rule is added or retired, and no tool is added.

**Why.** Every process in a container can read every secret the container was given. [DEC-34](DEC-34.md) said so, and left few permissions and an early expiry as the main protection. That is not enough for a token that can change production, for three reasons:

- **A container runs a great deal of code that nobody here wrote.** Installing, building and testing a project runs its dependencies. One malicious package could read the token and send it away. It would not need to break out of the container.
- **A coding agent can be misled.** An agent reads web pages, issues and the files of dependencies. `HST-AGT-4` tells it that none of these is an instruction, but nothing guarantees that. This is not a judgement of the agent. A secret that is not there cannot be misused, whoever is working.
- **The token goes round every other protection.** With a hosting provider's token, a live site can be changed with no pull request, no review and no CI.

The cost of removing it is small. Where CI deploys and releases with its own copy, everyday work does not need one in the container. A person needs it only for rare tasks, such as rolling a site back, or deploying while CI is down.

**What counts as a production credential.** It is one that can itself change a hosting account, a package registry or a live service. Signing in to a provider from inside the container stores the same kind of credential there, so nobody does that either. A token for a separate test account, which can reach nothing live, is not one. A repository whose everyday work does need a production credential records an [exception](../STANDARDS.md#exceptions).

**A GitHub token may stay.** People and agents use it all day, for pull requests and issues. It does not change the live service itself, but it is not harmless. In a repository that releases from CI, a token that can merge, or push a release tag, can start a deployment. That path leaves a history on GitHub. Branch protection covers a merge, but not a new tag, and it holds only where the token cannot change settings or workflows. A repository can narrow the path by limiting who creates release tags, or by requiring a person's approval on the environment that deploys. GitHub offers that approval for a private repository only on some plans. A token acts as its owner, so either limit works only if that token cannot meet it. This decision accepts the risk that is left, and does not remove it. `HST-SEC-6` still asks that the token expires and has the fewest permissions that work.

**How a person uses one.** Their own command reads the credential from their password manager, and passes it to one task, on their own machine. Many password managers have a command that does this through the environment of a single process, so the value should reach no file. A person starts it, and never an agent (`HST-AGT-6`). So an agent can no longer deploy or roll back by hand, and asks a person.

**What this gives up.**

- **A rollback needs a person** with access to the provider's account, or with the credential on their own machine. Where only one person has that access, recovery waits for them (`HST-SEC-2`). The provider's dashboard, where it can roll back, needs neither the project's tools nor the token.
- **The task runs the project's code on the person's machine,** outside the container, while the credential is in its environment. The approval may also cover more than one item, as DEC-34 says. So the person uses the provider's dashboard where it can do the task. Otherwise they follow the steps below. This happens rarely, where the token in a container was exposed all day.

**Running a task with the credential.** The usual checkout is not safe for this, even when Git reports no changes. A container mounts it, `.git` included, so code in the container can change its Git settings. Git on the person's machine then runs a program that those settings name, with the credential in its environment. A second worktree shares the same settings. So a person:

1. clones the repository afresh from GitHub, into a folder that no container mounts, at a commit on `main` or a release's tag;
2. installs the tools, and builds what they can, before the credential is passed;
3. runs the one task, in a terminal that no agent shares, and closes that terminal afterwards.

This closes the direct route, and not every route. Using Git in the usual checkout on the person's machine can already have run code from the container there. That code could have changed the person's own settings, which a fresh clone also obeys. So the provider's dashboard comes first.

**What checks this.** `.env.example` names each secret the container reads, so the reviewer can see a production credential there. Nothing checks what a person's own file holds beyond those names, or whether someone has signed in to a provider inside the container.

**What has been tried.** No repository has yet worked this way. Before the first repository to adopt this version removes the credential from its container, it checks each rare task: a rollback, and a deploy while CI is down. It does each one, or goes as far as is safe, from the provider's dashboard or a person's own machine. It records which it did, and what it found, in the decision that adopts the version. One part was tested on 29 December 2026, in a scratch repository on Linux. A program named in the main checkout's Git settings ran when `git status` was run in a second worktree, and could read a made-up token. It did not run in a fresh clone.

**Alternatives considered.**

- **Leaving the rule as it was, and trusting each repository to choose.** Repositories copy their container setup from one another, so one repository's choice spreads without being made again.
- **A production credential with fewer permissions, kept in the container.** A token that can roll back can also change what a site serves, so the permission that matters would remain.
- **Limiting the container's network access.** It would make a stolen token harder to send away. But everyday work needs the web, and a destination that must be allowed, such as GitHub, can also receive a secret.
- **Reading the password manager from inside the container.** DEC-34 rejected it, because the container would need a credential of its own.
- **Working in a virtual machine.** It strengthens the boundary around the container. It does nothing for a secret that is inside.

**How this amends an earlier decision.** [DEC-34](DEC-34.md), in one respect: it let a container be given any developer secret, and named a hosting provider's token as an example of one. A production credential is still a developer secret, kept in a password manager, but it no longer goes into a container. The rest of DEC-34 stands.

**Obligations.**

- **Remove each production credential** from `.env.example`, from the container's configuration and from the file that fills it. Then create the container again, because Docker keeps the values it was created with.
- **Check first that the rare tasks work without it,** from a person's own machine or the provider's dashboard.
- **Document how a person does those tasks,** from the dashboard or a fresh clone, naming no password manager.
- **Renew the credential** once no container holds it, because a copy may already have been taken. Put the new value everywhere that uses it, CI's copy in each repository included, before deleting the old one. A repository that does not renew it says why.
