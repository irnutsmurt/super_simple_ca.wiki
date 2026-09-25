# Issue your first certificate

There are two ways to get certificates from SuperSimpleCA:

1. **Issue one by hand** from the dashboard (this page). Good for a one-off, or for a
   device that cannot renew automatically.
2. **Let a service request and renew automatically** over ACME. Covered in
   [[Auto renewal with ACME]]. This is the hands-off option and is preferred for anything
   that supports it.

This page covers the manual way.

## Before you start

Decide the **name** the certificate is for. This should match how you reach the service in
a browser, for example `pihole.example.com`. If you also reach it by IP, you can add that
too, for example `192.168.1.10`. These names are the certificate's **SAN** list (see
[[Concepts for beginners]]).

If you want to use a real name like `pihole.example.com`, that name must resolve on your
network. You set that up in your local DNS (Pi-hole, Unbound, or your router). If you only
use the IP, put the IP in the SAN list.

## Step 1: open the issue page

In the dashboard, click **Issue** (or **New certificate**).

## Step 2: fill in the details

- **Common Name / Name**: the main name, for example `pihole.example.com`.
- **Subject Alternative Names (SANs)**: any additional names or IPs. The dashboard adds the
  correct `DNS:` and `IP:` labels for you. Example entry: `pihole.example.com, 192.168.1.10`.
- **Type**: choose **server** for a website or service (this is the usual choice). "client"
  certificates are for identifying a user or device, which is a more advanced use.
- **Validity**: how long the certificate lasts. The default is fine. Shorter is slightly
  safer; longer means fewer renewals.

## Step 3: unlock the CA if asked

If you protected your CA key with a passphrase, SuperSimpleCA asks you to **unlock** it by
typing the passphrase. This is needed so it can sign. The passphrase stays in memory only
for your session and is never written to disk.

## Step 4: issue and download

Click issue. SuperSimpleCA signs the certificate and shows it in your list. From the
certificate's detail page you can download:

- The **certificate** (the public file).
- The **private key** (the secret file). Keep this safe; it is what proves ownership.
- The **chain** or **full chain** (the certificate plus the intermediate/root above it).
  Many services want the full chain so browsers can verify trust all the way up.

## Step 5: install it on your service

Every service is different, but the pattern is the same: you give the service its
**certificate** (usually the full chain) and its **private key**, then restart or reload
the service. Look in your service's settings for "SSL/TLS certificate" and "private key"
fields, or a folder it reads them from.

After installing, open the service in a browser. With the root certificate trusted (see
[[Trust the root certificate]]), you get a clean padlock.

## When it is time to renew

A manually issued certificate does not renew itself. Before it expires, come back to its
detail page and click **Renew**; SuperSimpleCA issues a fresh one and you install it again.
SuperSimpleCA also reminds you as expiry approaches (the bell in the top bar).

If reinstalling by hand every time sounds tedious, that is exactly what
[[Auto renewal with ACME]] removes.

Next: [[Auto renewal with ACME]].
