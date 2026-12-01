<!--
TITLE OPTIONS (pick one)
1. I Got a Breach Email on a Saturday. I Had Nothing to Rotate.
2. My CRM's Source Code Is Public. Its Keys Expire in 15 Minutes.
3. "Rotate Your Keys Today." What If You Didn't Have Any?

SUBTITLE
An OpenRouter provider was breached. My CRM deploys from a public repo, and the email asked nothing of it.

IMAGES: the deals board and the OpenProduct page are in docs/blog/images/.
The Orunbase workspace screenshot still has to be uploaded by hand where the
post marks its place; the line under it is the caption.

TAGS: Security, DevOps, Open Source, Cloudflare, SaaS
-->

# I Got a Breach Email on a Saturday. I Had Nothing to Rotate.

An OpenRouter provider was breached. My CRM deploys from a public repo, and the email asked nothing of it.

---

The email arrived on a Saturday with a subject line that was calmer than its contents.

> **Requests you sent through GMI Cloud may have been read**

OpenRouter was writing to say that GMI Cloud, one of the providers it routes model requests to, had been breached. An attacker had reached a system holding about three days of request content and, in OpenRouter's words, searched it for credentials in prompts.

> Your account sent 942 requests to GMI Cloud between October 20 and November 13.

That is a month of coding sessions, pasted logs and pasted configuration, and I could not have said what was in any one of them. The advice that followed was the advice every engineer knows:

> Rotate any keys, passwords, tokens or signed URLs that appeared in them, starting with the most privileged.

## It was not one provider

