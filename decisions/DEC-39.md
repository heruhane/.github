---
id: DEC-39
title: "A development container is named after its repository"
date: 2026-12-09
topics: tooling
holding: "A repository's devcontainer.json should pass Docker --name with the repository's own name, through runArgs, so that the container can be told from another project's wherever containers are listed. Docker allows one container of a name on a machine, so a person who opens two checkouts at once changes the name in one."
amended_by: DEC-41
superseded_by:
amends: DEC-25
supersedes:
applies:
codified_in: STANDARDS.md, Development containers
---

## 39. A development container is named after its repository

*Decided 9 December 2026, in standards version 2026-12-09.4.*

**Decided.** A repository with a development container should name the container after the repository. `devcontainer.json` passes Docker's `--name` option through `runArgs`:

```json
"runArgs": ["--name", "<repository>"]
```

One rule is added to the tooling standard, `HST-TLG-43`, as a default and not a requirement. No tool is added.

**Why.** Docker gives a container with no name a random one, made of an adjective and a surname. A person who works on several repositories then has several containers whose names say nothing about what they hold. Every place that lists containers shows that name: `docker ps`, Docker's desktop application, and any command that takes a container's name, such as `docker exec` or `docker logs`. To find the right container, the person has to read its image, its mounts or its labels.

The repository's own name is the one name that is already fixed, already unique within the organisation, and already what the person calls the project. So it needs no new choice in each repository.

The `name` property of `devcontainer.json` does not do this. It is the name an editor shows for the configuration, and it does not reach Docker.

**Why a default and not a requirement.** Docker allows one container of a given name on a machine. That makes the default wrong for some ways of working:

- **Two checkouts of one repository open at once,** such as a second clone, or a Git worktree for each of several coding agents. The second container fails to start, because the name is taken.
- **A container left behind by a checkout that was deleted.** It keeps the name until it is removed.

A person in either case changes the name in one checkout, or removes the old container. A repository where that is the usual way of working leaves the option out, and says why. The words "should" in these standards mean exactly that.

**How this amends [DEC-25](DEC-25.md), in one respect.** DEC-25 says how a development container is built and what it holds. It says nothing about what the running container is called. This adds that, and changes nothing else in it.

Three alternatives were considered:

- **Leaving the name to Docker.** Nothing can clash. But the containers of several projects cannot be told apart by name.
- **A name that includes `${devcontainerId}`,** which differs for each checkout. Nothing can clash. But the identifier is a long string of letters and digits, so the name is no longer one a person can type or recognise at a glance.
- **Naming it by hand in each repository.** It allows any name. But it gives each repository a choice to make and to keep consistent, and the repository's name already serves.

This has two costs:

- **A second checkout does not open until its name is changed.** The failure is clear, because Docker says the name is in use. But it is a step that a new contributor would not expect.
- **`runArgs` is read only where Docker runs the container directly.** A hosted service that builds development containers may ignore the option. This was not checked for any such service.

**What checks this.** The reviewer, with the other development container rules. Nothing else does.

**Whether any repository already follows it.** None was checked. The rule is a default, so a repository adopts it when it next changes its development container, or says why it does not.

**Obligations.**

- **Pass `--name` with the repository's name** in `runArgs`, in a repository that has a development container, or say why not.
- **Change the name in one checkout** when two checkouts of a repository are open at once.
