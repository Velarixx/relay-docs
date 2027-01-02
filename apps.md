# Apps

[Documentation](README.md) › Apps

Lockroom works in any current browser. There is also a desktop app and there are mobile apps. They show the web client of
your own server, so you do not have to install or upgrade anything extra on the server.

| App                          | Where to get it                                                              |
| ---------------------------- | ---------------------------------------------------------------------------- |
| Browser                      | Open your Lockroom's URL. You can also install it as an app from the browser |
| Lockroom Desktop for Windows | The installer linked from [lockroom.nl](https://lockroom.nl)                 |
| Lockroom Desktop for macOS   | The test version linked from [lockroom.nl](https://lockroom.nl)              |
| Lockroom Desktop for Linux   | Coming; use the browser meanwhile                                            |
| Android                      | A preview, with no download yet; use the browser meanwhile                   |
| iPhone and iPad              | Coming to the App Store; use the browser meanwhile                           |

## Lockroom Desktop

Lockroom Desktop shows Lockroom in its own window, with system notifications and the unread count on the app icon. It asks for
your server address the first time (`https://` only, except `localhost`) and opens that server from then on. To use
another one, choose **Lockroom → Change server…** in the menu. If the server does not answer, the app says so, keeps
trying, and lets people choose another server. Only that server's pages may use the app's notifications and badge.

The Windows installer is not code-signed yet, so Windows asks once before running it: choose **More info**, then **Run
anyway**. It installs for the current user. To update, install the newer version over it.

### On a Mac

The test version runs on macOS 13.3 and later, on Macs with Apple silicon and with an Intel processor. It was tested on
macOS 27 only. Apple has not checked it, so your Mac refuses to open it the first time: choose **Done**, then **Open
Anyway** under **System Settings → Privacy & Security**.

Do you still have the old Relay app? Quit it first, move it to the Trash, and then open Lockroom. While Relay is open,
Lockroom closes again without showing a window.

- **The menu bar** is in the language of your Mac, and has an **Edit** menu for undo, copy and paste.
- **Notifications:** your Mac asks once whether Lockroom may send them. Allow it. The unread count on the icon needs this
  too.
- **Downloads** go to your Downloads folder, and the Finder shows them. Lockroom tells you when a download fails.
- **Links** to other websites open in your browser. Links to your own Lockroom open in the same window, because the app has
  only one.
- **Calls and voice messages:** your Mac asks for the microphone and the camera the first time.
- **After an update** your Mac asks again for the microphone, the camera and the Downloads folder.
- **With the window out of sight**, messages keep coming in on macOS 14 and later.

## Mobile apps

The mobile apps are not in the app stores yet. The Android app is a preview: we tested it on an emulated phone, and not
on real phones. This is how the apps work once people have them.

People open the app and enter your server address. The app must be able to reach the
server over HTTPS, with a certificate their devices trust. People can share text, links, photos and files from other
apps to a room they pick. They can use the camera and photo library for uploads and for voice and video messages. They
can accept an invitation with a sign-in provider without leaving the app. On Android 10 and later, downloads go to the
Downloads folder of the phone.

## Passkeys and providers that do not work in the apps

A passkey belongs to the browser and does not work in Lockroom Desktop or the mobile apps, and some sign-in providers
refuse to open there. People can then make [a code in a browser](user-guide.md#sign-in-the-app-with-a-code) and type it
in the app. That sign-in ends when the provider signs the browser out, and the audit log shows each code as
`auth.app_code_made`. You cannot sign in with a [client certificate](identity.md#client-certificates-enterprise) in the
mobile apps either.

## Notifications while the app is closed

**Android (preview):** the app stays connected to your server directly. You do not have to set anything up, nothing goes through
Google, and it also works on a [network without internet](closed-networks.md).

**iPhone and iPad:** notifications travel from your server to the vendor's push gateway and from there to Apple's push
service, because Apple only accepts them from the publisher of the app. To switch this on, set the gateway's URL:

```
PUSH_GATEWAY_URL=<the gateway address published with the apps>
```

- Your server registers itself with the gateway the first time it has something to send, with
  a key it creates for itself. No account or licence is involved.
- The gateway does not store anything it passes on. You decide what Apple sees: **Administration → Messages and files →
  Notification content** chooses between the message text, only who wrote, and only that there is something new (no
  sender, room or text; the person sees the message once they open the app). The same choice applies to browsers,
  Android and emails about unread messages. Text from encrypted rooms is never sent, whatever you choose.
- Without `PUSH_GATEWAY_URL`, or when the gateway cannot be reached, everything in Lockroom still works, except
  notifications for closed apps on iPhone and iPad.

A phone gets a notification for a mention, a direct message or an incoming call, unless its owner is using Lockroom at that
moment. Do not disturb and room settings apply as usual.

**Devices.** Each person sees the phones they are signed in on under **Settings → Devices**
and can sign one out. With the Enterprise device policy, **Administration → Device policy**
lists every phone and tablet with its platform and app version, and can sign any of them out.
[Rules for the mobile app](device-policy.md#rules-for-the-mobile-app) can also require the app lock and
block screenshots, copying and pasting. An administrator can [wipe](device-policy.md#every-device) a
phone or a computer that was lost.

**Managed devices.** Device management software can set the server address for the app, and the keys the server must
show. See [Settings for device management](device-policy.md#settings-for-device-management).
