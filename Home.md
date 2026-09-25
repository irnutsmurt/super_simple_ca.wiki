# SuperSimpleCA Wiki

Welcome. This wiki is a plain-language, step-by-step guide to running your own
certificate authority at home with SuperSimpleCA. It assumes **no prior knowledge**
of certificates, Docker, or the Linux command line. Where a technical word shows up,
it is explained the first time it is used, and there is a full glossary in
[[Concepts for beginners]].

## What you will be able to do

- Run your own private certificate authority (a "CA") on your home network.
- Give your home services (Pi-hole, Proxmox, Home Assistant, a NAS, and so on) real
  HTTPS with a padlock in the browser, instead of scary "Not secure" warnings.
- Have certificates **renew themselves automatically** so you never touch them again.

## Pick your path

New here? Read these two short pages first, then follow the numbered steps.

1. [[What is SuperSimpleCA]] - what this is and why you would want it.
2. [[Concepts for beginners]] - the handful of words you will see everywhere, explained simply.

Then install it (choose one):

- [[Install with Docker]] - easiest if you already run containers, or want a clean, self-contained setup.
- [[Install bare metal]] - runs directly on a Linux machine using Python.

Then set it up:

3. [[First run wizard]] - create your certificate authority.
4. [[Trust the root certificate]] - teach your computers and phones to trust it (this is what removes the warnings).
5. [[Issue your first certificate]] - make a certificate for one of your services.

Then automate and operate:

- [[Auto renewal with ACME]] - let services like Caddy and Proxmox request and renew certificates on their own.
- [[Two tier CA]] - the recommended, more secure layout for hands-off renewal.
- [[Publish a service]] - create a DNS name and a reverse-proxy route in one step.
- [[HTTPS for the web UI]] - serve SuperSimpleCA's own dashboard over HTTPS.
- [[Maintenance and backups]] - renewals, revocation, and what to back up.
- [[Settings reference]] - every setting in the dashboard, explained.
- [[Troubleshooting and FAQ]] - common problems and answers.

## A note on safety

SuperSimpleCA is designed for a **home or lab network**. The web dashboard refuses
connections from the public internet on purpose. Keep an offline backup of your
"root key" (explained in [[Concepts for beginners]]); it is the one thing you cannot
recreate.
