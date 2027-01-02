# Networks without internet

[Documentation](README.md) › Networks without internet

Lockroom also runs on a network without any connection to the internet. [Security and data
flows](security.md#running-without-internet-access) explains how to set up the server there. This page is about the
phones and computers on that network, and mostly about notifications.

## What works on which device

| Device                                          | Notifications on a network without internet | What it needs                                         |
| ----------------------------------------------- | ------------------------------------------- | ----------------------------------------------------- |
| Android phone with the Lockroom app (preview)   | Also while the app is closed                | Your server within reach: Wi-Fi, mobile data or VPN   |
| Computer with Lockroom Desktop                  | While its window is open or minimised       | Nothing more                                          |
| Computer with Lockroom installed from a browser | While Lockroom is open                      | [Start it at sign-in](#lockroom-on-managed-computers) |
| Browser tab                                     | While the tab is open                       | A certificate that the browser trusts                 |
| iPhone and iPad                                 | While Lockroom is open                      | No way yet while Lockroom is closed                   |

Browsers, iPhones and iPads only accept notifications for a closed app through their maker's own service, which is on
the internet. The Android app does not need such a service, because it stays connected to your server directly. Email
about unread messages works everywhere, through your own mail server.

The Android app is a [preview](apps.md#mobile-apps). It has no download yet, and we have not tested it on real phones.
Until then, people with an Android phone can use Lockroom in the browser.

**Settings → Notifications** tells each user what works on the device they are using.

## Certificates

Every device must trust the certificate of your server. Clicking past the browser's warning is not enough, because the
browser then blocks the part of Lockroom that shows notifications. Lockroom tells users so in their settings, and
administrators on the overview of Administration.

If your certificate comes from your own authority, install the certificate of that authority on every device. Caddy uses
its own authority when it cannot use a public one, for example for a name that ends in `.internal`. To get it from the
Compose file:

```
docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt .
```

| Device          | Where the authority goes                                                                                                           |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Windows         | **Trusted Root Certification Authorities**, with a group policy                                                                    |
| Mac             | A profile from device management, or the System keychain                                                                           |
| iPhone and iPad | A profile from device management. Installed by hand, also switch it on under **Certificate Trust Settings**                        |
| Android         | A profile with a trusted certificate. The Lockroom app accepts the authorities that the owner or the organisation put on the phone |
| Firefox         | It has its own list. The policy `Certificates` with `ImportEnterpriseRoots` makes it use the one of the computer                   |

With Enterprise, also [pin the keys of your server](device-policy.md#keys-of-the-server). The mobile app then connects
only to your server, whichever authorities the phone trusts.

## Android phones

The app is a preview with no download yet. This is what you can prepare for.

- **Hand out the app** through your device management, as a private app, if the phones do not have Google Play. You can
  also set the [server address and its keys](device-policy.md#settings-for-device-management) there.
- **Notifications:** Android asks for permission once. Device management can also grant it:
  `android.permission.POST_NOTIFICATIONS`.
- **Running in the background:** each user turns on **Let Lockroom keep running** under **Settings → Notifications**.
  Otherwise messages can arrive minutes late while the phone sleeps. Android has no general policy for this. On Samsung, put
  `nl.velarix.lockroom` on the **Battery optimization allowlist** of Knox.
- **The silent notification "Lockroom stays connected"** is there because the app stays connected. Users can hide it in
  their phone's settings.
- **When a sign-in ends,** notifications on that phone stop too. One last notification tells the user. Keep this in mind
  when you choose how long users stay signed in, under **Administration → Registration and sessions**.
- **Your own proxy** must let the connection through:
  [Behind a reverse proxy](install.md#behind-a-reverse-proxy-you-already-run).

## Lockroom on managed computers

Edge and Chrome can install Lockroom from your server and start it when somebody signs in to the computer. Set these
policies and fill in your own server address:

| Policy                                                                  | Value                                                                                                      |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `WebAppInstallForceList`                                                | `[{"url":"https://chat.example.com/","default_launch_container":"window","create_desktop_shortcut":true}]` |
| `WebAppSettings`                                                        | `[{"manifest_id":"https://chat.example.com/","run_on_os_login":"run_windowed"}]`                           |
| `NotificationsAllowedForUrls`                                           | `["https://chat.example.com"]`                                                                             |
| `SleepingTabsBlockedForUrls` (Edge), `TabDiscardingExceptions` (Chrome) | `["https://chat.example.com"]`. Keeps Lockroom active in the background                                    |

In Firefox, the policy `Permissions` with `Notifications` and `Allow` gives the permission.

Try this on one computer first. We tested it with Chromium on Linux. The rest comes from the browser makers'
documentation.

## A network that lets a few things out

If your network can reach the makers' services, notifications also work on iPhones and in closed browsers. Under
**Administration → Messages and files**, set **Notification content** to **Only that there is something new**. Then
allow connections to these:

| For                     | From the device                                                                                                                                                                     | From the server                     |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Chrome                  | `mtalk.google.com`, `mtalk4.google.com`, `alt1-mtalk.google.com` to `alt8-mtalk.google.com`, `android.apis.google.com`, `android.clients.google.com`, on ports 443 and 5228 to 5230 | `fcm.googleapis.com`                |
| Edge                    | `*.wns.windows.com`, `login.live.com`                                                                                                                                               | `*.notify.windows.com`              |
| Firefox                 | `push.services.mozilla.com`                                                                                                                                                         | `updates.push.services.mozilla.com` |
| Safari, iPhone and iPad | `*.push.apple.com`, on ports 443, 80, 5223 and 2197                                                                                                                                 | `*.push.apple.com`                  |

The mobile app for iPhone and iPad also needs the [push gateway](apps.md#notifications-while-the-app-is-closed). The
makers can change these names. We last checked their pages on 2 January 2027.

## What we tried

- The server and Chromium on a network without internet access: signing in, messages, calls and notifications.
- The Android app on an emulated phone with Android 16 and no Google services. Messages and calls came in with the app
  closed. Messages also came in after an hour of sleep, a restart and a time without a network. We have not tried it on
  real phones.
