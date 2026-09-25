# Install bare metal

"Bare metal" here just means running SuperSimpleCA directly on a Linux machine with
Python, without Docker. This is a good choice if you do not use containers or want the CA
to live alongside other things on a server.

## What you need

- A Linux machine (a small VM, a Raspberry Pi, or any always-on box is fine).
- **Python 3.8 or newer** and **OpenSSL**. Most Linux systems already have both. To
  check, run:
  ```bash
  python3 --version
  openssl version
  ```
  If OpenSSL is missing, install it with your system's package manager, for example
  `sudo apt-get install openssl` on Debian/Ubuntu.

## Step 1: get the code

```bash
git clone https://github.com/irnutsmurt/super_simple_ca.git
cd super_simple_ca
```

## Step 2: set up the web UI

All web UI commands run from the `webca` folder. First create an isolated Python
environment (a "virtual environment") and install the dependencies:

```bash
cd webca
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
```

## Step 3: create your config and admin password

```bash
./.venv/bin/python setup.py
```

This asks you to set the dashboard login password and writes a `config.yaml` for you. It
can also offer to install SuperSimpleCA as a background service (see below).

## Step 4: build the lookup database

SuperSimpleCA keeps a small database so the dashboard can list certificates quickly. Build
it once (it safely backs up first, and it is fine to run even on a brand-new CA):

```bash
./.venv/bin/python migrate_to_sqlite.py
```

## Step 5: run it

```bash
./.venv/bin/python app.py     # or: ./run.sh
```

Now open `http://<the-machine's-ip>:8443/` in a browser and sign in.

## Optional: run it automatically in the background (systemd)

If you want SuperSimpleCA to start on boot and keep running, install it as a service. From
the `webca` folder:

```bash
sudo ./install.sh
```

This creates a dedicated, locked-down user account to run the app, fixes file permissions,
and installs a systemd service named `supersimpleca`. Useful commands afterward:

```bash
systemctl status supersimpleca      # is it running?
journalctl -u supersimpleca -f      # watch its logs live
sudo ./install.sh uninstall         # remove the service
```

## Important: run only one copy

SuperSimpleCA keeps your unlock passphrase in memory and expects a **single process**. Do
not run it under a multi-process server (like multi-worker gunicorn) without special
setup. The built-in `app.py` is already correct for this.

Next: [[First run wizard]].
