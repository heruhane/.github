---
id: DEC-46
title: "A site that will never be public is served from one hostname kept for private sites, and a private site admits named people"
date: 2026-12-15
topics: sites, security, privacy
holding: "A site that its repository has decided will never be public is served from the organisation's hostname for private sites, at a path named for its repository. One Cloudflare Access application covers that whole hostname and admits nobody, and each site there has an application of its own. The standards do not name the hostname, and a private repository records it. A site that may become public later is served at the address it will then have, behind Access until it launches. A private site has no workers.dev or preview address, and its deploy checks, before and after deploying, that Access itself refuses a request without sign-in to each of its routes. A private site admits named people, each by their own account or exact email address, through the one identity provider its decision names. A service token may admit CI."
amended_by: DEC-47
superseded_by:
amends: DEC-15
supersedes:
applies:
codified_in: STANDARDS.md, Site standard
---

## 46. A site that will never be public is served from one hostname kept for private sites, and a private site admits named people

*Decided 15 December 2026, in standards version 2026-12-15.2.*

**Decided.** The site standard gains two rules. No rule changes or is retired, and no tool is added. Cloudflare Access is part of Cloudflare, which already hosts every site ([DEC-6](DEC-6.md)).

- **`HST-WEB-12`** says where a private site is served. A site that will never be public is served from one hostname kept for private sites, at a path named for its repository. A site that may become public later is served at the address it will then have. Either kind is behind Cloudflare Access, and has no `workers.dev` or preview address. Its deploy checks, before and after deploying, that Access itself refuses a request without sign-in.
- **`HST-WEB-13`** says who can sign in to a private site: named people, through the one identity provider that a decision names. A service token may admit CI.

**Why.** Some sites are written for a few people and never for the public, such as a handbook for a few readers. Others are private only until they are ready, such as a book in draft. Until now each private site was put behind Access in its own way, on a path of a public hostname. The standards said nothing about where such a site goes or who may sign in.

**`HST-WEB-12`: one hostname for sites that are never public.** A site on a path of a public hostname is public unless an Access application covers that path. A new route, or a path the application misses, is public as soon as it deploys. On the hostname for private sites, one application covers the whole hostname and admits nobody. Access applies the application with the most specific path ([application paths](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/)). It refuses anyone whom no policy admits ([policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)). So a site there that has no application of its own can be reached by nobody, rather than by everybody. A mistake shuts readers out instead of letting strangers in.

The hostname is only for sites that will never be public. A site that may launch is served at its future address from the start. Launching it then means removing its Access application, and no address changes. If a site on the hostname is later to be published after all, it moves, with a redirect. That should be rare, because a repository puts a site there only by a decision that it will never be public.

The standards do not name the hostname. They are public, and a reader of them has no need to know where the private sites are. A private repository records the hostname, and each repository that serves a site there names it in its own configuration.

Each site is a path named for its repository, not a subdomain of its own. Cloudflare's free certificate covers a domain and its first-level subdomains, and nothing deeper ([Universal SSL limitations](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/limitations/)). The sites share the hostname, so each Worker is on routes rather than a custom domain. Each site is built with its path as its base.

A Worker's `workers.dev` address and its preview addresses are public, and an Access application on another hostname does not cover them ([Version URLs](https://developers.cloudflare.com/workers/configuration/previews/)). So a private site turns both off. **The deploy's check.** It is the one thing that confirms Access is in front of the site, so the rule says what counts. Only Access's own answer is a refusal: its redirect to the sign-in page, or its own refusal page. A missing page or an error is not. A route with a mistake in its hostname could otherwise put a site on a public hostname, where a missing page before the first deploy would look like a refusal. The check covers every route in the site's configuration, and runs again after the deploy. On the hostname for private sites it also requests a path that no site uses. That shows the hostname's own application is still in place. It cannot show that no policy admits the wrong person.

**Sharing one hostname has a cost.** The sites there share an origin, so they share browser storage, and a script on one could read another that the same reader is admitted to. That is accepted, because the organisation writes every site there and none loads anything from a third party (`HST-WEB-8`). Each site's application should scope its cookie to its own path. Without that, a reader of two sites is sent back through sign-in on each change of site.

Access also ties a private site to Cloudflare, which a static site is otherwise free of (`HST-WEB-1`). That is accepted too. The site's output is still plain files, and another host's sign-in could stand in front of them.

**`HST-WEB-13`: readers are named people.** Access asks who someone is, and an identity provider answers. The repository chooses the provider, by a decision, because the right one depends on the readers. GitHub suits a site read by its developers. A personal Google account suits a reader who has no GitHub account of their own. What matters is that the account identifies the person.

Each person is named by their own account or their exact email address. A rule such as "emails ending in `@gmail.com`" would admit every Gmail user ([Google](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/google/)). An email rule also matches however the person signed in. So the application accepts the chosen provider only, or a one-time code sent by email would satisfy the same rule. CI that tests the live site uses a service token, which names no person.

**Privacy.** A reader's account name or email address is personal data. Cloudflare holds it in the policy, and logs each sign-in. The identity provider knows when the account signs in. A repository that serves a private site records the privacy review that `HST-PRV-3` asks for, saying who its readers are and how long the logs are kept.

**What checks these rules.** A private site's deploy checks that a request without sign-in is refused, and the reviewer checks its `wrangler.jsonc`. Nothing checks whom an application admits, or how its readers sign in. Those are set in Cloudflare's dashboard, by whoever administers the account. One heruhane repository already serves a site at its future public address behind Access, with a deploy check. No site is served from the hostname for private sites yet.

**Alternatives considered.**

- **Every private site on the one hostname, including one that may launch.** Each site would be protected by default. But a site that launched would change its address.
- **Each private site on a path of a public hostname, as before.** It needs no new hostname, but a site is public wherever its application does not reach.
- **A subdomain for each site.** Each site gets its own origin and needs no base path. But each new hostname is public until its application exists. A wildcard below the hostname for private sites would fix that, but needs a paid certificate.
- **Naming the hostname in the standards.** Every repository could read it there. But it would tell the public where the private sites are, for no gain to a public reader.
- **One identity provider for every private site.** It is simpler to state. But readers differ, and no one provider identifies all of them well.

**How this amends an earlier decision.** [DEC-15](DEC-15.md), in one respect: the site standard gains two rules. Nothing else in it changes.

**Obligations.**

- **Serve a site that will never be public from the hostname for private sites,** and a private site that may launch at its future address.
- **Admit each reader by name,** through the one identity provider a decision names.
- **Check Access's own refusal** of every route before and after each deploy.
- **Scope each application's cookie to its path** on the hostname for private sites.
- **Record a privacy review** before a private site admits its first reader.
