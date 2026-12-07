# Start a new client website

This guide takes a new client from "signed" to "live" on the GemsForge reusable website template. It is the checklist; the detailed runbooks it links to live in [GemsForge-LLC/tax-client-platform](https://github.com/GemsForge-LLC/tax-client-platform) and stay the source of truth for exact commands.

> [!IMPORTANT]
> **Code is shared; identity is data.** The website code holds no client's name, wording, photos or IDs. Each client gets their own Cloudflare Worker, D1 database and R2 bucket, and their identity is loaded as data. Never commit client content, resource IDs or secrets to any repository.

## At a glance

```mermaid
flowchart LR
  A["1. Pick the<br/>repository path"] --> B["2. Cloudflare<br/>resources"]
  B --> C["3. GitHub environment<br/>and secrets"]
  C --> D["4. Worker settings<br/>and Access"]
  D --> E["5. Client folder<br/>and branding"]
  E --> F["6. Rehearse<br/>and check"]
  F --> G["7. Seed, then<br/>go live"]
  G --> H["8. Hand off"]
```

| Step | Who | Needs approval | Main reference |
| --- | --- | --- | --- |
| 1. Pick the repository path | GemsForge | No | This guide |
| 2. Create Cloudflare resources | GemsForge, in the client's account | Yes (new resources, cost) | [Client content → Set up a new client](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/client-content.md#set-up-a-new-client) |
| 3. GitHub environment and secrets | GemsForge | Yes (Actions secrets) | [Deploying from GitHub Actions](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/github-actions-cloudflare.md) |
| 4. Worker settings, email, Turnstile, Access | GemsForge | Yes (credentials) | [Staging environment](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/staging.md) |
| 5. Client folder and branding | GemsForge with the client | No | [Client content](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/client-content.md) |
| 6. Rehearse and check | GemsForge | Yes (deploy) | `deploy-client.yml`, rehearsal mode |
| 7. Seed production, then go live | GemsForge | Yes (production data, deploy) | [Client content → Production order](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/client-content.md#production-order) |
| 8. Hand off to the owner | GemsForge with the client | No | [Admin guide](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/admin-guide.md) |

Keep a private client record (outside every repository) with the client's Cloudflare account, resource names, domain, Access policy and the dates each step was done.

## 1. Pick the repository path

| The new site is… | Do this | Why |
| --- | --- | --- |
| **Another practice on the same template** (the usual case) | **Don't create a repository.** Add the client as a GitHub environment in `GemsForge-LLC/tax-client-platform` and deploy it with **Deploy a client site** (`deploy-client.yml`). | One codebase serves every client, so fixes and features reach everyone through one release. A copied repository drifts and must be patched by hand. |
| **A new product or a different kind of site** that will have its own code | Create a repository from this template (below), then build or port the site there. | Every GemsForge repository needs the shared policy workflows, labels and release branches this template provides. |

### Create a repository from this template

Only for the second row above.

```sh
gh repo create GemsForge/<name> --private --template GemsForge/repo-template --clone
```

Then follow [After creating a repository](../README.md#after-creating-a-repository) in this repository's README, and also:

1. **Release branches.** Create `staging` from the default branch, make `staging` the default, keep `master` as production, and set the repository variable `ALLOWED_BASE_BRANCHES=staging,master`. See `standards/git-and-release.md` in [GemsForge/platform](https://github.com/GemsForge/platform).
2. **Agent rules and design contract.** Run the GemsForge/platform installer (`scripts/install.mjs`) to add the shared `AGENTS.md` block, `.github/agents/`, the Claude Code attribution settings and `design/DESIGN-BRIEF.md`. Then fill in the `AGENTS.md` project section (stack, commands, environments, release, rollback).
3. **Deploy workflows.** If the repository will deploy to Cloudflare Workers, don't copy workflows by hand. From a GemsForge/.github checkout run `scripts/install-callers.sh --cloudflare-site <checkout>`: it adds site checks, staging and production deploys (production behind two repository-variable gates) and smoke checks that call the shared workflows, so no Worker name, database or bucket ID is committed. Setup, gates and rollback: [Cloudflare site lifecycle](https://github.com/GemsForge/platform/blob/staging/standards/cloudflare-site-lifecycle.md).

## 2. Create the client's Cloudflare resources

Work in the **client's own Cloudflare account** when they have one (production lives in the client's account; staging lives in the GemsForge account). Confirm the account in the dashboard before every step.

1. **D1 database**, for example `<client>-db`. Note its name and ID.
2. **R2 bucket**, for example `<client>-media`. It holds photos, the logo and brand files.
3. **Worker name**, for example `<client>-site` (lowercase letters, numbers and hyphens only). The first deploy creates the Worker.
4. **API token** scoped to that one account with **Workers Scripts: Edit** and **D1: Edit**. R2 access is not needed by the deploy.
5. **Domain.** The client's domain should be a zone in the same account (apex and `www`). Routes and custom domains are managed in Cloudflare, not by the deploy.

All of these fit Cloudflare's free tiers for a small practice. Check current limits before promising $0 hosting to a larger client.

## 3. Add the client's GitHub environment

In `GemsForge-LLC/tax-client-platform` → **Settings → Environments**, create one environment per client, named `<client>-production` (for example `acme-production`). `deploy-client.yml` reads exactly these names:

| Name | Kind | Value |
| --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | Secret | The scoped token from step 2 |
| `CLOUDFLARE_ACCOUNT_ID` | Secret | The client's Cloudflare account ID |
| `CF_PRODUCTION_D1_DATABASE_ID` | Secret | The client's D1 database ID |
| `CF_PRODUCTION_WORKER_NAME` | Variable | The client's Worker name |
| `CF_PRODUCTION_D1_DATABASE_NAME` | Variable | The client's D1 database name |
| `CF_PRODUCTION_R2_BUCKET_NAME` | Variable | The client's R2 bucket (bound as `MEDIA`) |
| `PRODUCTION_ALLOWED_HOST` | Variable | The live host, without `https://` (the smoke check refuses any other host) |

Add a required reviewer to the environment if the GitHub plan allows it. Never paste a secret into a file, issue, PR, log or chat; enter it only in GitHub's or Cloudflare's protected fields.

> [!NOTE]
> The repository-wide `staging` and `production` environments, and the `CF_PRODUCTION_DEPLOY_ENABLED` / `CF_PRODUCTION_ASSETS_READY` gates, belong to the **automatic** release of the original client. A new client is deployed by hand through **Deploy a client site**, so it does not use those gates. Treat the approval to run that workflow in `live` mode as the gate.

## 4. Configure the Worker, email, spam protection and admin sign-in

These live on the client's Worker (**Workers & Pages → the Worker → Settings → Variables and Secrets**). Deploys keep them (`keep_vars: true`) and never upload secrets, so set them once in Cloudflare.

| Setting | Type | Purpose |
| --- | --- | --- |
| `SITE_NAME` | Variable | Site name used in pages and email |
| `FROM_EMAIL` | Variable | A verified sender address on the client's domain |
| `RESEND_API_KEY` | Secret | Sends contact alerts and confirmations through Resend; verify the client's sending domain first |
| `TURNSTILE_SITE_KEY` | Variable | Public key that shows the spam check on the contact and booking forms |
| `TURNSTILE_SECRET` | Secret | Lets the Worker verify Turnstile tokens; both keys must come from the same widget, which must allow the live hostname |
| `ACCESS_TEAM_DOMAIN` | Variable | The Cloudflare Zero Trust team domain |
| `ACCESS_AUD` | Variable | The Access application's Audience (AUD) tag |

**Admin sign-in.** Create a self-hosted Cloudflare Access application covering `<host>/admin` and `<host>/api/admin`, with a policy that allows only the owner's email (and yours while you set up). Public pages stay outside Access. Without `ACCESS_TEAM_DOMAIN` and `ACCESS_AUD`, the admin API returns `503 admin_not_setup`. The staging page shows the exact settings used for the first client: [Admin protection with Cloudflare Access](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/staging.md#admin-protection-with-cloudflare-access).

## 5. Prepare the client's content and branding

### Client folder

Create a folder **outside every repository** (for example `~/Clients/<client>/client-seed/<client>/`) by copying an existing client folder, then replace its contents:

- `settings.json` – business facts (name, tagline, phone, email, search title and description). Only keys the admin Settings page knows; the seed stops on any other key.
- `content.json` – the full Site text document, in the shape of `worker/content-defaults.ts`. The easiest way to get one is to fill in Site text in an admin and copy the published document out.
- `site/` – optional brand files with these exact names: `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`, `img/share-card.jpg`.

Collect the wording and assets through the GemsForge client intake form, and get the client's sign-off on the wording before it goes live. Full field list: [Client content](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/client-content.md#prepare-a-client-folder).

### Branding

A client site carries **the client's identity, never GemsForge branding**.

| Layer | Where it lives | Who changes it |
| --- | --- | --- |
| Colour theme | Admin → Settings → Website colors: `espresso`, `ivory` or `onyx` (`shared/theme.ts`, CSS under `[data-theme]`) | The owner, any time |
| Logo, headshot, photos, browser-tab icon | Admin → Images, stored in the client's R2 bucket | The owner, any time |
| Favicons, app icons, share image | `site/` in the client folder, uploaded by the seed | GemsForge, through the seed |
| Search title, description, share tags | Settings, rendered on the server by `worker/site.ts` | The owner, any time |
| Design tokens | `design/tokens.css`, generated from `@gemsforge/tokens` in [GemsForge/ui](https://github.com/GemsForge/ui) | GemsForge, through a PR |

Use semantic tokens (`--surface`, `--ink`, `--accent` and so on), never raw hex values. A client theme maps those tokens; it never redefines the GemsForge brand layer.

> [!NOTE]
> **Pick one of the existing client themes.** The three client themes (`espresso`, `ivory`, `onyx`) are defined in `@gemsforge/tokens` (GemsForge/ui, `packages/tokens`), and tax-client-platform keeps a generated copy in `design/tokens.css` (`scripts/sync-design-tokens.ts`). A client that needs its own colours is a design-system change: add the theme in GemsForge/ui through a story, re-sync the copy in tax-client-platform, and release it to every client. See tax-client-platform `docs/architecture/design-tokens.md` → *Adding a client theme*.

## 6. Rehearse and check

The repository's `staging` environment is the shared staging site for template changes (its host is the `STAGING_ALLOWED_HOST` variable). Don't load a new client's content into it. Rehearse the client's own deployment instead:

1. Run **Actions → Deploy a client site → Run workflow**, choose the client's environment and mode **`backup`**. This only reads: it exports the database and lists pending migrations as a workflow artifact. Use it to confirm the credentials and resource names are right.
2. Apply the migrations and seed the client's database (step 7.1 below, dry run first). This changes only the client's new database and bucket; nothing is public until the Worker is deployed and the domain points at it.
3. Run the same workflow in mode **`rehearsal`**. It copies the database into `<worker>-rehearsal` with an empty bucket, deploys there on a `workers.dev` address, and leaves the live Worker, database and bucket alone. Check the public pages there.
4. Delete the `<worker>-rehearsal` Worker, database and bucket when you're done, so they don't linger in the client's account.

Before any release, also confirm the template itself is green on the shared staging site: [Release flow](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/deployment/release-flow.md).

## 7. Seed production, then go live

Order matters: **seed first, deploy second**, so the first page anyone sees already shows the client's own wording.

1. **Seed.** From a terminal logged in to the client's Cloudflare account, render the config, dry-run, read it, then run for real:

   ```sh
   CF_PRODUCTION_WORKER_NAME=<worker> CF_PRODUCTION_D1_DATABASE_NAME=<db name> \
   CF_PRODUCTION_D1_DATABASE_ID=<db id> CF_PRODUCTION_R2_BUCKET_NAME=<bucket> \
   node scripts/render-production-wrangler.ts production

   CLOUDFLARE_ACCOUNT_ID=<client account id> node scripts/seed-client.ts <client folder> \
     --config .wrangler.production.generated.jsonc --bucket <bucket> --dry-run
   ```

   Remove `--dry-run` to apply. The seed uploads brand files, upserts settings and publishes Site text only if it changed. It never deletes drafts and is safe to run twice.

   **Brand-new database?** The seed writes into tables the migrations create, so apply them first with the same generated config:

   ```sh
   npx wrangler d1 migrations apply <db name> --remote --config .wrangler.production.generated.jsonc
   ```

   Don't deploy before seeding to get the migrations: the production smoke check fails while the site still serves template defaults.
2. **Deploy.** Run **Deploy a client site** in mode **`live`**. It backs up the database, runs the tests, applies pending migrations, deploys the Worker and smoke-checks `https://<PRODUCTION_ALLOWED_HOST>`. The production smoke check fails if the site shows template placeholders instead of the client's content.
3. **Upload images.** Sign in to Admin → Images and add the headshot, photos, logo and tab icon, each with a description.
4. **Check.** Compare the homepage, tab title and icon, `/robots.txt`, `/sitemap.xml` and a link preview with the client's approved content. Send one contact-form test with a controlled address and sample data.
5. **Cut over the domain.** Point the client's apex and `www` at the Worker in Cloudflare. This is a separate, approved step and is not part of deploying.

Later releases reach this client the same way: merge to `staging`, release to `master`, then run **Deploy a client site** in `live` mode for each client environment.

## 8. Hand off to the owner

1. Add the owner's email to the Access policy, and remove your own if it was only for setup.
2. Walk them through **Settings**, **Images**, **Site text** (show **Preview** and **Restore**), **Emails** and **Messages**. Leave the Tips widget on for the first weeks.
3. Give them the [admin guide](https://github.com/GemsForge-LLC/tax-client-platform/blob/staging/docs/admin-guide.md) content in the client's own handoff packet, without GemsForge-internal links.
4. Record the go-live date, Access members and any open items in the client record.

## If something goes wrong

- **Bad release:** in Cloudflare, open the client's Worker → **Deployments** and roll back to the last good version. Rollback does **not** undo D1 migrations, so fix forward with a new migration.
- **Bad data:** the `live` and `backup` modes save a database export as a workflow artifact for 90 days. Restoring it is a destructive, approval-only step.
- **Leaked secret:** rotate it in Cloudflare (Turnstile, Resend, API token) and update the Worker or GitHub environment straight away.

## Before you call it done

- [ ] No client name, phone, email, address, photo or resource ID was added to any repository, test or fixture.
- [ ] The client's Worker, D1 and R2 are in the confirmed account, and nothing points at another client's resources.
- [ ] Access allows only the intended emails; Turnstile and email work on the live host.
- [ ] The `live` run's smoke check passed, and the page matches the client's approved wording.
- [ ] The domain cutover was approved and done, and the client record is up to date.
