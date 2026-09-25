# Trust the root certificate

This is the step that makes browser warnings disappear. You install your CA's **root
certificate** onto each device once. After that, every certificate your CA signs is
trusted on that device.

You only ever install the **root certificate** (a public file). You never install the root
**key** (the secret). SuperSimpleCA only lets you download the certificate for this
purpose.

## Step 1: download the root certificate

In the SuperSimpleCA dashboard, go to the **Install CA** (or **CA**) page and download the
root certificate. It is usually a file ending in `.pem` or `.crt`. If you use an
intermediate (see [[Two tier CA]]), installing the **root** is what matters; the intermediate
is delivered automatically by your services as part of the chain.

Now install that file on each device using the matching guide below.

## Windows

1. Double-click the `.crt` file.
2. Click **Install Certificate**.
3. Choose **Local Machine** (applies to all users) and click Next. Approve the admin
   prompt.
4. Select **Place all certificates in the following store**, click **Browse**, and choose
   **Trusted Root Certification Authorities**.
5. Click Next, then Finish. Accept the security prompt.
6. Restart the browser. Chrome and Edge use this store automatically. Firefox has its own
   store (see below).

## macOS

1. Double-click the `.pem`/`.crt` file to open **Keychain Access**, importing into the
   **System** keychain (or **login** for just your user).
2. Find the certificate in Keychain Access, double-click it, expand **Trust**, and set
   **When using this certificate** to **Always Trust**.
3. Close the window and enter your password to save.
4. Restart the browser. Safari and Chrome use the system keychain. Firefox does not (see
   below).

## iOS / iPadOS

1. Email the `.crt` to yourself or host it somewhere you can reach on the device, and open
   it. iOS says a profile was downloaded.
2. Go to **Settings > General > VPN & Device Management**, tap the downloaded profile, and
   tap **Install**.
3. Then go to **Settings > General > About > Certificate Trust Settings** and turn **on**
   full trust for your CA. This second step is required, or the certificate will not be
   trusted.

## Android

Android varies by version and vendor, but generally:

1. Copy the `.crt` to the device.
2. Go to **Settings > Security > Encryption & credentials > Install a certificate > CA
   certificate** (wording varies).
3. Select the file and confirm.

Note: modern Android apps do not automatically trust user-installed CAs; browsers like
Firefox do, and Chrome usually does for user CAs with a warning. This is an Android design
choice, not a SuperSimpleCA limitation.

## Linux (system-wide)

On Debian/Ubuntu:

```bash
sudo cp your-ca.crt /usr/local/share/ca-certificates/your-ca.crt
sudo update-ca-certificates
```

On Fedora/RHEL:

```bash
sudo cp your-ca.crt /etc/pki/ca-trust/source/anchors/your-ca.crt
sudo update-ca-trust
```

This makes command-line tools like `curl` and `wget` trust your CA too.

## Firefox (all platforms)

Firefox keeps its **own** trust store and ignores the system one by default.

1. Open **Settings**, search for **Certificates**, and click **View Certificates**.
2. Go to the **Authorities** tab and click **Import**.
3. Select your root `.crt`, tick **Trust this CA to identify websites**, and click OK.

Tip: in a managed or enterprise setup you can tell Firefox to use the system store, but
importing directly is simplest at home.

## Test it

Visit one of your services that already uses a certificate signed by your CA (or issue one
first via [[Issue your first certificate]]). The padlock should appear with no warning. If
you still see a warning, see [[Troubleshooting and FAQ]].

Next: [[Issue your first certificate]].
