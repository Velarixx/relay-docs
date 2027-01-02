# Device policy

[Documentation](README.md) › Device policy

Enterprise workspaces can set rules for the devices that people sign in from, under **Administration → Device policy**.
Lockroom checks the rules every time someone signs in, including after a second factor and through single sign-on. People
who are already signed in stay signed in.

## Rules

- **Allowed device types:** web browsers, the desktop app, phones and tablets. Lockroom reads the kind of device from the
  browser's user agent, and the desktop app tells Lockroom what it is. Somebody can fake this, so it helps against mistakes
  but does not stop an attacker. You cannot save a policy that excludes the device you are using. Up to version 0.3.4,
  Lockroom Desktop counted as a web browser. See [what to do before you
  upgrade](upgrade-guide.md#before-the-upgrade-to-040).
- **Maximum devices per user:** 0 means no limit. A device counts as long as somebody is signed in on it. Above the
  limit, the person must first sign out on another device. If they lost a device, they can ask an administrator to sign
  them out everywhere.
- **Email confirmation for new devices:** the first sign-in from a browser or app sends the person a link. After they
  open the link and confirm, they have to sign in again. The device then stays confirmed. This needs a mail server. The
  device on which an account was created is trusted from the start. People without an email address who sign in through
  a provider can use their first device, and need an administrator for the next one.

## Rules for the mobile app

For Lockroom on Android, iPhone and iPad there are more rules, under **Mobile app** on the same page:

- **App lock with fingerprint, face or passcode:** each time people return to the app, they have to unlock it with what
  their device offers before they see anything. The list of recent apps then shows an empty screen instead of Lockroom. On
  a phone without a screen lock, Lockroom stays closed and asks the user to set one. Without this rule, people can still
  turn the lock on themselves.
- **Block screenshots and screen recording:** people cannot capture the app's screen, and it is hidden in the list of
  recent apps.
- **Refuse rooted and jailbroken devices:** the app reports whether the device's own protections were removed. Lockroom
  signs such a device out and says why.
- **Block copying out of the app:** people cannot select, copy or drag out text, pictures and links.
- **Block pasting into the app:** people cannot paste or drop anything into the app, and other apps cannot share to
  Lockroom. They can still attach a file and take a photo.

If somebody tries to copy or paste, the app says that the workspace turned it off. These two rules do not stop someone
who retypes text, takes a photo of the screen or downloads a file. They also do not stop a keyboard with its own
clipboard. Under [File rules](admin-guide.md#file-rules) you set which files people may open and download.

If the app cannot reach the server, it uses the last rules it received.

The list **Mobile apps signed in** below the rules shows every phone and tablet with its owner, platform, app version
and when it was last used. **Sign out** ends that app's session and stops its notifications. The rules for copying,
pasting and the keys below need version 0.4.0 of the app or later. An older app only applies the rules for copying and
pasting in part and does not check keys. The list says so next to it.

These rules run on the device, and the app reports to the server. A modified app could ignore them or report something
false. They work for ordinary devices, but do not replace device management if you are required to have it.

We tested these rules in the iOS simulator, and only partly on Android. We did not test them on real phones. They
apply to everybody at once, so turn them on at a quiet moment and check a few phones right away.

## Keys of the server

With **Keys of the server**, on the same page, the mobile app only connects to a server that shows a key you pinned.
This is called certificate pinning, or key pinning. It stops an attacker on the network who has a certificate for your
server's name that a phone trusts, but does not have your key.

With a wrong key, the app stops working on every phone. Leave the list empty if nobody will maintain the keys. The app
then checks the certificate as a browser does. We tested this in the iOS simulator, but not on Android or on real
phones. If you have device management, first give the keys to a few phones with
[`serverPins`](#settings-for-device-management).

### Choose the keys

You need 2 to 10 keys: one that is in use now, and a spare. People must reach Lockroom over https.

1. Decide which key you pin:
   - **The key of your server.** Pin this one if you can keep it when the certificate is renewed. Many tools make a new
     key each time. Certbot keeps it with `--reuse-key`. For Caddy, which the Docker Compose set-up uses, see
     [Install](install.md#when-the-mobile-app-checks-the-key-of-your-server). cert-manager on Kubernetes makes a new one
     since its version 1.18, unless you set `rotationPolicy: Never` under `privateKey` of the Certificate.
   - **The key of the issuer.** Pin this one if your organisation has its own certificate authority. A public one, such
     as Let's Encrypt, can start to sign with another key without telling you.
2. Make the spare, and keep the file `spare.key` away from the server. If you ever lose the key in use, request a certificate
   with this one:

   ```
   openssl ecparam -name prime256v1 -genkey -noout -out spare.key
   openssl pkey -in spare.key -pubout -outform DER | openssl dgst -sha256 -binary | base64
   ```

   The second line prints what Lockroom needs: 44 characters, ending in `=`.

3. Under **Keys of the server**, choose **Read from the server**. Lockroom connects to its own server address and shows the
   certificates that phones get. Choose **Add** next to the one you want to pin.
4. Add the line of the spare below it, and choose **Save changes**.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/server-keys-dark.png" />
  <img src="images/server-keys-light.png" alt="Keys of the server with two keys, a message that one of them is in use now, and below them the certificates that Lockroom read from the server" width="860" />
</picture>

</div>

Lockroom refuses a list without a key that is in use now. If it cannot read its own certificate, for example because the
server cannot reach its own public URL, it asks you to tick **I have checked these keys myself**. This command prints
the key of a certificate file:

```
openssl x509 -in cert.pem -pubkey -noout | openssl pkey -pubin -outform DER | openssl dgst -sha256 -binary | base64
```

A phone gets the keys once its user has signed in. From then on it checks the server before it sends anything. If it
should also check the very first connection, set the keys with [device management](#settings-for-device-management).

### Renew the certificate

If the pinned key stays the same, you do not have to do anything. The Android app may reload its page once after a
renewal. Nothing on the phone is lost. If the key changes:

1. Add the new key to the list, before you use the certificate.
2. Wait until every phone has opened Lockroom once. **Mobile apps signed in** says when each was last used.
3. Put the new certificate on the server.
4. Remove the old key from the list. If the spare is now in use, add a new spare.

### When a phone refuses the server

| What the app says                     | What it means                                                                                           |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| This server cannot be trusted now     | The server showed a key that is not on the list, or somebody on this network intercepts the connection. |
| Lockroom cannot check this server now | The server does not answer. The app keeps trying.                                                       |

If only one phone has this problem, first try another network. If all phones have it, the key on the server changed:

- **Put the certificate with the old key back.** The phones connect again.
- **If the old key is gone**, change the list, or empty it. Phones that already refuse the server do not receive that
  change. On each of them, choose **Connect to another server** and type the same server address again. The app then
  forgets the old keys. If the keys came from device management, change them there.

Without a network, an Android phone still opens what it saved of Lockroom, and an iPhone waits. On an iPhone, a server on
the same network as the phone also needs the permission under Settings → Privacy & Security → Local Network. Device
management cannot give this permission.

### What you hear

Lockroom reads its own certificate once a day. If a pinned key is no longer in use, everybody who can change the settings
of the workspace gets one email. If another key is still in use, the app keeps working, and the email asks you to add a
new spare. If no key is in use, the email says that the app has stopped connecting. If Lockroom cannot read its
certificate, it does not send an email, and the log of the server says `the keys of the mobile apps were not checked`.

### What the keys do not cover

- Browsers and Lockroom Desktop.
- The pages of a sign-in provider, and the media server of calls.
- On Android, a page that is open while the phone changes to another network, until the app has checked the server
  again.

## Settings for device management

Device management software can give the mobile app two settings, through managed app configuration:

| Key          | Value                                                                                                                 |
| ------------ | --------------------------------------------------------------------------------------------------------------------- |
| `serverUrl`  | Your server address, such as `https://chat.example.com`. The app connects without asking.                             |
| `serverPins` | The keys the server may show, with spaces or commas between them. They replace the keys under **Keys of the server**. |

If you change `serverUrl`, the app switches to the new server the next time it starts or comes to the front. Copy the
keys carefully. If the only key has a typing mistake, the app cannot open any server.

## Every device

**Administration → Devices** lists every browser and app that users are signed in with. You can search for a user, a
device or an IP address. In the menu of a row:

- **Sign out** signs the user out there at once and stops the notifications.
- **Sign out and wipe** also removes what Lockroom stores there: drafts, the keys for encrypted messages and settings. This
  affects everybody who uses Lockroom in that browser, and each of them gets an email.
- **Approve this device** is for [access policies](admin-guide.md#from-where) that ask for a device
  approved by an administrator.

A wipe happens when the device next reaches the server. Until then it says **Waits to be wiped**, and nobody can sign in
there. The session itself ends at once, so the device does not get anything new. Somebody who has the device can keep it
offline, so if it was stolen, also change the password of its user. As long as the wipe waits, you can stop it with
**Cancel the wipe**.

Another administrator must approve your own device, or cancel a wipe of it that somebody else asked for. An owner can
do both. Only an owner can sign out or wipe a device of an owner.

### What a wipe does and does not reach

From version 0.4.0 on, the mobile and desktop apps also delete what the app itself stores and forget the server. They
then ask for a server address, as if they were just installed. Older apps only remove what Lockroom's page stores.

A wipe does not reach:

- a device that stays offline, a browser whose cookies were deleted, and an app that somebody modified
- files that somebody downloaded, such as those in the Downloads folder of a phone or computer
- notifications that were shown before, emails, and what was copied or photographed
- the app itself, which stays installed
- the account and the messages on the server. When the user signs in again, encrypted rooms ask for the backup
  passphrase

To empty the whole phone, use your device management.

## New devices by email

Users get an email when their account is used on a new device, also without a licence. You can turn this off with
**Email people about a new device** under **Administration → Registration and sessions**. For the same browser in the
same place, they get at most one email in 30 days. If its IP address keeps changing, they get one a week after the first
five. There are at most five a day about one place and ten a day for one user. Lockroom does not send an email for a device
that was in use before the update.

## How devices are recognised

Lockroom gives each browser or app a long-lived, HTTP-only cookie and stores only a hash of it. If somebody clears the
cookies, the browser becomes a new device. Signing in again on the same device replaces that device's earlier session.

## Without a licence

If the licence expires or no longer includes device policy, the rules stop applying, including those for the mobile app
and the keys of the server. A phone receives this the next time it connects. Lockroom keeps the saved policy for when the
licence is renewed. A waiting wipe is still carried out. The page **Devices** then only shows waiting wipes and
approvals, so that you can cancel them.
