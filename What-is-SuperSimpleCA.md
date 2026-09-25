# What is SuperSimpleCA

## The problem it solves

When you visit a website like `https://example.com`, your browser shows a padlock and
does not complain. That padlock means two things: the connection is encrypted, and the
site proved who it is with a **certificate** that your browser trusts.

At home it is different. When you open your Pi-hole, your NAS, or Proxmox in a browser,
you usually get a big red warning: "Your connection is not private" or "Not secure".
That is because those services use a certificate that nothing trusts. The encryption
still works, but nobody vouched for the certificate, so the browser warns you.

You could click through the warning every time. Or you could become your own trusted
authority, hand out real certificates to your services, and make the warnings disappear
everywhere. That is what SuperSimpleCA does.

## What a "certificate authority" is, in plain terms

A **certificate authority** (CA) is simply a trusted signer. On the public internet,
companies like Let's Encrypt and DigiCert are certificate authorities: they sign
certificates for websites, and because your devices already trust those companies, they
trust the websites too.

SuperSimpleCA lets **you** be a certificate authority for your own network. You create
one master credential (the "root"), install it once on your devices, and from then on
every certificate you sign is trusted by those devices. No more warnings.

## What SuperSimpleCA gives you

- **A web dashboard** to create, view, renew, revoke, and download certificates, so you
  do not have to memorize any commands.
- **A command-line tool** (`super_simple_ca.py`) for people who prefer the terminal.
- **An ACME server.** ACME is the same automatic system Let's Encrypt uses. With it,
  tools like Caddy, Traefik, and Proxmox can ask SuperSimpleCA for a certificate and
  **renew it automatically forever**, with no work from you.
- **Automatic upkeep**: expiry reminders, revocation lists, and optional cleanup.

## Who it is for

Anyone running services at home or in a lab who is tired of certificate warnings and
wants proper HTTPS that renews itself. You do not need to be a security expert. This
wiki walks you through every step.

## What it is not

- It is **not** for the public internet. The dashboard blocks outside connections by
  design. It is meant to live on your LAN (your home network).
- It does **not** replace a public CA for real public websites. Public visitors will not
  trust your home CA (and that is correct, only your own devices should).

Next: [[Concepts for beginners]].
