# Troubleshooting and FAQ

Common problems, in plain language, with what to check.

## The browser still shows "Not secure" after installing the root

- Did you install the **root** certificate, and mark it **trusted** (on iOS this is a second,
  separate step under Certificate Trust Settings)? See [[Trust the root certificate]].
- **Firefox** uses its own trust store; import the root into Firefox separately.
- Does the certificate's name match how you reach the site? A certificate for
  `pihole.example.com` will warn if you visit `https://192.168.1.10` unless that IP is also in
  the certificate's SAN list. Reissue with the right names (see
  [[Issue your first certificate]]).
- Restart the browser fully after installing the root.

## I cannot reach the dashboard from another computer

- SuperSimpleCA only allows **private/LAN** addresses. If your client is not on the same
  network, or your allowlist is too narrow, it is refused by design.
- Check the **IP allowlist** in Settings. An empty list allows any private address; a
  non-empty list allows only what you listed.
- If you run it behind a reverse proxy, the app sees the proxy's IP, not the real client, so
  do the LAN restriction in the proxy instead. See [[HTTPS for the web UI]].

## I forgot the dashboard admin password

- **Docker:** the password is hashed into `/data/config.yaml`. Set a new one by editing that
  file's `auth: password_hash`, or re-run setup logic. The simplest path is to generate a new
  hash and paste it in. If unsure, ask for help in an issue rather than guessing.
- **Bare metal:** re-run `./.venv/bin/python setup.py` to set a new password.

## ACME clients cannot get a certificate

- Is **ACME enabled** in Settings, with a correct **External URL** the client can actually
  reach?
- Can the CA sign **unattended**? A locked, passphrase-protected single-tier CA cannot. Use a
  [[Two tier CA]], or enable "keep unlocked across restarts", or leave the key unencrypted.
- Are you hitting the **bootstrap loop**? Do not route ACME through the same Caddy that
  depends on it; point clients at SuperSimpleCA's direct IP and port. See
  [[Auto renewal with ACME]].
- For **http-01**, the CA must be able to fetch a file from the client. Your internal DNS must
  resolve the name to the client, and the client must serve the challenge (Caddy does this
  automatically).

## Why do I see two certificates for the same service (for example serials 105d and 105e)?

That is normal with automatic renewal. Each renewal issues a **new** certificate with a new
serial number, and the previous one is simply left to expire on its own. If you would rather
the old one be revoked automatically on each renewal, turn on **"Revoke the previous
certificate when a client renews"** in Settings > ACME.

## Does Caddy or Proxmox need to restart to renew?

No. Caddy swaps the renewed certificate in memory with no downtime. Proxmox reloads only its
own web service automatically. You never restart anything by hand for a renewal. See
[[Auto renewal with ACME]].

## Can I run more than one copy for reliability?

No. SuperSimpleCA keeps its unlock passphrase in memory and expects a **single process**.
Running multiple copies will not share that state correctly. Run one instance and back up its
data (see [[Maintenance and backups]]).

## Is plain HTTP for the ACME endpoint really safe?

On a trusted home network, yes. ACME messages are cryptographically signed, so their
integrity and authenticity do not depend on HTTPS. You can still use a nice HTTPS name for
opening the dashboard in a browser; only the machine-to-machine ACME address needs to be the
direct one.

## I removed my root key and now cannot create a new intermediate

The root key is required to sign a new intermediate. Restore it from your offline backup (the
exported encrypted file), and remember its passphrase. This is why [[Two tier CA]] stresses
keeping multiple offline backups before removing the root.

## Where are my files?

- **Docker:** everything is under the `/data` volume.
- **Bare metal:** under your SuperSimpleCA directory: `ca/` (CA key and cert), `certs/`
  (issued certificates), `crl/` (revocation list), `db/` (the ledger and lookup database),
  `configs/` (OpenSSL config), and `webca/config.yaml` plus `webca/instance/` (app settings
  and secrets).

## Still stuck?

Open an issue on the project's GitHub repository with what you tried and the exact error
message. Do not paste private keys or passphrases.
