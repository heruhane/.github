---
id: DEC-34
title: "Developer secrets are kept in a password manager, and stay out of the working tree"
date: 2026-12-08
topics: tooling, security, process
holding: "A developer secret, such as a person's GitHub or Cloudflare token, is kept in that person's password manager. No file that a person maintains holds its value, and a command reads it when it is needed. A development container receives its secrets from the password manager when it starts, and they should be written only outside the working tree. The container opens without the secrets or the password manager. A token has the fewest permissions that work, and expires within the lifetime the organisation sets. A coding agent never reads the password manager itself. The standards name no product."
amended_by:
superseded_by:
amends: DEC-13, DEC-18, DEC-25
supersedes:
applies:
codified_in: STANDARDS.md, Development containers; Coding agent standard; Security standard
---

## 34. Developer secrets are kept in a password manager, and stay out of the working tree

*Decided 8 December 2026, in standards version 2026-12-08.1.*

**Decided.** A developer secret is a token that a person uses from their own machine, such as a GitHub or Cloudflare token. Each person keeps theirs in a password manager, and a command reads the value from there when it is needed. One rule is changed and two are added, in three of the standards in [`STANDARDS.md`](../STANDARDS.md). No tool is added.

**Why.** `HST-TLG-38` asked for an ignored `.env` file in each repository, which a person filled in by hand. That kept secrets out of Git, but it left three problems:

- **The file is in the working tree.** Anything that reads the tree can read it. That includes a development server, an editor's AI tools and a coding agent. The tree is also mounted into the container, so the file is there as well as the environment variables.
- **Each repository has its own copy.** Renewing a token means editing every copy by hand. Work that is tedious is put off, so tokens live for a long time.
- **Nothing records where a token is.** After a leak, the first step is to revoke the token (`HST-SEC-3`). That is slower when nobody can say which files hold it.

**What a password manager changes, and what it does not.** There is one copy of each token, so renewing it is one edit. A token can then expire sooner. No file in the working tree holds a value. Reading a value needs the person's approval.

It does not change what happens inside the container. Every process there can still read a secret that was passed in, including a coding agent. Docker also keeps the values in the container's configuration. A token is read when the container is created, so a renewed token needs a rebuild. Few permissions and an early expiry therefore remain the main protection, and `HST-SEC-6` keeps both.

**The standards name no product.** A password manager is a person's own tool, like their editor. It runs on their machine, and no build, test or CI job runs it. So it does not join the tooling standard, and the criteria in [Choosing a tool](../STANDARDS.md#choosing-a-tool) do not apply. `HST-SEC-2` already asks for a password manager without naming one.

This document is public. The product heruhane uses, how its items are arranged, what each token can reach and how long a token lasts are recorded privately. Publishing them would help nobody follow these rules, and would tell an attacker what to imitate and where to look.

**The rules, each with what checks it.**

- **`HST-SEC-6`, new: keep developer secrets in a password manager.** Each person has their own tokens, because a token acts as that person. A token may reach one of the organisation's repositories or several. The organisation's owners decide which, because work in one repository often reads or changes another. A value that an AI tool or a log has seen is treated as leaked, because nobody can take it back. The organisation sets the longest lifetime a token may have. On GitHub, an owner can set it as a [policy](https://docs.github.com/en/organizations/managing-programmatic-access-to-your-organization/setting-a-personal-access-token-policy-for-your-organization), and GitHub then refuses a token that lasts longer. Nothing checks where a person keeps a token.
- **`HST-TLG-38`, changed: keep secrets out of the working tree as well.** `.env.example` stays, and still names each secret. The rule no longer asks for an ignored `.env` in the repository. The values come from the person's password manager when the container starts. Writing them only outside the working tree is a default, so a repository that can't yet do so says why. The container still opens without the secrets, and now also without a password manager, so `HST-TLG-36` still holds. The rule does not say how the values are read, because that depends on the product. The reviewer checks the container's configuration.
- **`HST-AGT-6`, new: an agent never reads the password manager.** A password manager can hold everything a person has, and some approve a whole session and not one item. An agent that reads it could then reach far more than the token it needs. So an agent runs only the repository's own command, which passes one secret to one program. A person approves a prompt only when they expect it. Nothing checks this, unless the agent's configuration stops it running the password manager.

**How this amends earlier decisions.**

- **[DEC-13](DEC-13.md), in one respect.** The coding agent standard gains `HST-AGT-6`.
- **[DEC-18](DEC-18.md), in one respect.** The security standard gains `HST-SEC-6`. Its other rules are unchanged.
- **[DEC-25](DEC-25.md), in one respect.** `HST-TLG-38` no longer asks for an ignored `.env` in the working tree.

**One change.** The contributing standard asks for one change per pull request (`HST-CTG-9`). These edits are one change: they move developer secrets from files into a password manager. The security rule says where a secret is kept. The container rule says how it reaches a container. The agent rule covers the new risk that a password manager brings. None of them is safe to adopt without the others.

**Which of these have been tried.** On 8 December 2026, one container was started with a host command that read its token from a password manager, on macOS. The person approved the prompt, and `gh` in the container was signed in. That trial wrote the value to an ignored file in the working tree, and it was not kept. Nothing else here has been tried. The first repository to adopt this version checks four things in particular:

- **Values written outside the working tree.** They go to a file that only the person can read, and Docker's `--env-file` reads them from there.
- **A machine without the password manager,** and a prompt that the person refuses. The container opens in both cases, with no secrets.
- **Linux, and Windows through WSL.** The trial was on macOS only.
- **Tools that read `.env` on the host.** They read the value from the password manager instead.

Three alternatives were considered:

- **Keeping the hand-written `.env`.** It costs nothing and needs no tool on the host. It has the three problems above.
- **Reading the password manager from inside the container.** A person's approval on the host does not reach into a container. The container would need a credential of its own, which is one more secret kept in a file.
- **Encrypting the secrets into Git.** It needs no service. But it puts every secret in a repository, some of them public, and the key is one more secret on disk.

This has three costs. A person may have to pay for a password manager. It asks for approval when a container starts. And a person who approves a prompt they did not expect may give away more than one token.

**Obligations.**

- **Move each developer secret into a password manager,** delete the hand-written `.env` files, and renew the tokens they held.
- **Pass a container's secrets in from the password manager** when it starts, and keep `.env.example` naming each one.
- **Set the longest lifetime a token may have,** as an organisation owner, and record it privately.
- **Stop coding agents reading the password manager,** in their configuration where it allows that, and in their instruction files.
- **Record privately** which product is used and how. In a private repository, that is its own decision record.
- **Record what the first trial finds,** in the decision that adopts this version.
