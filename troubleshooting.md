# Troubleshooting

[Documentation](README.md) › Troubleshooting

The most common problems, what causes them and how to fix them. With Docker Compose, always look at the logs first:
`docker compose logs relay` (or `caddy`, `postgres`).

## Lockroom does not start

- **The log lists settings by name.** Lockroom does not start if a setting is missing or wrong, and says which one. Fix it
  in `.env` (or `relay.env`, or the Helm values) and start again.
- **`/readyz` stays not ready.** Lockroom waits for Postgres and Valkey. Check that both containers are healthy
  (`docker compose ps`) and that `DATABASE_URL` and `VALKEY_URL` point to them.
- **After an upgrade, migrations fail.** The log names the migration. Restore the backup you took
  before upgrading and start the previous version (see the [upgrade guide](upgrade-guide.md)),
  then tell us what the log said.

## The browser cannot reach Lockroom, or warns about the certificate

- **Caddy cannot get a certificate.** The DNS name in `RELAY_DOMAIN` must point to this machine, and ports 80 and 443
  must be open from the internet, so that the certificate authority can check it. `docker compose logs caddy` says what
  failed. Behind a firewall without inbound port 80, use your own reverse proxy and certificate
  ([Install](install.md#behind-a-reverse-proxy-you-already-run)).
- **A warning for `localhost`.** This is normal when you try Lockroom out, because Caddy signs `localhost` itself. Use a
  real name before other people start using it.
- **Pages load but messages do not update live.** A proxy in front of Lockroom does not pass on WebSocket upgrades on
  `/ws`. Let the `Upgrade` and `Connection` headers through.

## People cannot sign in

- **"Too many attempts".** Sign-in is limited per IP address and per account. Wait a minute and try again, or raise the
  `RATE_LIMIT_*` settings ([Install](install.md#settings-from-the-environment)).
- **"Too many wrong attempts".** The account is locked. The person can choose a new password with **Forgot password?**,
  or you can choose **Unlock** under **Administration → Users** ([Passwords and
  locks](identity.md#passwords-and-locks)).
- **The owner set Lockroom up with a provider and cannot get in.** Choose **Sign in with a password**, and use the username
  and the recovery password. Then check **Administration → Single sign-on**. Usually the client secret has expired.
- **The set-up says that you come back at another URL.** Open Lockroom at the URL in `PUBLIC_URL`, or correct `PUBLIC_URL`
  and start Lockroom again.
- **"Your organisation does not sign in here."** The account is from a Microsoft tenant that is not in your list. Add a
  provider for that tenant, or ask the person to choose another account. A guest first has to choose **Sign-in options**
  at Microsoft ([Several organisations at Microsoft](identity.md#several-organisations-at-microsoft)).
- **Nobody can sign in with Microsoft since a second tenant was added.** The registration still only allows one tenant.
  Set **Supported account types** to **Multiple Entra ID tenants**.
- **A person lost their phone, passkey or two-factor device.** After their password they can type a recovery code
  instead of the second step. Each code works once. Somebody without a password first has to choose one with **Forgot
  password?**. Without a recovery code, an admin opens the person under **Administration → Users** and chooses **Reset
  two-factor authentication**, which also removes their passkeys. If the person only had a passkey, the admin then uses
  **Set a password…**.
- **A phone or computer was lost or stolen.** The user can sign it out under **Settings → Devices** in another browser,
  and should change their password. With Enterprise you can also [wipe it](device-policy.md#every-device).
- **No passkey can be added, or none works any more.** Passkeys need `https://` and a name in `PUBLIC_URL`, and people
  must use that same name. If `PUBLIC_URL` changes, everybody has to make new ones.
- **A passkey or provider does not work in the app.** Sign in there with
  [a code from a browser](user-guide.md#sign-in-the-app-with-a-code).
- **The directory does not answer.** People who use their password from the directory cannot sign in until it answers
  again. Others can. These attempts do not count as wrong passwords.
- **Lockroom does not accept how somebody confirms who they are.** **Sign out and sign in again** always works.
- **Single sign-on says there is no account, or that the email is in use.** Press **Try it** next to the provider under
  **Administration → Single sign-on** to see what it sends, and see [how people are matched to
  accounts](identity.md#how-people-are-matched-to-accounts).
- **A directory sync does not deactivate anybody and waits.** See [when many are
  missing](identity.md#when-many-are-missing).
- **Somebody lost a room, or cannot get into one.** A policy may keep them out. **Check a user** on its page under
  **Administration → Access policies** says what is missing. For a room in a [closed team](admin-guide.md#closed-teams),
  they must be in the team.
- **A room in the list has a lock.** Open it, and Lockroom says why it is closed. If it asks for a network, a device or an
  app, the access policy of the room does not let the user in from where they are now. If Lockroom **cannot check your
  access right now**, your outside policy service does not answer or has not approved the user yet. The room opens
  automatically once it does. Go to **Administration → Access policies → Outside policy service** and choose **Try the
  service**. If the service stays unavailable, turn off the policies that use it.
- **"You cannot start a direct message with …"** That person chose this themselves. **"The rules of this workspace do
  not let you …"** comes from a rule under **Administration → Registration and sessions → Direct messages**, or the
  user's role does not have the permission **Start direct messages**.
- **"A Lockroom server of an older version is still running".** Upgrade every server first. A server that crashed still
  counts for another minute and a half.
- **"Lockroom cannot be used from this network".** Network rules (Enterprise) refuse that IP address. If the rules lock out
  an owner too, start Lockroom once with `NETWORK_RULES_RESET=true`, which clears all network rules. Remove the setting
  afterwards.
- **Everyone must accept the terms of use first.** This is intended. Terms of use (Enterprise) block everything else
  until the person accepts them.

## Signing in with a certificate or smart card does nothing

- **The browser does not ask for a card**, and Lockroom says "No certificate was offered". Browsers remember an earlier
  "no". Insert the card, close the browser completely and try again. If the browser still does not ask, the proxy does
  not request a certificate. Check the lines in the proxy and `card-issuers.pem`, which must contain the authority that
  issued the card.
- **The button leads to a page that does not open.** The name in **Separate URL** needs its own DNS record and TLS
  certificate.
- **No card works any more.** The secret in the proxy may not be the one that Lockroom has now. The log then says
  "certificate not looked at". Or the proxy refuses withdrawn cards, and one of its lists is missing or has expired.
- **There is no button in the mobile app.** Cards do not work there.

[When a card does not work](identity.md#when-a-card-does-not-work) explains each message.

## Another application cannot sign in with Lockroom

- **Lockroom says that the URL is not registered here.** The application sent a different return URL than the one in Lockroom.
  Copy it exactly from the application to **URLs to return to** under **Administration → Applications**. Every letter
  matters, and so does a slash at the end. It must start with `https://`, except on the user's own device.
- **The application cannot find Lockroom, or gets 404.** Your proxy does not pass on `/oauth`, or a server of an older
  version still answers.
- **"Your account may not use …"** The user is not in one of the groups under **Who may use it**, or is a guest.
- **It worked until somebody made a new secret.** Fill in the new secret in the application.

## Lockroom does not show in your portal

- **The frame is empty, or the browser says that Lockroom refused to connect.** Add the website under **Administration →
  API access → Websites that may show Lockroom**, with `https://` and without a page after it. The chat widget has a
  separate list. If this is correct, check the headers. The content security policy of the portal must allow Lockroom in a
  frame, and your proxy must not add its own policy.
- **"Lockroom cannot work inside this page".** The portal is on another domain, and browsers then do not keep people signed
  in. Give both a name under the same domain, such as `portal.example.com` and `chat.example.com`.
- **"This sign-in was used already or took too long".** A ticket works once, within a minute. The portal must ask for a new
  one each time the page loads.
- **The portal gets no ticket.** `not_allowed` means that the user is an administrator or may not use the application,
  or that **May sign users in to an embedded Lockroom** is off. You also get `person_not_found` for an email address that
  was never confirmed.
- **Something opens in a separate window.** This is intended. Signing in, administration and changing a password never
  happen in a frame.

See [Lockroom in your own portal](sign-in-with-lockroom.md#lockroom-in-your-own-portal).

## Too many requests

- **The app says "Too many requests" and then continues.** The user reached a limit under **Administration → API
  access**. What they sent is not lost. **Refused in the last hour** on that page shows who reached a limit.
- **Everybody is stopped at once.** They share one IP address. If it belongs to your office, add it to
  **IP addresses without a limit**. If it belongs to your proxy, set `TRUST_PROXY` ([Behind a reverse
  proxy](install.md#behind-a-reverse-proxy-you-already-run)).
- **A script gets `429`.** It has to wait, as [the API guide](api-guide.md#too-many-requests) explains, or needs a
  higher limit per access token.

You can always change the limits in a browser, because the limits do not stop people who may change this page.

## Mail does not arrive

Use **Administration → Email → Send test email** to see the mail server's answer. If Lockroom cannot send mail,
**Administration → Overview** also says since when and why. Check `SMTP_URL` (user, password, port 587 or 465) and that
`MAIL_FROM` is an email address that your mail server may send from. Check the spam folder, and your domain's SPF and
DKIM records.

A mailbox at Microsoft 365 no longer accepts a password. See [Mail through Microsoft 365](microsoft-365.md).

## Calls do not connect

Look at **Administration → Calls**. Failed joins mean that browsers could not reach LiveKit.

- Ports 7881/tcp and 7882/udp must be open from where people are, and LiveKit must announce an
  IP address they can reach ([Calls and meetings](calls.md#call-quality-firewalls-and-turn)).
- Calls work inside your network but not from outside: the router must forward the ports to the machine ([Behind a
  router](calls.md#behind-a-router)). A tunnel does not carry audio and video ([Behind a
  tunnel](calls.md#behind-a-tunnel)).
- Calls work from outside but not inside your network: your router may not let people there reach its public IP address
  ([Behind a router](calls.md#behind-a-router)).
- Calls worked until your public IP address changed: run `docker compose --profile calls restart livekit`, or change
  `LIVEKIT_NODE_IP` first if you set it.
- The ports are open but nothing arrives: the machine's own firewall can block them without a message. On a Mac or
  Windows PC, allow the program that runs your containers.
- Calls connect but are not stable, and **Settings → Devices → Test your connection** says that **Direct over UDP** does
  not work: check that port 7882 is open for UDP and not only for TCP, and that your container software passes UDP on.
- LiveKit keeps restarting and its log says `could not resolve external IP`: this machine cannot
  reach the internet, so set `LIVEKIT_NODE_IP` ([Without internet](calls.md#without-internet)).
- On strict office networks, turn on LiveKit's TURN server on port 443.
- No call button at all: `LIVEKIT_URL`, `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` are not set.

## An answer to a customer did not arrive

- **It says "Not delivered".** The line gives the reason, and shows **Send again** if that can help. If the service or
  mail server was away, Lockroom already retried for about a quarter of an hour ([When an answer does not
  arrive](livechat-channels.md#when-an-answer-does-not-arrive)).
- **It says that it is not certain.** The connection was lost halfway. Ask the customer, or send the answer again. They
  may then get it twice.
- **Every answer on one channel fails.** Look at **Customer conversations → Set-up → Channels**: the list shows what the
  service answered. Usually an access token has expired. Enter a new one with **Edit**.
- **The service only refuses files.** WhatsApp, SMS and the others download files from your Lockroom server. `PUBLIC_URL`
  must be a URL they can reach from the internet.
- **The channel cannot reach your own server.** Add its host name under **Internal hosts integrations may call**.
- **No mail is sent at all.** See [Mail does not arrive](#mail-does-not-arrive). An inbox without an SMTP URL uses that
  same mail server.

## A mailbox for customers refuses

Lockroom signs in before it saves an inbox, and says which part failed:

- **The username or password is not accepted.** Write an `@` in the username as `%40`, and also encode other special
  characters. Some providers need an app password. Microsoft 365 does not accept a password, so [connect
  it](microsoft-365.md). Lockroom cannot read other mailboxes that need OAuth. Forward their mail to a mailbox with IMAP.
- **The host cannot be reached.** The IMAP URL usually starts with `imaps://` and ends with port 993. If the mail server
  is inside your own network, allow it under **Internal hosts integrations may call**.
- **Lockroom already reads the mailbox.** It belongs to another inbox, or is used for answers to notification email under
  **Administration → Email**. Each needs its own mailbox.
- **The certificate is not trusted.** The name in the URL must be the name on the certificate.
- **It works, but one mail does not come in.** The list of channels shows its subject. The mail may be larger than 35
  MB, come through a mailing list or be an automatic answer ([What is not taken
  in](livechat-channels.md#what-is-not-taken-in)).
- **Mail is read somewhere else.** Lockroom only takes in unread mail. If another program opens the mailbox first, that
  mail is no longer unread.

## A customer waits and nobody hears it

- **Is anybody available?** Lockroom only tells agents who are **Available**, are in that department and can take another
  customer. Look under **Customer conversations → Set-up → Agents**. Agents do not hear anything if their presence is
  Busy, if they paused notifications or during their quiet hours.
- **Do they have the role?** Somebody without **Customer service** is not an agent.
- **Does the browser play sound?** Most browsers do not play sound until you click something on the page. You can choose
  the sound under **Settings → Notifications**, and let it repeat.
- **Nobody gets customers automatically.** The department is set to **Agents pick from the queue**. Choose another way
  under **Customer conversations → Set-up → Departments**.
- **Customers get a form instead of the chat.** You are closed, or too many customers are waiting. Check the business
  hours, their time zone, and **Maximum queue length**.
- **The widget is not there.** The website must be in the list under **Websites that may show the widget**, with
  `https://` and exactly as in the browser. The content security policy of the website must also allow your Lockroom
  server.
- **A visitor cannot be called.** Calls need a media server, and the visitor must be on your website at that moment.

## The mobile app does not trust the server

If every phone says "This server cannot be trusted now", you pinned the keys of your server and it does not show any of
them. Usually the certificate was renewed with a new key. Put back the certificate with the old key, and the phones
connect again. [When a phone refuses the server](device-policy.md#when-a-phone-refuses-the-server) explains what to do
if that key is gone, if only one phone has the problem, or if the app says "Lockroom cannot check this server now".

## Notifications do not reach the mobile apps

A phone stays quiet while its owner is using Lockroom, with Do not disturb, and for rooms that are set to silent. If none
of these is the cause:

- **Android:** look under **Settings → Notifications** in the app. It says whether the app is connected to your server
  and whether Android lets it keep running. If phones are never connected, a proxy in between is blocking the connection
  ([Install](install.md#behind-a-reverse-proxy-you-already-run)).
- **iPhone and iPad:** `PUSH_GATEWAY_URL` must be set ([Apps](apps.md#notifications-while-the-app-is-closed)).

## Notifications do not reach a browser

**Settings → Notifications** says what the problem is. If the browser does not trust the certificate, there are no
notifications, even after somebody accepted the warning ([Certificates](closed-networks.md#certificates)). Without
internet, they only arrive while Lockroom is open.

## A restore lost secrets

If people can sign in after a restore, but mail, single sign-on or two-factor does not work, Lockroom was started with a
different `SECRET_KEY` than that of the backup. Start it again with the original key.

## Enterprise features are missing

- **Administration → Licence** shows whether a licence is installed, until when, and for how many seats. If a licence
  expires or is removed, the Enterprise features are turned off. Everything made with them is kept and comes back with a
  valid licence.
- A subscription checks in with the licence server. A server without internet access needs an offline key
  ([Licensing](licensing.md)).

## Still stuck

See [Support](support.md) for where to ask, and what to include.
