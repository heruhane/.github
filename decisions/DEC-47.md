---
id: DEC-47
title: "The hostname for private sites may have a homepage at its root, and a deploy checks which application refuses a request"
date: 2026-12-17
topics: sites, security, privacy
holding: "The root of the organisation's hostname for private sites may hold a homepage: one page, built by the private repository that records the hostname. The Cloudflare Access application that covers the whole hostname admits the homepage's readers, or nobody where there is no homepage. Those readers are people who may read every site on the hostname, named by a decision of that repository. A private site records its application's audience tag, and its deploy checks that the refusal of each of its routes names that application. On the hostname, the deploy also checks which application refuses a path that no site uses: the homepage's own, or another for a site at a path. After a change to whom an application admits, its existing tokens are revoked."
amended_by:
superseded_by:
amends: DEC-15, DEC-46
supersedes:
applies:
codified_in: STANDARDS.md, Site standard
---

## 47. The hostname for private sites may have a homepage at its root, and a deploy checks which application refuses a request

*Decided 17 December 2026, in standards version 2026-12-17.1.*

**Decided.** Two rules of the site standard change. No rule is added or retired, and no tool is added.

- **`HST-WEB-12`** lets the root of the hostname for private sites hold a homepage. The application that covers the whole hostname admits the homepage's readers, where it admitted nobody. Every private site records its application's audience tag, and its deploy checks that each refusal names that application.
- **`HST-WEB-13`** says who may read the homepage: only people who may read every site on the hostname. It also asks that an application's existing tokens are revoked after a change to whom it admits.

**Why.** [DEC-46](DEC-46.md) gave the hostname one application that covers all of it and admits nobody. A site with no application of its own was then refused to everyone. It also put every site at a path named for its repository, so the root of the hostname refused every visitor. A hostname that refuses everyone explains nothing, to the person refused or to its owner a year later. A page at the root can say what the hostname is for. It also shows that the arrangement works, on something harmless, before a site that matters depends on it.

Access cannot protect the root page apart from the rest of the hostname. So the root can hold a page only if the application that covers everything admits its readers. That is what the rule forbade.

**What was tested.** These were tested on 16 and 17 December 2026, on a hostname with one application covering all of it. A request without sign-in is redirected to the Access sign-in, and the redirect names the application that caught it (see below). That is how each result was seen.

