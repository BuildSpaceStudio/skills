---
name: buildspace-cli
description: Reference for the BuildSpace CLI. Use when deploying or promoting apps, managing environment variables, domains, billing, login page branding, or the dev preview, reading app analytics and reports, authenticating with BuildSpace, initializing new projects from the command line, or starting and managing services-first projects (local development with a managed database and storage).
---

# BuildSpace CLI

Command-line interface for managing BuildSpace apps — authentication, deployment, environment variables, domains, billing, login branding, and app analytics.

## Authentication

A stored credential is required for every API command (`app`, `deploy`, `env`, ...). Three methods:

### Browser login (recommended)

```bash
buildspace auth login
```

Opens a browser for PKCE-based authentication, runs a local callback server, and stores the session automatically.

### Manual PAT

```bash
buildspace auth set
```

Prompts for a personal access token to store locally.

### Environment token (agents, CI)

```bash
BUILDSPACE_TOKEN=bs_pat_... buildspace whoami --json   # verify auth, no local state needed
```

`BUILDSPACE_TOKEN` takes priority over the saved config file.

### Other auth commands

```bash
buildspace whoami [--json]        # Show the authenticated identity (alias: auth status)
buildspace auth show              # Display the current stored token
buildspace auth clear             # Remove the stored credential
buildspace auth setup-git         # Let plain `git push`/`git pull` use your token in an existing clone
```

## Diagnose and update

```bash
buildspace doctor [--json]            # version, install method, auth, API reachability, git remote; exits 1 on failure
buildspace update [--check] [--json]  # self-update (auto-detects npm/pnpm/bun); --check only reports
```

If a command fails with `CLI_OUTDATED` (HTTP 426), run `buildspace update` and retry.

## Init

Clone a BuildSpace app repo by slug, configure git so plain `git push` works, and pull `.env.local`:

```bash
buildspace init <slug>
```

Only hosted projects have a repository to clone. For a services-first project (no hosting yet), `init` fails with guidance — use `buildspace env pull --app <slug> --env dev` to connect existing local code, or `buildspace app hosting enable` to prepare the managed repository.

## Services-first projects

Two ways to start the same kind of project. The **default** (`buildspace app create --name "My App"`) provisions everything automatically — managed git repo, hosting, database, and storage. **Services-first** starts a project for code the creator already runs locally, with no repo or hosting at creation:

```bash
buildspace app create --name "Inventory" --services --database          # + --storage for private storage
buildspace env pull --app inventory --env dev                           # credentials into the existing local folder
```

- Selected services finish in a short provisioning session; the create command prints them. `--database` → `BUILDSPACE_DB_URL` / `BUILDSPACE_DB_TOKEN` (use with `@libsql/client`); `--storage` → uploads/downloads through the BuildSpace server SDK with `BUILDSPACE_SECRET_KEY`.
- Add either service to an existing project later: `buildspace app database provision` / `buildspace app storage provision` (default env dev; `--env prod` for production). Both are idempotent.
- Keep `.env.local` out of Git.

### Add hosting (two-step)

`buildspace app hosting enable --app <slug> --env dev` on a services project prepares an **empty managed repository** and prints the exact push commands instead of enabling hosting:

```bash
buildspace app hosting enable --app inventory --env dev
# Prepared an empty managed repository for inventory.
#   git remote add buildspace https://api.buildspace.studio/inventory.git
#   git push buildspace HEAD:refs/heads/buildspace/dev
```

After the creator pushes their code, the **same command run again** enables hosting and deploys the pushed commit. Existing development database and storage keep working throughout; production resources are configured separately.

## Ship to dev

`buildspace deploy` is read-only (status/history/logs) — it does not ship code. Push, then sync the hosted dev workspace so the running preview actually picks up the change:

```bash
git push                # ships your commit to the tracked dev branch
buildspace agent reset  # pulls it into the running dev preview
```

**Both steps matter.** The hosted dev workspace keeps a writable, volume-backed git checkout so edits made directly in the browser survive restarts — which means a `git push` alone updates the repo but not what's currently running. `buildspace agent reset` discards any uncommitted changes in the live workspace and resets its checkout to the latest commit on the tracked branch. If you're not sure whether the workspace has in-browser changes worth keeping, check first:

