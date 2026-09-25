# Settings reference

Every setting in the dashboard, explained in plain language, grouped the way the Settings
page is. You do not need to change most of these; the defaults are sensible. Settings are
saved to `config.yaml` (on the `/data` volume in Docker). A few require a restart to take
effect, noted below.

## Access and network

- **Listen address (host) and port.** Where the dashboard listens. `0.0.0.0` means "reachable
  on the network"; `127.0.0.1` means "this machine only" (used when a reverse proxy sits in
  front). Default port is `8443`. **Changing these needs a restart.** If you also run ACME,
  update Caddy's `acme_ca` and the ACME **External URL** to match the new port.
- **IP allowlist.** Which clients may reach the dashboard. Public/internet addresses are
  **always refused**, regardless of this list. An **empty** list allows any private/LAN
  address. A **non-empty** list allows only the single IPs or CIDR ranges you enter, for
  example `192.168.1.0/24` or `192.168.1.50`. Note: behind a reverse proxy the app sees the
  proxy's IP, so do LAN restriction in the proxy instead (see [[HTTPS for the web UI]]).

## Web UI TLS

Controls whether the dashboard itself is served over HTTPS. Full walkthrough in
[[HTTPS for the web UI]].

- **Mode:** `http` (plain), `manual` (you supply a cert/key file and renew them), or
  `managed` (SuperSimpleCA issues its own cert from your CA and auto-renews it).
- **SANs.** For managed mode: the names and IPs the dashboard is reached by, for example
  `ca.example.com 192.168.1.10`. Managed mode needs at least one.
- **Validity days / renew-before days.** For managed mode: how long its self-issued cert lasts
  and how many days before expiry to renew it.
- **Changing the mode needs a restart** (TLS is set up when the app starts).

## CA key and passphrase

- **Signing-key passphrase.** Add, change, or remove the passphrase that encrypts the key that
  currently does the signing. Note: on a single-tier CA, adding a passphrase **breaks
  unattended ACME** (nothing can sign without you typing it). If you want both security and
  automation, use a two-tier CA instead (below).
- **Two-tier CA / intermediate.** Create an intermediate so the root can be protected and taken
  offline while the intermediate signs automatically. Full guide: [[Two tier CA]]. This section
  also offers to take the root offline (export/remove), which is irreversible if you remove it,
  so keep offline backups.
- **When the service restarts (`on_restart`).** What happens to the CA "unlock" across a
  restart. Only relevant when the CA key has a passphrase:
  - `relogin` (default): sessions end; signing in again re-unlocks the CA.
  - `keep`: you stay signed in and unlock the CA when next needed.
  - `persist`: the CA stays unlocked with no interaction, by storing the passphrase at rest
    under a machine-local key. This is the least secure option (anyone who can read the app's
    files could recover it), but it is what lets a passphrase-protected single-tier CA still do
    unattended ACME.
- **CA auto-unlock.** Optionally store the CA passphrase encrypted with a key derived from your
  **login password**, so signing in unlocks the CA automatically and you never retype it. Only
  a wrapped blob and a random salt are stored; they are useless without your login password.
  The trade-off: security then rests on your login password being strong. Changing the login
  password re-wraps it automatically; changing/removing the CA passphrase disables it.

## ACME

The automatic issuance server. Full guide: [[Auto renewal with ACME]].

- **Enabled.** Turns the ACME server on. To enable it you must set a valid External URL.
- **External URL.** The address clients use to reach ACME, for example
  `https://ca.example.com` or a direct `http://192.168.1.10:8081`. The ACME directory clients
  need is then at `<External URL>/acme/directory`. Read the "bootstrap loop" warning in
  [[Auto renewal with ACME]] before choosing this.
- **Allowed domains.** Restrict which names may be issued (for example `example.com`). Empty
  means any name (a control check is still always required).
- **Validity days.** Default lifetime of certificates issued to clients.
- **Max validity days.** A cap on how long a client may request.
- **http-01 port.** The port the challenge is served on (RFC default is 80). Usually leave as
  is; the client (Caddy) handles the challenge.
- **Manage in UI.** Whether you can revoke/archive/delete ACME-issued certificates from the
  dashboard. (The client still owns the key and renews them.)
- **Require External Account Binding (EAB).** Require a per-client credential to enroll. When
  on, generate credentials here (a key ID and a MAC key) and paste them into each client.
  Revoke a credential to cut that client off. See EAB in [[Auto renewal with ACME]].
- **Revoke the previous certificate when a client renews (`revoke_superseded`).** Off by
  default. Standard ACME leaves the old certificate to expire on its own; turn this on to
  automatically revoke the one being replaced on each renewal, keeping the list tidy.

## Notifications

The bell in the top bar. See [[Maintenance and backups]].

- **Default notify days.** How many days before expiry to start warning, unless a certificate
  overrides it on its own page.
- **Login alerts.** Notify on failed sign-in attempts.
- **CA expiry warn days.** Warn this many days before the root CA itself expires.
- **CRL warn days.** Warn/regenerate this many days before the revocation list lapses.

## Maintenance / archived certificates

- **Auto-delete archived certificates.** Off by default. When on, archived certificates are
  deleted after the number of days you set. See archiving in [[Maintenance and backups]].

## Service publishing

Automates Pi-hole DNS records and Caddy routes so a service comes up on HTTPS in one click.
This has its own full page: [[Publish a service]]. In brief, the settings are:

- **Enabled**, **Target IP** (your Caddy box), **Domain** (default name suffix).
- **Caddy admin URL** and **HTTPS port** (Caddy's admin API, which SuperSimpleCA uses to add
  routes; it is localhost-only by default so you may need to expose it on the LAN).
- One or more **Pi-holes**: base URL, app password (stored encrypted at rest), and whether to
  verify TLS. Requires Pi-hole v6. Each has a Test button.

## Certificate defaults

Defaults used when you issue a certificate by hand (you can override per certificate):

- **Default validity days**, **key length** (for example 4096).
- **Country, state, locality, organization, organizational unit, common name, email.** These
  fill the certificate's subject fields. They are just labels/metadata; use whatever you like
  (for example `Example Homelab`).

## Where settings are stored

All of the above live in `config.yaml`. Secrets are handled separately: the Pi-hole app
password and any persisted CA passphrase are stored encrypted (wrapped with a machine-local
key), not in `config.yaml`. Back up your data as described in [[Maintenance and backups]].
