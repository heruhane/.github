---
id: DEC-34
title: "Developer secrets are kept in a password manager, and stay out of the working tree"
date: 2026-12-08
topics: tooling, security, process
holding: "A developer secret, such as a person's GitHub or Cloudflare token, is kept in that person's password manager. No file that a person maintains by hand holds its value. The person's own command reads it, and fills a file that a development container reads when it is created. That file should be outside the working tree, and the repository creates it empty when it is missing, so the container opens without the secrets. A repository names no password manager, apart from a private record that only a private repository may hold. Every token expires and has the fewest permissions that work, and the organisation's owners decide which repositories it reaches. A coding agent never runs a command that reads a password manager. The standards name no product."
amended_by: DEC-48
superseded_by:
amends: DEC-13, DEC-18, DEC-25
supersedes:
applies:
codified_in: STANDARDS.md, Development containers; Coding agent standard; Security standard
---

## 34. Developer secrets are kept in a password manager, and stay out of the working tree

*Decided 8 December 2026, in standards version 2026-12-08.1.*

**Decided.** A developer secret is a token that a person uses from their own machine, such as a GitHub or Cloudflare token. Each person keeps theirs in a password manager, and their own command reads the value from there. One rule is changed and two are added, in three of the standards in [`STANDARDS.md`](../STANDARDS.md). No tool is added.

**Why.** `HST-TLG-38` asked for an ignored `.env` file in each repository, which a person filled in by hand. That kept secrets out of Git, but it left three problems:

- **The file is in the working tree.** Anything that reads the tree can read it. That includes a development server, an editor's AI tools and a coding agent. The tree is also mounted into the container, so the file is there as well as the environment variables.
- **Each repository has its own copy.** Renewing a token means editing every copy by hand. Work that is tedious is put off, so tokens live for a long time.
- **Nothing records where a token is.** After a leak, the first step is to revoke the token (`HST-SEC-3`). That is slower when nobody can say which files hold it.

**What a password manager changes, and what it does not.** A person maintains one copy of each token, so renewing it is one edit. A token can then expire sooner. No file in the working tree holds a value. Reading a value can need the person's approval, at least once in a session.

It does not change what happens inside the container. Every process there can still read a secret that was passed in, including a coding agent. Docker also keeps the values in the container's configuration. A token is read when the container is created, so a renewed token needs a rebuild. Few permissions and an early expiry therefore remain the main protection, and `HST-SEC-6` keeps both.

**The standards name no product, and a repository names one only in a private record.** A password manager is a person's own tool, like their editor. It runs on their machine, and no build, test or CI job runs it. So it does not join the tooling standard, and the criteria in [Choosing a tool](../STANDARDS.md#choosing-a-tool) do not apply. `HST-SEC-2` already asks for a password manager without naming one.

For that to stay true, a repository never calls a password manager. It only reads a file. Each person has their own command, kept on their machine and outside every repository, which fills that file from their password manager. A contributor who uses a different product writes a different command, and the repository does not change. A public repository publishes nothing about the product.

This document is public. The product heruhane uses, how its items are arranged, what each token can reach and how long a token lasts are recorded privately. Publishing them would help nobody follow these rules, and would tell an attacker what to imitate and where to look. That record may be a note in a private repository. It is the one exception to the rule that a repository names no password manager. Nothing else in a repository names the product.

**The rules, each with what checks it.**

- **`HST-SEC-6`, new: keep developer secrets in a password manager.** Each person has their own tokens, because a token acts as that person. The rule is for anyone whose token can read the organisation's private repositories, or change anything in its repositories or accounts. Every token expires, whether or not the organisation has set a maximum lifetime. On GitHub, an owner can set one as a [policy](https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization). GitHub then blocks a GitHub token that lasts longer from reaching the organisation. It does not cover another provider's tokens. Permissions are the kinds of access a token has, and it has the fewest that work. Which repositories it reaches is a separate choice, and the organisation's owners make it, because work in one repository often reads or changes another. A value that an AI tool or a log has seen is treated as leaked, because nobody can take it back. Nothing checks where a person keeps a token, or what it can reach.
- **`HST-TLG-38`, changed: keep secrets out of the working tree as well.** `.env.example` stays, and still names each secret. The rule no longer asks for an ignored `.env` in the repository. The container reads its values from a file, and the person's own command fills it. Keeping that file outside the working tree is a default, so a repository that can't yet do so says why. Docker's `--env-file` fails when its file is missing. So the repository creates the file, empty, on a machine where nothing has filled it. The container then opens without the secrets and without a password manager, and `HST-TLG-36` still holds. The rule's words "names no password manager" cover everything in a repository except the private record described above. The rule no longer repeats that a token has the least access that works, because `HST-SEC-6` now says so. The reviewer checks the container's configuration.
- **`HST-AGT-6`, new: an agent never reads a password manager.** A password manager can hold everything a person has, and some approve a whole session and not one item. An earlier draft let an agent run a repository's command that read one secret. But an agent can change a command in the working tree, and text written to steer it can make it do so (`HST-AGT-4`). The person would then approve a prompt they expected, and the changed command could read whatever that approval opened. So an agent runs no command that reads a password manager. A person starts it, as they start a container. The rule covers any password manager, including the shared one of `HST-SEC-2`. Nothing checks this. A person's own agent configuration can block a direct call, which catches a mistake. It does not stop a steered agent, which can make the call through a script. That configuration is outside the repository, because a rule there would have to name a product's command.

