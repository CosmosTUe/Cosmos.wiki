How the Cosmos websites are hosted. For working on the code itself, see [Local Development Setup (Recommended)](https://github.com/CosmosTUe/Cosmos/wiki/Local-Development-Setup-(Recommended)).

> This wiki is public. Never put passwords, keys, tokens or other secrets here. Server access and secrets are handled by the web committee.

## Overview

Everything runs on Microsoft Azure (sponsorship subscription), region West Europe, Ubuntu 24.04 LTS.

| Server | Runs |
|---|---|
| **Cosmos-Prod** (production) | cosmostue.nl, commonroom.nl, pretix.cosmostue.nl (tickets), wiki.cosmostue.nl, boardwiki.cosmostue.nl, pass.cosmostue.nl (Vaultwarden) |
| **Cosmos-Staging-Next** (staging) | staging.cosmostue.nl, staging.commonroom.nl. See [STAGING.md](https://github.com/CosmosTUe/Cosmos/blob/staging/STAGING.md) |

DNS for cosmostue.nl and commonroom.nl is in Cloudflare (DNS only, no proxy).

## Production

| Service | How it runs |
|---|---|
| Website (this repo) | Django on Python 3.12, gunicorn (`gunicorn.service`) behind nginx. Code in `/opt/cosmos/Cosmos`, owned by the `cosmos` user. Settings from `/etc/secrets.json` (see `secrets.json.template`). Newsletter sending: `submit_newsletter.timer`. |
| Common Room ([CosmosTUe/Commonroom](https://github.com/CosmosTUe/Commonroom)) | Django on Python 3.12, `cr-website.service` behind nginx. |
| pretix | pretix 2024.10 on its own Python 3.10 (pretix 2024.10 doesn't support 3.12), in `/var/pretix/venv`. `pretix-web.service` and `pretix-worker.service`, plus a `runperiodic` cron job for the `pretix` user. Payments through Mollie. See [Pretix](https://github.com/CosmosTUe/Cosmos/wiki/Pretix). |
| Wikis | MediaWiki 1.43 (LTS) on PHP 8.3-FPM, in `/var/www/mediawiki-general` and `/var/www/mediawiki-board`. The board wiki requires a login for everything. |
| Vaultwarden | Docker Compose in `/opt/vaultwarden`. |
| Database | PostgreSQL 17, one database per service. |
| Cache | Redis 7. |
| Email | Everything sends through the Google Workspace SMTP relay as noreply@cosmostue.nl. The relay only accepts the server's IP address, so a new server must be added in the Google admin console before it can send mail. |
| Certificates | Let's Encrypt via certbot with Cloudflare DNS validation; renews automatically (`certbot.timer`). |
| Uploads | Website media lives on a separate data disk mounted at `/media`. |

## Deploys

Both repos use the same branches: feature branch → `staging` → `master`.

- **Push to `staging`**: GitHub Actions starts the staging VM if it's stopped and deploys. The staging VM stops itself when idle.
- **Merge to `master`**: GitHub Actions runs format, lint and test, then deploys to production over SSH. The deploy key can only run the deploy script, nothing else.
- Release PRs go from `staging` to `master`. After a release, `staging` is fast-forwarded to `master`.
- `pipenv sync` installs packages but never removes them. After removing a dependency, run `pipenv clean` on the servers.

## Backups

- Azure Backup takes a daily backup of the whole production VM, including the uploads disk (kept 30 days).
- Before a release that changes the database, take a dump of the website database on the server first.

## Access

The web committee has SSH access and Azure access. Ask them if you need something on a server. Access to secrets is limited to the people who maintain the servers.
