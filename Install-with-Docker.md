# Install with Docker

Docker is the easiest way to run SuperSimpleCA in a clean, self-contained way. This page
assumes you have Docker installed. If you do not, install "Docker Engine" (Linux) or
"Docker Desktop" (Windows/macOS) from docker.com first, then come back.

Everything SuperSimpleCA stores (its keys, certificates, database, and settings) lives in
a single storage area called a **volume**, mounted inside the container at `/data`. Back
that volume up and you have backed up your entire CA.

## Option A: one command

Copy this, change the password, and run it in a terminal:

```bash
docker run -d --name supersimpleca \
  -e SSCA_ADMIN_PASSWORD='choose-a-strong-password' \
  -v ssca_data:/data \
  -p 8443:8443 \
  ghcr.io/irnutsmurt/super_simple_ca:latest
```

What each line means:

- `-d` runs it in the background.
- `--name supersimpleca` gives the container a friendly name.
- `-e SSCA_ADMIN_PASSWORD=...` sets the password you will use to log in to the dashboard.
  This is only needed the first time; after that it is saved (hashed) inside the volume.
- `-v ssca_data:/data` creates a storage volume called `ssca_data` for all your CA data.
- `-p 8443:8443` makes the dashboard reachable on port 8443.
- the last line is the image to download.

Now open `http://<the-machine's-ip>:8443/` in a browser (for example
`http://192.168.1.10:8443/`) and sign in with the password you chose.

## Option B: Docker Compose (recommended)

Compose lets you keep the settings in a file. Create a file named `docker-compose.yml`
with this content:

```yaml
services:
  supersimpleca:
    image: ghcr.io/irnutsmurt/super_simple_ca:latest
    container_name: supersimpleca
    restart: unless-stopped
    ports:
      - "8443:8443"
    environment:
      # Needed only on the FIRST start. Remove after your first login.
      SSCA_ADMIN_PASSWORD: "choose-a-strong-password"
    volumes:
      - ssca_data:/data

volumes:
  ssca_data:
```

Then start it:

```bash
docker compose up -d
```

Open `http://<the-machine's-ip>:8443/` and sign in.

## First-run settings (environment variables)

These are read **only when there is no config yet** (your first start). After that,
SuperSimpleCA saves everything into `/data/config.yaml`, and you change settings from the
dashboard instead. You can remove these lines after the first login.

| Variable | What it does |
|----------|--------------|
| `SSCA_ADMIN_PASSWORD` | Required on first run. The dashboard login password. |
| `SSCA_SECURE_COOKIES` | Set to `true` if you will reach the dashboard over HTTPS or through a reverse proxy. |
| `SSCA_WEB_SANS` | Names and IPs the dashboard is reached by, for HTTPS on the dashboard itself, for example `ca.example.com 192.168.1.10`. |
| `SSCA_HOST` / `SSCA_PORT` | Change the listen address or port (defaults are `0.0.0.0` and `8443`). |

## Good to know

- **It runs as a single, non-root process on purpose.** Do not scale it to multiple
  copies; it keeps your unlock passphrase in memory and expects exactly one instance.
- **The ACME "http-01" check does not need an extra port here.** That check is answered by
  your certificate client (for example Caddy), not by this container. See
  [[Auto renewal with ACME]].
- **Moving an existing CA into Docker?** Mount your existing CA folder as `/data` instead
  of a fresh volume, then build the fast-lookup database once:
  `docker exec supersimpleca python migrate_to_sqlite.py`.

## Updating later

```bash
docker compose pull    # or: docker pull ghcr.io/irnutsmurt/super_simple_ca:latest
docker compose up -d   # recreate the container with the new image
```

Your data is safe because it lives in the volume, not in the container.

Next: [[First run wizard]].
