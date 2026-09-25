# Publish a service

"Publishing" a service is a one-click feature that does three fiddly jobs for you, in order,
with automatic rollback if a step fails:

1. Creates a **local DNS record** on your Pi-hole(s), so `myservice.example.com` resolves to
   your reverse-proxy box.
2. Creates a **reverse-proxy route** in Caddy for that name, pointing at the real service.
3. Caddy then automatically **requests a certificate** from SuperSimpleCA over ACME, so the
   name comes up as `https://` with a trusted padlock.

The end result: you type a short name and a backend address, and moments later
`https://myservice.example.com` works, with no manual DNS edits and no manual certificate
steps. You can also **unpublish** later, which removes the route, removes the DNS record, and
(optionally) revokes the certificate.

This page is long because it documents every setting. If you just want it working, do the
"What you need" checklist, then "Configure publishing", then "Publish a service".

## How it fits together

```
Your browser ---> myservice.example.com
                      |
        (Pi-hole DNS resolves the name to the Caddy box)
                      v
                  Caddy box  ---- reverse proxy ---->  the real service (e.g. 192.168.1.30:3000)
                      |
        (Caddy asks SuperSimpleCA over ACME for a cert for that name)
                      v
               SuperSimpleCA (your CA)
```

## What you need

- **ACME already working with Caddy.** Set this up first: [[Auto renewal with ACME]]. In
  particular, Caddy's global options must point `acme_ca` at SuperSimpleCA.
- **Pi-hole version 6 or newer.** SuperSimpleCA uses Pi-hole's v6 REST API and its "app
  password". Older Pi-hole (v5) has a different API and will not work here.
- **A Pi-hole app password.** In the Pi-hole admin, go to Settings and create/reveal the
  **app password** (an API password). You will paste it into SuperSimpleCA, which stores it
  **encrypted at rest** (wrapped with a machine-local key), not in plain text.
- **Caddy's admin API reachable from SuperSimpleCA.** Caddy exposes an admin API on
  `localhost:2019` **by default, which means other machines cannot reach it.** If
  SuperSimpleCA runs on a different host than Caddy, you must tell Caddy to listen on a
  reachable address, for example in the Caddy global options:

  ```caddy
  {
      admin 0.0.0.0:2019
      acme_ca http://192.168.1.10:8081/acme/directory
  }
  ```

  Only do this on a trusted LAN; the admin API is powerful and unauthenticated. Restrict it
  with a firewall to just the SuperSimpleCA host if you can.

## Configure publishing (Settings, one time)

Open **Settings > Service publishing** and fill in the top section:

| Field | Meaning | Example |
|-------|---------|---------|
| **Enabled** | Turns the feature on. | on |
| **Target IP** | The IP of your Caddy box. New DNS records point here, because Caddy is what serves the names. | `192.168.1.20` |
| **Domain** | The default name suffix, so you only type the short name when publishing. | `example.com` |
| **Caddy admin URL** | Where SuperSimpleCA reaches Caddy's admin API. | `http://192.168.1.20:2019` |
| **Caddy HTTPS port** | The port Caddy serves HTTPS on, used to pick the right Caddy server when wiring the route. Usually 443. | `443` |

Click **Save**. There is a **Test** button for the Caddy admin URL that checks SuperSimpleCA
can reach it before you rely on it.

### Add your Pi-hole(s)

Below that, add one or more Pi-holes. You can add two (a primary and a secondary) for
redundancy; the DNS record is written to **all** of them, and removed from all of them on
unpublish.

| Field | Meaning | Example |
|-------|---------|---------|
| **Base URL** | The Pi-hole admin base URL. | `http://192.168.1.53` |
| **App password** | The Pi-hole v6 app password. Stored encrypted at rest. Leave blank when editing to keep the existing one. | (your app password) |
| **Verify TLS** | Tick only if the Pi-hole uses HTTPS with a certificate SuperSimpleCA trusts. Leave off for plain HTTP or a self-signed Pi-hole. | off |

Each Pi-hole row has a **Test** button that logs in and lists the current DNS records, so you
can confirm the URL and password work before publishing anything.

### Caddy: make routes survive restarts

Publishing adds routes through Caddy's **admin API**, and those live in Caddy's running
memory, not in your Caddyfile. If Caddy restarts and reloads only the Caddyfile, the routes
vanish. Two things keep this reliable:

1. Run Caddy with the `--resume` flag so it reloads its saved admin-API state on restart. In
   Docker Compose:

   ```yaml
   command: caddy run --config /etc/caddy/Caddyfile --resume
   volumes:
     - caddy_config:/config
   ```

   For systemd:

   ```
   /usr/bin/caddy run --environ --config /etc/caddy/Caddyfile --resume
   ```

   With `--resume`, Caddy's saved state wins over the Caddyfile after the first run, so make
   ongoing changes through the admin API (or clear the saved state when you edit the
   Caddyfile).

2. SuperSimpleCA also keeps a record of every service it published and can **re-apply** any
   missing routes automatically (a "reconcile" pass that runs during upkeep). So even if a
   route is lost, it comes back. `--resume` is still recommended so routes never drop in the
   first place.

## Publish a service

Go to the **Publish** page (top navigation), then:

| Field | Meaning | Example |
|-------|---------|---------|
| **Hostname** | The short name (the Domain suffix is added automatically), or a full name. | `grafana` -> `grafana.example.com` |
| **Backend / upstream** | Where Caddy should forward the traffic: the real service's address and port. | `192.168.1.30:3000` |

Submit. SuperSimpleCA runs the steps live and shows progress:

1. Writes the DNS record to each Pi-hole (pointing the name at the Target IP). If any Pi-hole
   fails, it rolls back the ones already done and stops.
2. Adds the Caddy reverse-proxy route. If this fails, it removes the DNS record(s) so nothing
   is left half-done.
3. Waits briefly for Caddy to obtain the certificate and reports when it is live. If the
   certificate is still pending, it tells you to check the Certificates page shortly (Caddy
   may take a few seconds to enroll).

Now open `https://grafana.example.com`. With your root trusted (see
[[Trust the root certificate]]), you get a clean padlock.

## Unpublish a service

On the Publish page, choose **Unpublish** for a service. SuperSimpleCA:

1. Removes the Caddy route.
2. Removes the DNS record from every Pi-hole.
3. Optionally **revokes** the certificate that was issued for it (this needs the CA to be able
   to sign unattended; see [[Two tier CA]]). Revocation problems are reported as warnings, not
   hard failures.

If some step fails, the service is kept and marked "partial" with the error, so you can retry.

## Troubleshooting

- **"No Pi-hole is configured":** add at least one Pi-hole with a working app password
  (use its Test button).
- **Pi-hole authentication failed:** wrong app password, or you are on Pi-hole v5. Create the
  v6 app password in Pi-hole settings.
- **"Cannot reach Caddy admin":** the admin API is not reachable from the SuperSimpleCA host.
  By default it is localhost-only; expose it on a LAN address (see "What you need") and use
  its Test button.
- **Name does not resolve on your device:** confirm the record landed in Pi-hole (its Test
  button lists records), and that the device actually uses that Pi-hole for DNS. Flush the
  device's DNS cache.
- **Route disappeared after a Caddy restart:** you are not running Caddy with `--resume`. Add
  it. SuperSimpleCA's reconcile will also re-add it during upkeep.
- **Certificate never issued:** re-check [[Auto renewal with ACME]], especially the
  "do not route ACME through the proxy that depends on it" warning.

See also: [[Settings reference]] for every setting in one place.
