# Maintenance and backups

Running a CA is mostly hands-off, especially with automatic renewal. This page covers the
few things worth understanding, and the one thing you must not skip: backups.

## Back this up

Everything SuperSimpleCA needs lives in one place:

- **Docker:** the `/data` volume (for example the `ssca_data` volume).
- **Bare metal:** your SuperSimpleCA directory, which holds `ca/`, `certs/`, `crl/`, `db/`,
  and `configs/`, plus `webca/config.yaml` and `webca/instance/`.

Copy it somewhere safe on a schedule. The single most important item is your **root key**.
If you took the root offline (see [[Two tier CA]]), keep multiple offline copies of the
exported root key and remember its passphrase. Losing it means you cannot issue a new
intermediate later.

## Renewing certificates

- **Automatic (ACME) certificates** renew themselves; you do nothing. Each renewal makes a
  new certificate with a new serial number.
- **Manually issued certificates** do not renew themselves. Open the certificate in the
  dashboard and click **Renew** before it expires, then reinstall it on the service. The
  bell in the top bar reminds you as expiry approaches.

## Revoking a certificate

If a private key leaks, or you simply want to invalidate a certificate before it expires,
open it and choose **Revoke**. SuperSimpleCA marks it revoked and updates the **CRL** (the
published revocation list). Devices that check the CRL will then reject that certificate.

### Regenerate CRL

The **CRL** is a signed list of revoked certificates with its own short lifetime, so it must
be re-signed periodically even if nothing changed. **Regenerate CRL** signs a fresh copy.
SuperSimpleCA does this automatically when it can sign unattended; if your CA is locked, it
will ask you to unlock and regenerate. A stale CRL can cause some clients to complain, so
keep it current.

## Archiving and deleting

- **Archive** hides a certificate from your lists without changing anything on the CA. It is
  reversible (Unarchive).
- **Delete** removes it from the app and moves its files aside. Note: deleting does **not**
  revoke a still-valid certificate; if you want it to stop being trusted, revoke it.
- **Auto-delete** can clean up archived certificates after a set number of days
  (Settings > Maintenance).

## Automatic upkeep (tick)

Expiry reminders, revocation-list refresh, and cleanup normally run whenever you open the
dashboard. For setups you rarely log into, SuperSimpleCA can run the same upkeep on a timer:

- **Bare metal:** the installer sets up a systemd timer that runs `tick.py` every few hours.
- **Docker:** the container runs the app continuously; upkeep runs as part of normal
  operation. You can also run it on demand with
  `docker exec supersimpleca python tick.py`.

## Notifications

The bell in the top bar collects: certificates nearing expiry, expired certificates, failed
login attempts, and issue/revoke events. You can set a global "warn me N days before expiry"
default in Settings, and override it per certificate.

## Keeping the app updated

- **Docker:** `docker compose pull` then `docker compose up -d`. Your data is untouched
  because it lives in the volume.
- **Bare metal:** `git pull` in the repo, reinstall dependencies if `requirements.txt`
  changed (`./.venv/bin/pip install -r requirements.txt`), then restart the service.

Next: [[Troubleshooting and FAQ]].
