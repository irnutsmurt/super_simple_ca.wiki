# Auto renewal with ACME

This is where SuperSimpleCA stops being work. **ACME** is the automatic system where a
service asks the CA for a certificate and renews it on its own, forever. It is the same
mechanism Let's Encrypt uses. Once set up, you never touch these certificates again.

## What you will do

1. Turn on the ACME server in SuperSimpleCA.
2. Point a client (Caddy, Proxmox, and so on) at it.
3. The client requests a certificate, proves control of the name, gets the certificate, and
   quietly renews it before it expires.

## Prerequisite: the CA must be able to sign without you

ACME happens with no human present, so the CA must be able to sign unattended. You have
three ways to allow that:

- **Recommended:** set up a [[Two tier CA]]. The intermediate signs automatically while the
  root stays safe.
- Leave the CA key **unencrypted** (simplest, least protection at rest).
- Turn on **"keep unlocked across restarts"** in Settings, which stores the passphrase in a
  protected form so signing keeps working after a reboot.

If the CA is locked and cannot sign, ACME requests fail with a clear error.

## Step 1: enable ACME in SuperSimpleCA

Go to **Settings > ACME** and set:

- **Enabled**: on.
- **External URL**: the address clients will use to reach the ACME server, for example
  `https://ca.example.com`. This must be an address your clients can actually reach.
- **Allowed domains** (optional): restrict which names may be issued, for example
  `example.com`. Leave empty to allow any name (a control check is still always required).
- **Validity** and **port** options: defaults are fine to start.

The ACME "directory" (the entry point clients need) is then at
`https://<external URL>/acme/directory`.

## Step 2 (important): do not route ACME through the proxy that depends on it

This trips people up, so read it once. If SuperSimpleCA's own dashboard is served **through
Caddy**, and you also tell Caddy to get its certificates **from SuperSimpleCA through that
same Caddy address**, you create a loop: Caddy needs the CA to get a certificate, but
reaching the CA goes through Caddy, which needs the certificate first. A reboot can wedge it.

The fix is simple: point clients at SuperSimpleCA **directly** (by IP and port), bypassing
the proxy, and set the **External URL** to that same direct address. For example, if
SuperSimpleCA runs on `192.168.1.10:8081`:

- In Settings > ACME, set External URL to `http://192.168.1.10:8081`.
- Point clients at `http://192.168.1.10:8081/acme/directory`.

Plain HTTP is fine on a trusted home network here, because ACME messages are signed and do
not rely on HTTPS for their integrity. You can still keep a friendly `ca.example.com` name
for opening the dashboard in a browser; only the machine-to-machine ACME address needs to be
the direct one.

## Step 3a: Caddy

Caddy is the easiest ACME client. In Caddy's global options, tell it to use your CA:

```caddy
{
    acme_ca http://192.168.1.10:8081/acme/directory
}

service.example.com {
    reverse_proxy 192.168.1.30:8096
}
```

That is it. When Caddy serves `service.example.com`, it asks SuperSimpleCA for a
certificate, proves control automatically, installs it, and renews it in the background with
no downtime. The new certificate appears in your dashboard tagged **ACME**.

### Make Caddy remember settings across restarts (optional but useful)

If you configure Caddy through its admin API rather than a Caddyfile, add the `--resume`
flag so it reloads its saved configuration after a restart. In Docker Compose:

```yaml
command: caddy run --config /etc/caddy/Caddyfile --resume
volumes:
  - caddy_config:/config
```

For a non-container (systemd) install, the equivalent `ExecStart` is:

```
/usr/bin/caddy run --environ --config /etc/caddy/Caddyfile --resume
```

Note: with `--resume`, Caddy's saved state (in `/config`) wins over the Caddyfile after the
first run, so make changes through the admin API or clear the saved state when editing the
Caddyfile.

## Step 3b: Proxmox

Proxmox has a built-in ACME client. In the Proxmox web UI:

1. Go to **Datacenter > ACME** and add an **ACME account**, using the directory URL
   `http://192.168.1.10:8081/acme/directory`. If you enabled EAB (below), enter the key ID
   and MAC key here.
2. On the node, go to **Certificates > ACME**, add a domain matching the node's name, and
   click **Order Certificates Now**.

Proxmox renews automatically after that (it checks daily and renews when the certificate is
within about 30 days of expiry), and it reloads its own web service to apply the new
certificate. You do not restart anything by hand.

## Step 4 (optional): restrict who can enroll with EAB

By default, anything that can reach the ACME server (and passes the allowed-domains and
network rules) can get certificates. To require a per-client credential, turn on **External
Account Binding** in Settings > ACME. Generate a credential there; you get a **key ID** and
a **MAC key**. Put both into the client. For Caddy:

```caddy
{
    acme_ca http://192.168.1.10:8081/acme/directory
    acme_eab {
        key_id  <key-id-from-settings>
        mac_key <mac-key-from-settings>
    }
}
```

Revoke the credential later to cut that client off (already-issued certificates keep working
until they expire).

## Does renewal require a restart?

No. Caddy swaps in the renewed certificate in memory with no downtime. Proxmox reloads only
its own web service. In both cases renewal is automatic and self-applying; you do nothing.

Each renewal creates a **new certificate with a new serial number**, and the old one is left
to expire on its own. If you would rather revoke the old one automatically on each renewal,
turn on **"Revoke the previous certificate when a client renews"** in Settings > ACME.

Next: [[Two tier CA]] for the recommended secure layout, or [[Maintenance and backups]].
