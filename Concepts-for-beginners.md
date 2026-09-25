# Concepts for beginners

You do not need to memorize these. Skim them once, then come back when a word confuses
you. Each is explained in everyday language.

## Certificate

A small file that says "this name belongs to this thing, and here is the public half of
its key." Your browser reads it to confirm a site is who it claims to be. A certificate
always has an expiry date.

## Key (public and private)

A **key** comes in two matching halves:

- The **private key** is a secret file. Whoever holds it can prove ownership of the
  certificate. It must never be shared.
- The **public key** is inside the certificate and can be shared with anyone.

Think of the private key as the only key to a lock, and the certificate as a public
notice saying "this lock belongs to `pihole.example.com`."

## Certificate authority (CA)

The trusted signer. It has its own key and its own certificate. When the CA signs a
certificate for one of your services, any device that trusts the CA will trust that
service. SuperSimpleCA is your CA.

## Root certificate (the root)

The CA's own master certificate. This is the one file you **install on your devices** so
they trust everything your CA signs. Installing it is a one-time step per device, covered
in [[Trust the root certificate]].

The **root key** is the private key behind the root certificate. It is the crown jewels:
anyone who has it can impersonate your whole network. Keep an offline backup and protect
it. SuperSimpleCA can encrypt it with a passphrase.

## Intermediate certificate

An optional "middle" certificate that the root signs once, which then does the day-to-day
signing on the root's behalf. This lets you lock the root away safely offline while
everyday certificate issuing still works automatically. See [[Two tier CA]]. If this
sounds complicated, ignore it for now; SuperSimpleCA can set it up for you later.

## Chain

Certificates are trusted in a chain: your service's certificate points to the
intermediate (if you use one), which points to the root, which your device trusts. When a
service serves its certificate, it usually serves the chain so the browser can follow it
all the way to the root.

## SAN (Subject Alternative Name)

The list of names and IP addresses a certificate is valid for, for example
`pihole.example.com` and `192.168.1.10`. A browser only trusts a certificate for the
names in its SAN list. SuperSimpleCA adds these for you when you issue a certificate.

## CRL (Certificate Revocation List)

A published list of certificates you have cancelled early (for example, if a private key
leaked). Devices can check the list and refuse a revoked certificate before it would
normally expire. SuperSimpleCA keeps this list up to date for you.

## ACME

The automatic language that clients and certificate authorities use to request and renew
certificates without a human. Let's Encrypt made it popular. SuperSimpleCA speaks ACME, so
your services can renew themselves. See [[Auto renewal with ACME]].

## http-01 challenge

The way ACME proves you actually control a name before issuing a certificate for it. The
CA asks the client to put a specific file at a specific web address; if the CA can fetch
it, control is proven. Tools like Caddy handle this for you automatically.

## EAB (External Account Binding)

An optional password-like credential (a "key ID" plus a "MAC key") that limits **who** is
allowed to request certificates from your ACME server. Handy if you want only specific
machines to enroll.

## Reverse proxy (for example Caddy)

A piece of software that sits in front of your services, terminates HTTPS, and forwards
requests to them. Caddy is popular because it can automatically get and renew certificates
over ACME. SuperSimpleCA works hand in hand with it.

## Passphrase / unlock

If you encrypt the CA's key with a passphrase, SuperSimpleCA needs that passphrase to
sign. In the web dashboard you "unlock" the CA by typing it; the passphrase stays only in
memory for your session and is never written to disk.

## LAN

Your local home network (for example everything behind your home router, usually
addresses like `192.168.x.x`). SuperSimpleCA is meant to be reached only from your LAN.

Next: install it with [[Install with Docker]] or [[Install bare metal]].