```bash
buildspace agent inspect   # shows clean/dirty + changed files
buildspace agent accept    # commits the workspace's changes back to git instead of discarding them
```

The app slug is auto-detected from the git remote origin (format: `<gitBaseUrl>/<slug>.git`). Override with `--app <slug>`.

If the push is rejected, the remote dev branch has commits you don't have (often from `buildspace agent accept`) — run `git fetch origin <branch> && git rebase origin/<branch>` and push again.

### Deployment status and logs

```bash
buildspace deploy status                       # View deployment status for dev/prod
buildspace deploy logs --env dev --latest       # View latest dev deployment logs
```

All dev work happens in the **dev** environment. Production only changes via `buildspace promote` (below).

## Ship to production

Dev is where you iterate; nothing reaches production until you promote. Roll out whatever is on the dev branch right now:

```bash
buildspace promote --latest --yes --watch
```

- `--latest` promotes the current dev branch head (no deployment id needed). Alternatively pass `--deployment <id>` from `buildspace deploy history --env dev`.
- `--yes` skips the interactive `PROMOTE` confirmation — **required in non-interactive/agent sessions** (without it the run exits 3; see Confirmations).
- `--watch` follows the rollout to a terminal state, prints the production URL on success, and exits non-zero if the rollout fails. It stops watching after 10 minutes by default (`--timeout <minutes>`, max 60) and exits `2`: the rollout keeps going, so check `buildspace deploy status --env prod` instead of promoting again.

After a successful rollout, verify the app responds (the starter guarantees `GET /api/health`):

```bash
buildspace deploy status --env prod   # shows the prod URL and status
```

If the rollout fails, inspect it with `buildspace deploy logs --env prod --latest`.

### Database migrations on promote

