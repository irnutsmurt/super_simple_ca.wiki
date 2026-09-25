# HTTPS for the web UI

By default the SuperSimpleCA dashboard is served over plain `http://`. That is acceptable on
a trusted home network, but you can serve it over `https://` so your login and actions are
encrypted, and so the dashboard itself shows a padlock. There are three ways.

## First, a strong recommendation: use a DNS name

Give SuperSimpleCA a real name like `ca.example.com` rather than reaching it only by IP.
Create that name on your local DNS (Pi-hole, Unbound, or your router) pointing at the
machine. A name is stable and works cleanly with certificates; IP-only setups are more
fragile and harder to move later. This applies no matter which option below you choose.

## Option 1: SSCA-managed (easiest)

SuperSimpleCA issues a certificate for its **own** address from your CA and renews it
automatically. Nothing else to maintain.

1. Make sure your CA can sign unattended (see the prerequisite in
   [[Auto renewal with ACME]]): ideally a [[Two tier CA]], or an unencrypted key, or
   "keep unlocked across restarts".
2. Go to **Settings > Web UI TLS**, choose **managed**, and list the names/IPs the dashboard
   is reached by (its SANs), for example `ca.example.com 192.168.1.10`.
3. Save and restart. On restart, SuperSimpleCA serves HTTPS with a certificate it will keep
   renewed on its own.

Because your devices already trust your root (see [[Trust the root certificate]]), the
dashboard shows a clean padlock.

If you set this up during Docker first-run, the `SSCA_WEB_SANS` variable pre-fills those
names. Also set `SSCA_SECURE_COOKIES=true` when serving over HTTPS.

## Option 2: manual certificate files

If you already have a certificate and key you want to use:

1. Go to **Settings > Web UI TLS**, choose **manual**.
2. Provide the paths to your certificate and key files.
3. Save and restart.

You are responsible for renewing these files yourself before they expire.

## Option 3: behind a reverse proxy (Caddy)

Let Caddy terminate HTTPS and forward to SuperSimpleCA:

1. Set SuperSimpleCA to listen only on localhost (`host: 127.0.0.1` in its config).
2. Add a Caddy site that reverse-proxies to it, and restrict access to your LAN in Caddy,
   because behind a proxy SuperSimpleCA sees every request as coming from the proxy and
   cannot apply its own IP allowlist:

```caddy
ca.example.com {
    @lan remote_ip 192.168.1.0/24
    handle @lan {
        reverse_proxy 127.0.0.1:8443
    }
    respond 403
}
```

3. Set `SSCA_SECURE_COOKIES` / `secure_cookies: true` since the connection is HTTPS.

**Watch out for the ACME loop.** If this same Caddy also gets its certificate from
SuperSimpleCA, read the loop warning in [[Auto renewal with ACME]] and point ACME clients at
SuperSimpleCA's direct address.

## Which should I pick?

- Want the least work? **Option 1 (managed).**
- Already have a certificate/key you must use? **Option 2.**
- Already running everything through Caddy and comfortable with it? **Option 3**, minding the
  loop warning.

Next: [[Maintenance and backups]].