- **An application cannot cover the root page alone.** The dashboard accepts `/` as a path and then drops it. After saving, the path is blank, and the application covers the whole hostname.
- **An application on the path `*` covers the root too.** [Cloudflare's page on application paths](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/) says in one place that a wildcard does not cover the apex domain. It did. Such an application also took every request from the one with a blank path. So a second application that blocks everyone on `*` cannot leave the root to the first.
- **Two applications with a blank path on one hostname can both exist.** Access applied the older. Nothing documents which is applied, so nothing should rely on it.
- **A change of policy does not end a session that has begun.** A reader admitted under an Allow policy kept reading after the policy became Block.

**What was read and not tested.** Access can be attached to a Worker itself, on all its routes ([Cloudflare Access for Workers](https://developers.cloudflare.com/workers/configuration/cloudflare-access/)). That page says an application on a hostname or path is applied first, and controls the address it matches. So an application that covers the whole hostname and blocks everyone would block the homepage's Worker too. The homepage would need a blocking application that leaves the root alone, which the tests showed cannot be made.

**`HST-WEB-12`: the homepage, and what the hostname's application admits.** The homepage is one page, at the root. The private repository that records the hostname builds it, so one repository answers for the hostname's application and for the page behind it. Where there is no homepage, the application admits nobody, as before.

**What this gives up, and what limits it.** Under DEC-46, a site whose own application was missing, or scoped wrongly, was refused to everyone. Now it is refused to everyone but the homepage's readers. Three things limit that.

- **The homepage's readers may read every site there** (`HST-WEB-13`). So such a mistake shows a reader nothing that they may not read.
- **The homepage is served on a route for the root page only.** Its Worker never answers for a path, so a missing route shows nothing either.
- **Each site's deploy fails on the mistake,** as the next part says. Under DEC-46, the mistake was seen when a reader was refused. Now the deploy's check is what sees it.

Three things are not limited, and are accepted.

- **Nothing runs between deploys.** An application deleted or scoped again in the dashboard, after its site is live, is not seen until that site next deploys. The check needs no credentials, so it is worth running again after any change in the dashboard.
- **A failing check does not take a live site down.** A homepage reader can reach the site until its application is put right, and not only until the next deploy.
- **The hostname's application now has a policy that admits someone.** A mistake in it, such as a rule for everyone or for a domain, would admit strangers to the homepage. It would also admit them to any site whose own application was missing. `HST-WEB-13` forbids such a rule, and nothing checks it.

**`HST-WEB-12`: the deploy checks which application refuses.** Access's redirect to its sign-in names the application that caught the request. Its address carries the application's audience tag, as `kid`, and again as `aud` inside its `meta` value. The tag is shown to any visitor who is refused, so it is not a secret. A site records its application's tag in its configuration. The tag is copied from the application's settings in the dashboard. A tag read from a redirect may be that of the wrong application. Its deploy then checks that the refusal of each route names that tag, before and after it deploys.

That one comparison catches a missing application, and one scoped to the wrong path. Without it, the hostname's own application would refuse the request, and the check would pass. It is asked of every private site, including one at its future public address. There it shows that the site's own application is the one in front, and not a broader one.

On the hostname for private sites, the deploy also asks for a path that no site uses. For a site at a path, an application other than its own must refuse there. A site's application scoped too widely, such as to `*`, would otherwise take over the whole hostname, as the tests showed. The homepage's own deploy checks that the hostname's application refuses there, which is its own.

Cloudflare documents the tag in a redirect only for its refusal page. If the sign-in redirect stopped carrying it, each deploy would fail, and nothing would be opened.

The check still asks without sign-in. It cannot show whom a policy admits.

**`HST-WEB-13`: the homepage's readers, and revoking tokens.** The homepage's readers are named by a decision of the repository that builds it, like any site's. They are people who may read every site on the hostname, for the reason above. When a new site arrives that a homepage reader may not read, that reader leaves the homepage first. So a repository that adds a site to the hostname checks the homepage's readers before it deploys.

Access does not end a session when a policy changes. A reader keeps the token they were given until it expires. So removing a reader takes two steps: the change to the policy, and revoking the application's existing tokens ([session management](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/)). The rule asks for the second after any change to whom an application admits. That is simpler to follow than judging which changes need it.

**Cookies.** A reader of the homepage holds a cookie from the hostname's application. DEC-46 asks each site's application to scope its cookie to its own path. The hostname's application has no path to scope to, so its cookie is sent to every site there, beside that site's own. Nothing documents which of the two Access reads. The first site at a path checks that a reader can move between it and the homepage without being sent round the sign-in again.

**What checks these rules.** A private site's deploy checks the refusal and the application that made it. The reviewer checks that the recorded tag is in the configuration. Nothing checks whom an application admits, or that its tokens were revoked. Those are done in Cloudflare's dashboard, by whoever administers the account.

**Alternatives considered.**

- **A second application on the path `*` that blocks everyone,** leaving the root to the hostname's application. It would have kept DEC-46's protection in full. It was tested, and it covers the root.
- **Access attached to the homepage's Worker,** with the hostname's application still admitting nobody. By Cloudflare's documentation, the hostname's application is applied first, so the homepage would be blocked.
- **The homepage at a path named for its repository.** It needs no change to the rule. But the page that explains the hostname would not be at the hostname, and the root would still refuse everyone.
- **No homepage.** The first site there would be the first proof that the arrangement works, and it is the site that most needs it to.
- **Checking the application only on the hostname for private sites.** A site at its future public address has the same risk of a broader application standing in front. The comparison costs one line.

**How this amends earlier decisions.**

- **[DEC-46](DEC-46.md), in three respects.** The hostname's application admits the readers of a homepage, where there is one. A site's deploy checks which application refuses a request, and not only that Access does. An application's tokens are revoked after a change to whom it admits. The rest of DEC-46 stands, including its obligations.
- **[DEC-15](DEC-15.md), in one respect.** Two rules of the site standard change.

**Obligations.**

- **Keep a homepage to one page at the root,** served on a route for the root alone.
- **Admit to the homepage only people who may read every site on the hostname,** named by a decision.
- **Record each private site's audience tag,** and check before and after each deploy that the refusal of every route names it.
- **Check which application refuses an unused path:** the homepage's own, or another for a site at a path of the hostname.
- **Check the homepage's readers** before adding a site to the hostname.
- **Revoke an application's existing tokens** after a change to whom it admits.
- **Check how the two cookies behave** when the first site at a path joins a hostname that has a homepage.
