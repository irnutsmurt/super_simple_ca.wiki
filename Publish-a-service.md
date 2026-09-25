# Publish a service

"Publishing" a service is a convenience feature that does two fiddly steps for you in one
go:

1. Creates a **DNS name** for the service on your local DNS (Pi-hole), so
   `myservice.example.com` resolves on your network.
2. Creates a **reverse-proxy route** in Caddy, so Caddy serves that name and automatically
   gets a certificate for it from SuperSimpleCA over ACME.

The end result: you type a name, and moments later `https://myservice.example.com` works
with a trusted padlock, with no manual DNS edits and no manual certificate steps.

This feature is optional. If you prefer, you can do the same things by hand (add a DNS
record yourself and write a Caddy site block). Publishing just automates it.

## What you need first

- **ACME working** with Caddy. Set that up first: [[Auto renewal with ACME]].
- **A Pi-hole** (or two, for redundancy) that you use for local DNS.
- **Caddy's admin API reachable.** Caddy exposes an admin API (by default on port 2019) that
  SuperSimpleCA uses to add routes. You point SuperSimpleCA at it, for example
  `http://192.168.1.20:2019`.

## Step 1: configure publishing

Go to **Settings > Service publishing** and fill in:

- **Target IP**: the IP of the machine running Caddy, which is where your service names
  should point. Example: `192.168.1.20`.
- **Domain**: the default suffix for names, for example `example.com`, so you only type the
  short name later.
- **Pi-hole(s)**: the base URL of each Pi-hole admin, for example
  `http://192.168.1.53/admin`. SuperSimpleCA stores the Pi-hole app password encrypted; you
  do not keep it in plain text.
- **Caddy admin URL**: for example `http://192.168.1.20:2019`, and the HTTPS port Caddy
  serves on (usually 443).

## Step 2: make Caddy remember its routes across restarts

Because publishing adds routes through Caddy's admin API (not the Caddyfile), tell Caddy to
reload its saved state on restart with the `--resume` flag, or those routes vanish on the
next restart. In Docker Compose:

```yaml
command: caddy run --config /etc/caddy/Caddyfile --resume
volumes:
  - caddy_config:/config
```

For systemd:

```
/usr/bin/caddy run --environ --config /etc/caddy/Caddyfile --resume
```

With `--resume`, Caddy's saved configuration wins over the Caddyfile after the first run.

## Step 3: publish

On the publish page, enter the short name (for example `grafana`) and the address of the
actual service behind it (for example `192.168.1.30:3000`). Submit. SuperSimpleCA:

- writes `grafana.example.com` into your Pi-hole(s), pointing at the Caddy box, and
- adds a Caddy route that reverse-proxies `grafana.example.com` to `192.168.1.30:3000`.

Caddy then requests a certificate from SuperSimpleCA automatically. Within a few moments,
`https://grafana.example.com` works with a trusted certificate.

## Troubleshooting

- **Name does not resolve:** check the record actually landed in Pi-hole, and that your
  device uses that Pi-hole for DNS. Flush your device's DNS cache or wait a moment.
- **Caddy did not pick it up:** confirm the admin API URL is correct and reachable, and that
  Caddy runs with `--resume` so the route persists.
- **Certificate did not issue:** re-check [[Auto renewal with ACME]], especially the "do not
  route ACME through the proxy that depends on it" warning.

Next: [[Maintenance and backups]].