The fuller picture came out over the following days. [BleepingComputer reported](https://www.bleepingcomputer.com/news/security/openrouter-drops-ai-providers-over-leaked-prompts-and-secrets/) that the security firm Dragos had sent two million test prompts through OpenRouter, each carrying a unique tracking link or a decoy credential, and found that data from at least three providers had escaped. Some of the decoy AWS keys were later used against Dragos's test accounts. OpenRouter, which says its own systems were not breached, removed three providers and withdrew the zero-data-retention label from 125 endpoints.

[GMI Cloud's own notice](https://www.gmicloud.ai/en/blog/security-incident-affecting-gmi-cloud-endpoints-on-openrouter) is specific. Someone used two compromised credentials to enter a logging and monitoring system on October 21 and 22 and again from October 27, and those credentials were not revoked until November 18. GMI has since stopped logging prompt content.

In the same month, a campaign that researchers named wfx-loot used 4,837 hijacked GitHub accounts to open pull requests in 61,764 repositories. According to [Endor Labs](https://www.endorlabs.com/learn/github-actions-supply-chain-attack-targeting-ci-secrets-at-scale), its payload ran in at least 1,806 of them and took every secret the CI run could see.

Both stories come down to the same thing: a long-lived credential sitting where someone else could read it.

## "Rotate your keys" assumes you know which keys

Nobody keeps a record of every `.env` file pasted into a chat late at night, or every curl command with a bearer token in it. Rotation therefore becomes an audit of everything: each dashboard, each key, each redeploy, with some doubt left over about the one you forgot.

I began that audit for BrokeCRM, the product I have been building, and it was over quickly.

**There was nothing to rotate.**

That is not a claim about my discipline. The keys my pipeline uses do not live long enough to be worth stealing.

## A CRM with everything in the open

> [BrokeCRM](https://www.brokecrm.cloud) is a free CRM with contacts, companies, deals on a kanban board, notes, tasks, tags, search, and CSV import and export. It also has an MCP server, so an AI agent can work with your CRM through typed tools instead of free-form SQL.

![The BrokeCRM deals board](images/deals-board.png)
The deals board in the BrokeCRM demo, which runs in your browser on made-up data.

It is built on the open-source [Atomic CRM](https://github.com/marmelab/atomic-crm), reworked so that one deployment serves many organizations with each one's data kept apart. It runs on Cloudflare Workers with Postgres on Supabase.

**The whole repository is public** at [github.com/vijayakrishnans/openproduct-crm](https://github.com/vijayakrishnans/openproduct-crm). That covers the Terraform for the Supabase projects, the Cloudflare domain, Hyperdrive and KV, as well as the database migrations, the Workers, the web app and the CI pipeline that deploys them.

BrokeCRM is also an **OpenProduct**, which means the workspace that builds and deploys it is public along with the code.

![BrokeCRM on OpenProduct](images/openproduct-page.png)
BrokeCRM's page on OpenProduct, with the link through to its Orunbase workspace.

Anyone can open [openproduct.live/broke-crm/workspace](https://openproduct.live/broke-crm/workspace) and see what I see: the stage and prod URLs, every run, the pull requests that shipped and the work still in progress. The failed runs are there too.

[ Upload the Orunbase workspace screenshot here ]
The live BrokeCRM workspace: 107 runs in the last 7 days, 14 of them failed, 63 pull requests merged, and no key anywhere on the page.

People ask whether that is reckless. I have come to think it is the safer arrangement, because a private repository is where a production config gets committed "just for now" and a broad API token sits in CI settings for three years. When everything is public, you have to design as though everyone is reading, because they can.

## Where the secrets live

The repository deploys through [Orun](https://github.com/sourceplane/orun), an open-source CLI that reads the repo's `intent.yaml`, works out which components changed, and runs the jobs to deploy them. Its hosted side, **Orunbase**, holds the workspace's secrets and its connections to Cloudflare and Supabase, and decides what each CI run may touch.

I connected GitHub, Cloudflare and Supabase to the workspace once. Every merge to `main` since has deployed stage and then prod, and I have never copied a key into GitHub's settings.

### 1. CI proves who it is without a stored password

The workflow asks GitHub for one permission that matters here:

```yaml
permissions:
  contents: read
  id-token: write
```

With it, the job obtains an **OIDC token** from GitHub: a short-lived, signed statement that this is a workflow run in this repository, now. Orunbase checks the signature, checks the repository against the workspace's allow-list, and only then issues a token bound to one workspace and one project.

The workspace is named in the committed `intent.yaml`, so a run cannot land in the wrong place by omitting a flag. A repository that is not on the allow-list receives a `404`, which tells a prober nothing. A fork of my repository presents a token for the fork, and my workspace has no record of it.

### 2. The repository holds addresses, not secrets

Component files contain lines like this one:

```yaml
GITHUB_OAUTH_CLIENT_SECRET: "secret://ws_9JAJMRHA/openproduct-crm/{{ .environment }}/GITHUB_OAUTH_CLIENT_SECRET"
```

This is a reference to a value, and the value is encrypted in Orunbase. It is resolved only while a job is running, checked against what that job may read, and tied to the job's lease so that a finished runner cannot come back for it. Values are redacted from logs before the logs are written.

### 3. Cloudflare and Supabase keys are minted for each run

This is the part that made the breach email uneventful. The pipeline holds no standing Cloudflare or Supabase key. When a deploy job needs one, Orunbase mints it for that run:

- **Cloudflare:** a scoped child token that expires after **15 minutes** by default and never lasts more than an hour.
- **Supabase:** a short-lived Management API token, capped at one hour.

Suppose the worst: I paste a deploy log into a chat, it passes through a breached provider, and an attacker pulls the Cloudflare token out of it. GMI's intruder had weeks. That token had fifteen minutes, most of which my own deploy used.

**Rotation should not be an emergency that follows a breach. It should be how the system ordinarily works.**

## What this does not cover

Something long-lived has to exist, or nothing could mint anything. Here it is the parent grant that Orunbase uses to create the short-lived tokens, which is stored encrypted in Orunbase and nowhere else. A few values, such as the database password, are long-lived by nature. They are encrypted, handed only to the jobs that need them, and never printed.

Short-lived keys also have a limit, and wfx-loot shows where it is. That payload did not stop at stored secrets. It requested OIDC tokens from inside the hijacked runs and exchanged them for cloud sessions. If someone can run code as my repository, the pipeline will treat them as my repository. Expiring keys reduce what a stolen string is worth, but they do not replace account security, branch protection and a tight allow-list.

## Nothing to rotate is not nothing to fix

A public repository shows its mistakes as well as its design, and there were two in the past week.

On November 30 I cleared a backlog of 144 open dependency alerts, covering 90 distinct advisories, nine of them critical. The console moved to patched releases of Next.js and React, and `pnpm audit` now reports no known vulnerabilities.

On December 1 I fixed a mistake of my own. One internal service, the identity worker, was reachable on a public URL when it should only have been reachable through the API edge. It trusts headers that the edge sets to say who is calling, so anyone who knew an organization's id and an owner's user id could have forged those headers and created an API key with the owner's rights. The public URL is now switched off on stage and prod, and a test fails the build if any internal worker is ever made public again.

No expiring token would have caught that. The commit, the description of the flaw and the test are all in the public history, and I would rather they were read there than discovered some other way.

## If you take one thing from this

Another breach email will arrive eventually. Before it does:

1. **Take static secrets out of CI.** GitHub Actions supports OIDC, and AWS, GCP, Azure and Cloudflare can all trust it.
2. **Give every credential an expiry.** Minutes are better than days, and days are better than never.
3. **Commit references, not values.** If your repository became public tomorrow, nothing in it should need rotating.
4. **Scope what CI can become.** Bind OIDC trust to a specific repository, branch and environment, because a token minted inside a hijacked run is still a valid token.

BrokeCRM is free to use at [brokecrm.cloud](https://www.brokecrm.cloud). The [repository](https://github.com/vijayakrishnans/openproduct-crm) is there to fork, and the [workspace](https://openproduct.live/broke-crm/workspace) is there to watch.

I hope that when your own email arrives, the audit is as short as mine was.

---

Found a security issue in BrokeCRM? Please report it privately through GitHub's "Report a vulnerability" on the repository.