Every promote runs the `preDeployCommand` from `railway.json` (the starter's is `bun run db:migrate`) against the production database **before** the new release starts. If it fails, the new release never starts and the previous one keeps serving. `promote --watch` and `deploy status --env prod` print the result:

```
Migrations: ran before start (`bun run db:migrate`)
```

- `Migrations: FAILED` — exit code 1. The output includes the last log lines and a `Fix:` line. Reproduce locally (`bun run db:migrate`), fix the migration (never edit an already-applied migration — add a new one with `bun db:generate`), commit, push, promote again.
- `Migrations: NOT RUN (no pre-deploy command)` — the rollout succeeded but the database wasn't migrated. Add `"preDeployCommand": ["bun run db:migrate"]` under `deploy` in `railway.json`, then promote again.
- `Migrations: could not be confirmed` — check `buildspace deploy logs --env prod --latest` before assuming the schema is current.

With `--json`, the same report is under `migrations` (`status`: `passed` | `failed` | `not_configured` | `unknown`).

## Build configuration (`railway.json`)

How the app builds and runs is controlled by the `railway.json` at the repo root — not by any platform setting. The starter uses Railway's `RAILPACK` builder (zero-config for Bun + Next.js), a `preDeployCommand` that runs Drizzle migrations, and a `/api/health` healthcheck. Keep Railpack unless you need system packages.

### System packages → use a Dockerfile

Switch to a Dockerfile only when the app needs OS-level packages Railpack can't install (`ffmpeg`, Chromium/Playwright, ImageMagick, fonts):

1. Rename the starter's `Dockerfile.example` to `Dockerfile` and add packages in the runtime stage.
2. Point `railway.json` at it:

```json
"build": { "builder": "DOCKERFILE" }
```

The `deploy` block is builder-independent — migrations, start command, and healthcheck keep working. Two gotchas when moving off Railpack:

- `NEXT_PUBLIC_*` vars are inlined at **build** time — pass them as Docker build args (`ARG` in the Dockerfile).
- Server secrets are runtime-only — build with `SKIP_ENV_VALIDATION=1` (the starter's `lib/env.ts` honors it) so `next build` doesn't fail validating them.

Full reference: `https://docs.buildspace.studio/docs/hosting/build-config`.

## App management

```bash
buildspace app list [--json]                  # your apps, active one marked
buildspace app create --name "My App" --json  # hosted default; returns slug, environments, keys, provisioningSession
buildspace app create --name "My App" --services --database --storage   # services-first project
buildspace app use <slug>                     # set the default app
buildspace app status [--json]                # hosting, dev preview sleep state, Terms & Privacy checklist (`legal`)
buildspace app hosting <status|enable|disable> [--env dev|prod]
buildspace app database provision [--env dev|prod]   # add the managed Turso database for an environment
buildspace app storage provision [--env dev|prod]   # add the private storage bucket for an environment
buildspace app delete <slug> --yes   # or --confirm <slug>; prompts without it
```

### Dev preview sleep and wake

The hosted dev preview sleeps when idle (`app status` shows it). Wake it before relying on the preview URL:

```bash
buildspace app wake [--no-wait] [--json]   # blocks until reachable unless --no-wait
buildspace app sleep [--json]              # sleep now instead of waiting to idle out
```

### Billing

```bash
buildspace app billing status [--env dev|prod] [--json]
buildspace app billing enable --env dev                   # requires Stripe Connect first (Studio Settings)
buildspace app billing accounts [--json]                  # your organization's Stripe accounts and the apps using each
buildspace app billing enable --env prod --stripe-account "Second business"   # choose the account (admins; name or acct_...)
buildspace app billing overview [--json]                  # Stripe connection, readiness checklist, counts, recent activity
buildspace app billing products [--all] [--env dev|prod]  # products with their prices and ids
buildspace app billing products create --name "Pro" --amount 9.99 --interval month [--lookup-key pro-monthly]
buildspace app billing products create --name "Credits" --amount-cents 500 --type one_time
buildspace app billing products update <id|name> --name "Pro Plus" --description "..."   # or --clear-description
buildspace app billing products archive <id|name>         # remove: archives the product and deactivates its prices
buildspace app billing prices [--all]                     # flat price list
buildspace app billing prices create --product <id|name> --amount 290 --interval year   # add another price
buildspace app billing prices replace <priceId> --amount 39                             # change a price (see below)
buildspace app billing prices deactivate <priceId>        # or: activate, remove
buildspace app billing sync                               # copy dev products/prices into prod (no --env; prod billing must be enabled first)
buildspace app billing promos [--all]                     # this app's promotion codes (CLI >= 0.21.0)
buildspace app billing promos create --code LAUNCH20 --percent-off 20 --max-redemptions 100 --expires 2026-12-31
buildspace app billing promos create --code SAVE5 --amount-off 5 --duration repeating --months 3 --products Pro
buildspace app billing promos deactivate LAUNCH20         # or: activate, remove
```

`products create` makes the product and its first price together. `--amount` is in major units (`9.99`); use `--amount-cents` for zero-decimal currencies like JPY. Recurring products need `--interval day|week|month|year`. Set `--lookup-key` so app code can start checkout with `createCheckout({ lookupKey })` instead of hardcoding a price id. All catalog commands accept `--app <slug>`, `--env dev|prod` (default dev) and `--json`.

**Which Stripe account:** apps use the organization's default account unless `enable --stripe-account` names another. An environment that already has products, customers or payments can't switch. As an agent, don't pick an account yourself when there is more than one: ask which business the app should be paid into.

**Sync needs prod billing on:** `sync` only promotes the dev catalog to production, so it fails until live Stripe is connected and `buildspace app billing enable --env prod` has run. You don't need it to use or verify the dev catalog (`products --json`).

**Updating and removing:** products can be renamed or re-described in place. Stripe prices are immutable, so `prices replace` creates a new price that inherits everything you don't override (including the lookup key, which moves to the new price) and deactivates the old one; existing subscribers stay on the old price. Stripe doesn't allow deleting products or prices that have been used, so "remove" means archive/deactivate. Archived products can't get new prices; create a new product instead.

**Promotion codes:** `buildspace app billing promos --help` lists every option with examples (CLI >= 0.21.1; earlier versions printed the generic `app` help). `promos create` makes a Stripe coupon plus the code customers type (uppercased). Pass exactly one of `--percent-off`, `--amount-off`, or `--amount-off-cents`. `--duration once|repeating|forever` controls how many subscription invoices get the discount (default `once`; `repeating` needs `--months`). Limit use with `--max-redemptions`, `--expires <YYYY-MM-DD>`, `--first-time-only`. Codes apply to the app's current products unless you pass `--products <id|name,...>`, so products added later need a new code. Codes are per environment and `sync` doesn't copy them. Stripe codes can't be deleted, only deactivated.

**Prod promo codes discount real payments.** Creating one with `--env prod` asks for confirmation; non-interactive sessions (agents, `--json`) exit 3 unless `--yes` is passed. As an agent, show the user the code, discount, limits, and any `!` warnings the CLI prints (100% off, no limits, `forever`), and get their go-ahead before adding `--yes`. The app still has to opt in at checkout (`allowPromotionCodes` or `promotionCode`; see the buildspace-sdk skill).

**Set up billing end to end (agents):**

1. `buildspace app billing overview --json` — confirm `stripe.test` is connected (the creator connects Stripe in Studio Settings; the CLI cannot do that step).
2. `buildspace app billing enable --env dev` if `environments[].enabled` is false.
3. `buildspace app billing products create ... --json` for each plan, then `buildspace app billing products --json` to verify. Fix mistakes with `products update` / `prices replace` rather than recreating.
4. When ready for production: connect live Stripe, `buildspace app billing enable --env prod`, then `buildspace app billing sync`. Check `readiness.checks` in `overview --json` for anything still missing.

### Login branding

Customize the hosted login page for an app. Edits go to a **draft**; nothing is live until `publish`. Every command accepts `--app <slug>` and `--json`.

```bash
buildspace app branding show                       # draft vs published, and the live login URLs
buildspace app branding set --primary-color "#FF5A48" --headline "Welcome back" \
  --subheadline "Sign in to continue" --button-label "Email me a code" \
  --bullet "Fast" --bullet "Private" --heading-font "Fraunces" --style-preset clean --radius md
buildspace app branding set --clear primary-color,bullets   # back to defaults for those fields
buildspace app branding logo set ./logo.png                 # or an https:// URL; `logo remove`
buildspace app branding favicon set ./favicon.png           # png, svg, or ico
buildspace app branding design import ./design.md           # store design.md, extract suggestions
buildspace app branding design apply                        # apply the suggestions to the draft
buildspace app branding preview                             # 1-hour link that renders the DRAFT on the real login page
buildspace app branding publish --yes                       # make the draft live
buildspace app branding reset --yes                         # back to Buildspace defaults (draft and published)
```

- **Fields:** `--title --headline --subheadline --button-label --legal-addon`, colors `--primary-color --background-color --surface-color --text-color` (`#RRGGBB`), `--heading-font --body-font` (from a supported list; the error names the valid ones), `--style-preset buildspace|clean|minimal`, `--radius none|sm|md|lg`, up to 3 `--bullet` (max 40 chars), `--terms-url --privacy-url --terms-version` (https only).
- **Images:** logo up to 512 KB (png, jpg, webp, svg), favicon up to 128 KB (png, svg, ico). An uploaded file wins over a pasted URL.
- **Preview before publishing:** run `preview`, open the sign-in or sign-up link, and check it. The link is unlisted, expires after an hour, and only works for that app. The sign-up page shows "closed" when the dev environment's sign-up mode is closed.
- `design import` uses AI to extract suggestions from a design doc. It never changes the draft until `design apply`.
- `set` on a fresh draft starts from the published values, so changing one field doesn't blank the rest.
- Branding applies to the whole project, not per environment.

### Analytics and reports

Read-only; each command accepts `--app <slug>` and `--json`. When the creator asks "how is my app doing?" or "what happened this week?", start with `status` (all apps) or `app activity` (one app) and relay the brief as-is — it is already short and ordered by importance:

```bash
buildspace status [--since 7d] [--env prod]     # per app: visitors, new users, uptime, alerts, then latest prod/dev deploy
buildspace app activity [--since 7d]            # ~10-line brief: traffic, users, events, deploys, uptime, highlights
buildspace app report --brief                   # same brief as `app activity`
buildspace app insights [--days 30] [--env prod] # event totals, unique people (signed-in + anonymous), top events
buildspace app emails [--days 30] [--limit 10]  # sent, delivery/open/click rates, recent sends
buildspace app users                            # users and last logins
buildspace app report [--days 30] --json        # activity + insights + emails + users + billing in one snapshot
```

`--days` is 1–365 (`--since 7d|2w` also works for `status`/`activity`, which default to 7 days; the others default to 30). Every number in `activity` is compared with the same-length period before it (`changePct`, `null` when the previous period was 0). `highlights` lists what matters first: production down, failed deploys nobody fixed, then growth and top referrers. In `report`, each section is `{ data }` or `{ error }`, so one failing section doesn't hide the rest. `--env prod|dev|all` (on `status`, `activity`, `insights`, `report`) limits traffic and event numbers to one environment; the default `all` includes dev testing, so use `--env prod` for "real" usage. Visitor counts exclude bots (`traffic.botPageViews` shows how many were filtered). A deploy line or highlight saying "needs BuildSpace support" is a platform-side failure — tell the creator to contact support instead of retrying. For deploy logs use `buildspace deploy status|history|logs`.

## Environment variables

Manage env vars for your app's dev and prod environments. Requires authentication.

### List

```bash
buildspace env list [--env dev|prod]
```

Shows all active env vars for the target environment with masked values. System-managed keys (`BUILDSPACE_*`) are listed separately from custom variables. System-managed vars include SDK keys (`BUILDSPACE_SECRET_KEY`) and database credentials (`BUILDSPACE_DB_URL`, `BUILDSPACE_DB_TOKEN`) — these are auto-injected and cannot be modified via the CLI.

### Set

```bash
buildspace env set KEY=VALUE [--env dev|prod] [--secret | --no-secret] [--overwrite]
```

Creates or updates a custom env var. If the key already exists, the CLI prompts before replacing it; pass `--overwrite` to skip the prompt (required when not a TTY, e.g. agents/CI). Key is auto-uppercased. `NEXT_PUBLIC_*` keys default to non-secret. The `BUILDSPACE_*` prefix is reserved and will be rejected.

### Unset

```bash
buildspace env unset KEY [--env dev|prod]
```

Removes a custom env var. System-managed vars cannot be removed.

### Pull

```bash
buildspace env pull [--env dev|prod] [--output .env.local]
```

Writes non-secret variables with their real values, plus the managed database credentials `BUILDSPACE_DB_URL` and `BUILDSPACE_DB_TOKEN`, to `.env.local` (or the `--output` path). Secret variables are not written — fill those in by hand.

## Custom domains

`buildspace domains` points a domain the creator owns at an app environment. Buildspace attaches it to the runtime service and returns the DNS records the creator must create at their **own** DNS provider — Buildspace never touches their registrar.

```bash
buildspace domains add app.theirbrand.com                 # prod (default)
buildspace domains add dev.theirbrand.com --env dev
buildspace domains verify app.theirbrand.com              # re-check DNS + certificate
buildspace domains list --json                            # both envs, status + pending records
buildspace domains remove app.theirbrand.com
```

`add` prints a `CNAME` (traffic) and a `TXT` (verification) record. Nothing is live until both resolve; until then the app keeps serving on `<slug>.apps.buildspace.studio`, which stays as a fallback afterward. Re-run `verify` until status is `active` — DNS propagation can take minutes to hours, so do not loop tightly.

Apex domains (`theirbrand.com`) cannot take a plain `CNAME`; the creator needs their provider's ALIAS/ANAME/CNAME-flattening record, or should use a subdomain and redirect the apex.

Login redirects to the domain are allowed by default so the OAuth callback works there; toggle with `buildspace domains auth <domain> on|off`. The app sets its own first-party session cookie on that domain (`Secure`, `HttpOnly`, `SameSite=Lax`).

Full reference: `https://docs.buildspace.studio/docs/hosting/custom-domains`.

## Standalone databases

`buildspace db` manages SQLite databases owned by your organization rather than by a project — useful for scratch data, prototypes, or data shared across projects. They are separate from the per-environment database each project already gets.

```bash
buildspace db list                                  # list databases + quota usage
buildspace db create "Scratch data"                 # prints the connection URL + token ONCE
buildspace db show scratch-data                     # usage + token inventory
buildspace db delete scratch-data --yes             # destroys the database and its data
```

Run SQL server-side (read-only unless `--write` is passed):

```bash
buildspace db shell scratch-data --sql "select count(*) from users"
buildspace db shell scratch-data --write --sql "delete from sessions"
cat migration.sql | buildspace db shell scratch-data --write
```

Tokens are per-database; mint one per consumer so you can revoke narrowly:

```bash
buildspace db token create scratch-data --label analytics --read-only
buildspace db token revoke scratch-data <tokenId>
```

Every subcommand accepts the database slug or its UUID, and supports `--json`. Connect from code with `@libsql/client` using the printed URL plus the token in an env var — never hardcode the token.

Full reference: `https://docs.buildspace.studio/docs/database/standalone-databases`.

## Standalone storage buckets

`buildspace storage` manages S3-compatible (Cloudflare R2) buckets owned by your organization rather than by a project — for client uploads, assets, backups, or files several apps share. Buckets are private unless created with `--public`.

```bash
buildspace storage list                                   # buckets + quota usage
buildspace storage create "Client uploads"                # private by default; --public to opt in
buildspace storage show client-uploads                    # endpoint, usage, access keys (no secrets); --refresh recounts usage
buildspace storage public client-uploads on --yes         # anonymous reads; `off` to make private again
buildspace storage delete client-uploads --yes            # removes every file and revokes all keys
```

Move files:

```bash
buildspace storage upload client-uploads ./a.pdf invoices/a.pdf
buildspace storage ls client-uploads invoices/
buildspace storage download client-uploads invoices/a.pdf
buildspace storage rm client-uploads invoices/a.pdf --yes
```

Access keys are bucket-scoped S3 credentials (max 3 active per bucket); the secret prints ONCE. Keys are read/write unless `--read-only` (list + download only, no upload/overwrite/delete) — give consumers that only read a read-only key:

```bash
buildspace storage keys create client-uploads --label prod-app
buildspace storage keys create client-uploads --read-only --label cdn-sync
buildspace storage keys revoke client-uploads <keyId> --yes
```

Usage (size/file count) is recounted periodically, not on every write; `buildspace storage show <bucket> --refresh` recounts it now.

Every subcommand accepts the bucket slug or its UUID, and supports `--json`. Connect from code with `@aws-sdk/client-s3` (`region: "auto"`, the printed endpoint) with the keys in env vars — never hardcode the secret.

Full reference: `https://docs.buildspace.studio/docs/storage/standalone-buckets`.

## Pages

`buildspace pages` publishes an HTML file, or a folder with an `index.html`, to a hosted URL under your organization's handle. No project or deploy needed. Files are served as uploaded, so run any build first and publish its output.

```bash
buildspace pages publish index.html                              # first run prompts you to claim a handle
buildspace pages publish report.html --visibility login --open   # public | login | org | private (new pages: private; existing pages keep theirs)
buildspace pages publish ./dist --slug mashup --visibility public   # a built site; add --spa for client-side routing
buildspace pages publish notes.html --visibility private --password my-agent-pw  # optional password (non-public only)
```

Publishing is idempotent by content — republishing unchanged bytes reports `already published (vN)` instead of creating a new version, so it's safe from CI or a watch script. A publish is blocked if a file appears to contain a credential (`--allow-secrets` overrides).

**Editing a page somebody else may have changed:** pull first, then publish from the same path.

```bash
buildspace pages pull my-report                            # my-report.html, or ./my-report/ for a folder
buildspace pages publish my-report.html --slug my-report
```

If someone published since, the publish fails with `VERSION_CONFLICT` and says who and when. Pull their version and reapply your change. **Never add `--force` on your own**: it replaces a teammate's work, so ask the user first.

**Folders on `pages.buildspace.studio`:** build with relative paths (Vite: `base: "./"`), and make the page public. Other visibilities only work for a folder on a custom domain with a password. `localStorage` and cookies are blocked there, and work on a custom domain. Limits: 500 files, 5 MB per HTML file, 10 MB per other file, 50 MB in total.

```bash
buildspace pages list                        # your pages, visibility, version, size, views, quota
buildspace pages open my-report              # open the hosted URL in a browser
buildspace pages versions my-report          # every immutable version
buildspace pages rollback my-report --version 2   # pointer flip, not a rewrite
buildspace pages visibility my-report public
buildspace pages password my-report my-agent-pw   # set a view password (private, org, or login pages)
buildspace pages password my-report --clear       # remove the view password
buildspace pages analytics my-report --days 7     # views, unique visitors, access methods, devices, referrers
buildspace pages delete my-report --yes
buildspace pages handle [<handle>]           # show or claim your creator handle
buildspace pages domains list                # page domains, status, DNS records
buildspace pages domains add '*.sites.example.com'            # every page at <slug>.sites.example.com
buildspace pages domains add launch.example.com --page launch # one page on one domain
buildspace pages domains verify '*.sites.example.com' --wait
buildspace pages domains indexing '*.sites.example.com' on    # let search engines list public pages (default: off)
buildspace pages domains remove '*.sites.example.com' --yes
```

Non-public pages with a password can be fetched without a BuildSpace login via the `X-Page-Password: <password>` header, `Authorization: Bearer <password>`, `?password=<password>`, or the browser password prompt. Passwords do not apply to `public` pages.

Custom domains are turned on per organization. On one, public pages open, pages with a password ask for it, and everything else is a 404. Links between pages can use `/<handle>/<slug>` or a relative `<slug>`; both work on either address.

**Broken links:** `publish` warns about links to pages or files that don't exist (`brokenLinks` in `--json`). `pages analytics <slug>` lists the ones visitors hit on the live version (`linkIssues` in `--json`). Fix these and publish again.

Every subcommand supports `--json`. Full reference: `https://docs.buildspace.studio/docs/cli/pages`.

## Config

Set the API base URL and git base URL:

```bash
buildspace config
```

## Confirmations (agents: read this)

Destructive or live-impacting commands ask before they act: `app delete`, `app unpublish`, `app hosting disable`, `app branding publish|reset`, `app billing promos create --env prod`, `promote`, `agent reset`, `env set` (when the key already exists), `env unset`, `domains remove`, `db delete`, `db token revoke`, `pages delete`, `pages domains remove`.

- **Interactive terminal:** the CLI prompts the person (`[y/N]`, or type the name for irreversible deletes/promotes).
- **You (non-interactive):** with no TTY, or with `--json`, the command does nothing and exits **3** with `Confirmation required: ...` (with `--json`, `{"error": ..., "code": "CONFIRMATION_REQUIRED"}` on stderr). Exit 3 means "needs a human decision", not "failed". `--json` never counts as consent.
- **`--yes` (`-y`) is the only way to proceed.** `env set` also accepts `--overwrite`; `app delete` also accepts `--confirm <slug>`.

When to pass `--yes` yourself:

- **Do:** the user explicitly asked for exactly this action in the current conversation (e.g. "delete the scratch-data database", "promote to prod", "replace that key").
- **Don't:** you inferred the action, it is a side effect of another task, or it targets prod or deletes data the user didn't name. Stop, say what the command will do, ask, and re-run with `--yes` only after they confirm.

## App resolution

When run inside a BuildSpace app directory (cloned via `buildspace init`), the app slug is read automatically from the git remote. Override with `--app <slug>`.

## Common workflows

### First-time setup for an existing app

```bash
buildspace auth login
buildspace env pull --env dev
# Edit .env.local to fill in any secret values
# Database env vars (BUILDSPACE_DB_URL, BUILDSPACE_DB_TOKEN) are pulled automatically
npm install && npm run dev
# or: pnpm install && pnpm dev | bun install && bun dev
```

### Deploy after making changes

```bash
npm run build                    # or pnpm run build / bun run build — verify the build passes first
git add . && git commit -m "feat: ..."
git push                         # ships the commit to the tracked dev branch
buildspace agent reset --yes     # sync it into the running dev preview (--yes for non-interactive)
```

### Ship to production

```bash
buildspace promote --latest --yes --watch    # roll out the current dev branch and follow it
buildspace deploy status --env prod          # confirm prod is live and grab the URL
```

### Add a new env var

```bash
buildspace env set MY_API_KEY=sk-123 --env dev --secret
buildspace env set NEXT_PUBLIC_SITE_URL=https://myapp.com --env prod
# Replace an existing value non-interactively
buildspace env set MY_API_KEY=sk-456 --env dev --overwrite
```

## Additional resources

For latest upstream docs, fetch: `https://docs.buildspace.studio/llms-full.txt`
