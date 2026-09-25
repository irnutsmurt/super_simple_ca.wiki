# Two tier CA

This page explains the recommended, more secure layout: a **root** kept safely offline plus
an **intermediate** that does the everyday signing. If you have not read the short
definitions yet, see [[Concepts for beginners]].

## Why bother

There is a tension:

- The **root** is the most valuable thing you own. If it leaks, someone can impersonate your
  whole network. You want it locked away, ideally offline.
- But **automatic renewal** (ACME) needs something that can sign at any moment without a
  human typing a passphrase.

A single-tier CA forces a bad trade-off: either keep the powerful root online and unlocked
(risky), or lose automatic renewal.

The two-tier layout resolves it:

1. The root signs an **intermediate** once.
2. The intermediate does all the day-to-day, automatic signing.
3. The root can then be taken offline, because it is only needed again to renew the
   intermediate years later.

Your devices keep trusting the **same root**, so you never reinstall anything on them when
you adopt an intermediate. The intermediate is delivered automatically by your services as
part of the certificate chain.

## How to set it up

The easiest path is the [[First run wizard]], which offers to create the intermediate right
after the root. If you already have a single-tier CA, you can migrate without disturbing your
devices:

1. In **Settings**, find the two-tier / intermediate section.
2. **Set a passphrase on the root** if it does not have one. This encrypts the root key.
3. **Create the intermediate.** You choose how long it is valid (a few years is common).
   SuperSimpleCA has the root sign it, verifies the chain, and switches all future signing
   over to the intermediate automatically.

From this point, issuing and ACME renewals use the intermediate. Nothing changes for your
clients.

## Taking the root offline (optional)

Once the intermediate is doing the work, you can protect the root further:

- **Move it yourself:** copy the encrypted root key to offline storage (a labelled USB drive
  kept somewhere safe) and remove it from the server.
- **Export and remove:** let SuperSimpleCA hand you the encrypted root key to save, then
  delete it from the server.

**This is irreversible if you remove it.** Without the root key you cannot sign a new
intermediate when the current one eventually expires. So:

- Keep more than one offline backup of the exported root key.
- Remember its passphrase (store it in a password manager).

If that makes you nervous, it is perfectly reasonable to leave the encrypted root key on the
machine with strict file permissions. Even just encrypting it is a large improvement over an
unprotected key.

## What each piece signs

- **Root**: signs only the intermediate. Rarely used after setup.
- **Intermediate**: signs all your service certificates, including automatic ACME renewals.
- **Your services**: present their certificate plus the intermediate (the chain), which
  leads back to the root your devices trust.

## Renewing the intermediate later

An intermediate has its own expiry (you chose it). Well before it expires, you bring the root
key back (from your offline backup), create a fresh intermediate, and put the root away again.
SuperSimpleCA warns you as the date approaches.

Next: [[Publish a service]] or [[Maintenance and backups]].
