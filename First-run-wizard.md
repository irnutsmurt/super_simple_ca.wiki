# First run wizard

The very first time you open SuperSimpleCA on a brand-new install, it offers a guided
walkthrough that creates your certificate authority for you. You can accept the
walkthrough or skip it and do things manually later. This page explains each step in plain
language so you know what you are agreeing to.

If you skip the wizard, you can still create the CA from the dashboard; the same choices
apply.

## Step 1: "Want a hand setting this up?"

The wizard offers to walk you through creating your CA. Choose the walkthrough if this is
your first time. You can dismiss it and it will not nag you again.

## Step 2: Create the root

This creates your certificate authority's master credential, the **root** (see
[[Concepts for beginners]]). You will be asked for some details:

- **Common Name**: a human-friendly name for your CA, for example `Example Homelab CA`.
  This is just a label; it does not have to be a real domain.
- **Organization, and so on**: optional descriptive fields. Defaults are fine.
- **A passphrase** (recommended): a password that encrypts the root key so that even
  someone with the file cannot use it without the passphrase. Type a strong one and store
  it somewhere safe, like a password manager. If you lose it, you cannot use the root key.

When you finish, SuperSimpleCA generates the root key and the root certificate.

## Step 3: Create an intermediate (recommended)

The wizard then offers to create an **intermediate** (see [[Two tier CA]]). Here is the
plain-language reason to say yes:

- The root is powerful and should be kept offline and safe.
- But automatic renewal (ACME) needs something that can sign **without a human typing a
  passphrase**.
- The intermediate solves this: the root signs the intermediate once, and from then on the
  intermediate does the everyday signing automatically, while the root can be locked away.

You choose how long the intermediate is valid for. A few years is common. Your devices keep
trusting the same root, so you never have to reinstall anything on them when you use an
intermediate.

If you are not ready for this, you can skip it and add it later from
Settings, but for hands-off renewal it is the recommended path.

## Step 4: Take the root offline (optional, and irreversible if you remove it)

Once the intermediate exists, the wizard offers to move your root key somewhere safe:

- **Option A: move it yourself.** You copy the root key to safe offline storage (like a
  labelled USB flash drive kept in a drawer) and remove it from the server yourself.
- **Option B: export and remove.** SuperSimpleCA hands you the encrypted root key to save,
  then deletes it from the server.

**Read this carefully.** If you remove the root key and lose your saved copy, you cannot
ever sign a new intermediate again. Store the exported file offline and safely, and do not
rely on a single copy. If you are unsure, you can leave the root key where it is; simply
having a passphrase on it is already a big improvement.

Many home users are fine leaving the encrypted root key on the machine with strict file
permissions. Removing it is the most secure option but demands good backups.

## Step 5: Turn on HTTPS for the dashboard (optional)

Finally, the wizard offers to give SuperSimpleCA's own web dashboard a certificate from
your new CA, so you reach it at `https://...` with a padlock instead of plain `http://`.

Important advice shown here: an IP address works, but giving SuperSimpleCA a **DNS name**
(for example `ca.example.com`) is strongly recommended. You create that name on your local
DNS (Pi-hole, Unbound, or your router). A name is stable, whereas IP-only setups are more
fragile. See [[HTTPS for the web UI]] for the full walkthrough.

## Done

Your CA now exists. Next, make your devices trust it: [[Trust the root certificate]].
Then issue your first certificate: [[Issue your first certificate]].
