Recurring work on the production server. See [Servers](https://github.com/CosmosTUe/Cosmos/wiki/Servers) for what runs where.

> Before changing anything on production: take a database dump or an Azure snapshot first, so you can go back.

## Ubuntu updates

- Security updates install automatically (unattended-upgrades). The server does **not** reboot by itself.
- Kernel patches are applied live by Canonical Livepatch (Ubuntu Pro). Still reboot now and then when `/var/run/reboot-required` exists during off-peak hours, preferably during the early morning or late night. The VM will automatically spin up everything that needs to go live for all services to be functional.
- Ubuntu 24.04 is supported until 2029 (2034 with Ubuntu Pro).

## Website and Common Room

- Python packages are updated through pull requests (`Pipfile.lock`). We never update directly on the server, since we can't run version control on our dependencies.
- **Django 4.2 has been out of support since April 2026**; the next step is Django 5.2 LTS.

## pretix

pretix runs on its own Python because pretix 2024.10 doesn't support Python 3.12. To upgrade:

1. Read the [pretix release notes](https://docs.pretix.eu/en/latest/development/changelog.html) for every version in between.
2. Take a dump of the pretix database and a copy of `/var/pretix/data`.
3. Install the new version into the pretix virtualenv, then run `python -m pretix migrate` and `python -m pretix rebuild` as the `pretix` user.
4. Restart `pretix-web` and `pretix-worker`, and check the shop and a test order.

Newer pretix versions support Python 3.12, so an upgrade can also move pretix onto the server's own Python.

## MediaWiki

MediaWiki 1.43 is a long-term support release (supported until December 2027). For a minor update (1.43.x):

1. Dump the wiki's database.
2. Unpack the new release over the existing folder (keep `LocalSettings.php`, `images/` and the custom logos).
3. Run `php maintenance/run.php update` in the wiki folder as `www-data`.

Do both wikis. Major upgrades need more care; read the MediaWiki upgrade notes first.

## Vaultwarden

Check the [Vaultwarden releases](https://github.com/dani-garcia/vaultwarden/releases) monthly. To update:

1. Back up the `vw_data` folder.
2. Change the version in `/opt/vaultwarden/docker-compose.yml`.
3. `cd /opt/vaultwarden && sudo docker compose pull && sudo docker compose up -d`

## Certificates

certbot renews all certificates automatically. To check: `sudo certbot certificates`. A new domain needs a certificate requested with the Cloudflare DNS plugin, like the existing ones.

## Staging data

Staging uses an anonymised copy of the production database (real names, email addresses, sessions and tokens removed). The web committee refreshes it with a script; ask them if staging needs fresh data.

## Restoring

- **Website database**: restore a dump with `pg_restore --clean --if-exists` into the `cosmos` database, then restart `gunicorn`.
- **Whole server**: restore from Azure Backup (daily) in the Azure portal.