**How this amends earlier decisions.**

- **[DEC-13](DEC-13.md), in one respect.** The coding agent standard gains `HST-AGT-6`.
- **[DEC-18](DEC-18.md), in one respect.** The security standard gains `HST-SEC-6`. Its other rules are unchanged.
- **[DEC-25](DEC-25.md), in one respect.** `HST-TLG-38` no longer asks for an ignored `.env` in the working tree.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). These edits are one change: they move developer secrets from files into a password manager. The security rule says where a secret is kept. The container rule says how it reaches a container. The agent rule covers the new risk that a password manager brings. None of them is safe to adopt without the others.

**Which of these have been tried.** On 8 December 2026, one container was started with a host command that read its token from a password manager, on macOS. The person approved the prompt, and `gh` in the container was signed in. In that trial the command was in the repository, and it wrote the value to an ignored file in the working tree. It was not kept. Nothing else here has been tried. The first repository to adopt this version checks five things in particular:

- **A file outside the working tree.** Only the person can read it, and Docker's `--env-file` reads the values from there.
- **A machine where nothing has filled the file.** The repository creates it empty, and the container opens with no secrets.
- **A person's own command,** kept outside the repository. It fills the file, and the repository does not name it.
- **Linux, and Windows through WSL.** The trial was on macOS only.
- **Tools that read `.env` on the host.** A person passes them the value instead.

Four alternatives were considered:

- **Keeping the hand-written `.env`.** It costs nothing and needs no tool on the host. It has the three problems above.
- **A command in the repository that calls the password manager.** It was what the trial used, and it refreshes the file at each start. But it names a product in the repository, and an agent can change it.
- **Reading the password manager from inside the container.** A person's approval on the host does not reach into a container. The container would need a credential of its own, which is one more secret kept in a file.
- **Encrypting the secrets into Git.** It needs no service. But it puts every secret in a repository, some of them public, and the key is one more secret on disk.

This has seven costs:

- **A person may have to pay** for a password manager.
- **A person runs their command** before a container can receive a new token, and approves its prompt.
- **The file is a second copy, in plain text.** It is outside the working tree, where far less reads it. A coding agent working on the host can still read it, as it could read the old `.env`. A person can empty it once the container is created, because Docker then holds the values. The next rebuild then opens without secrets until they fill it again, so people will tend to leave it filled.
- **A token that reaches several repositories leaks for all of them.** A malicious package or a steered agent in one container can then act in each, and revoking the token interrupts work in each. An early expiry and few permissions limit this, and it is the owners' choice. Branch protection limits it only where the token cannot change settings or workflows.
- **A person's own command is outside review.** An agent working on the host could change it there. The person would then approve a prompt they expect, for a command that now reads more. The setting that stops an agent reading a password manager is also the person's own, and is outside review as well.
- **An approval can outlast the command.** Some password managers approve a whole session. An agent's shell that shares the session could then read with no prompt, and only `HST-AGT-6` stands against that. So a person runs their command where no agent's shell shares the approval, and locks the password manager afterwards. That is a step people will tend to skip.
- **The private record can be read where it is kept.** A coding agent or an AI tool working in that repository can read the note. So can any token that reads the repository. So the note holds only what a person needs. Deleting it later leaves it in the repository's history.

**Obligations.**

- **Move each developer secret into a password manager,** delete the hand-written `.env` files, and renew the tokens they held.
- **Read a container's secrets from a file** that the person's own command fills, and keep `.env.example` naming each one. The repository's documentation gives the file's path, so a new contributor knows what their command must write.
- **Name no password manager** in a repository, apart from the private record below. That includes its agent configuration and instruction files.
- **Give every token an expiry date.** An organisation owner sets the longest lifetime a token may have, and records it privately.
- **Stop coding agents running a command that reads a password manager.** Each person does this in their own agent configuration, outside the repository, where it allows that. A repository's instruction files give the rule too, in general words.
- **Run the command away from agents.** A person runs their own command where no agent's shell shares the approval, and locks the password manager afterwards.
- **Record privately** which product is used and how. A note in a private repository may hold that record. Before that repository is made public, the note is removed from its whole history (`HST-PUB-1`).
- **Record what the first trial finds,** in the decision that adopts this version.
