# Troubleshooting

[Documentation](README.md) › Troubleshooting

The most common problems, what causes them and how to fix them. With Docker Compose, the first
place to look is always the logs: `docker compose logs relay` (or `caddy`, `postgres`).

## Relay does not start

- **The log lists settings by name.** Relay refuses to start with a missing or wrong setting and
  says which one. Fix it in `.env` (or `relay.env`, or the Helm values) and start again.
- **`/readyz` stays not ready.** Relay waits for Postgres and Valkey. Check that both containers
  are healthy (`docker compose ps`) and that `DATABASE_URL` and `VALKEY_URL` point at them.
- **After an upgrade, migrations fail.** The log names the migration. Restore the backup you took
  before upgrading and start the previous version (see the [upgrade guide](upgrade-guide.md)),
  then tell us what the log said.

## The browser cannot reach Relay, or warns about the certificate

- **Caddy cannot get a certificate.** The DNS name in `RELAY_DOMAIN` must point at this machine,
  and ports 80 and 443 must be open from the internet, so the certificate authority can check it.
  `docker compose logs caddy` says what failed. Behind a firewall without inbound port 80, use
  your own reverse proxy and certificate ([Install](install.md#behind-a-reverse-proxy-you-already-run)).
- **A warning for `localhost`.** Expected on a trial: Caddy signs `localhost` itself. Use a real
  name for people to use.
- **Pages load but messages do not update live.** A proxy in front is not passing WebSocket
  upgrades on `/ws`. Allow `Upgrade` and `Connection` headers through.

## People cannot sign in

- **"Too many attempts".** Sign-in is limited per IP address and per account; wait a minute and try again,
  or raise the `RATE_LIMIT_*` settings ([Install](install.md#settings-from-the-environment)).
- **"Too many wrong attempts".** The account is locked. The person chooses a new password with
  **Forgot password?**, or you choose **Unlock** under **Administration → Users**
  ([Passwords and locks](identity.md#passwords-and-locks)).
- **A person lost their phone, passkey or two-factor device.** After their password they type a
  recovery code, once each, in place of the second step. Somebody without a password chooses one
  with **Forgot password?** first. Without a recovery code, an admin opens them under
  **Administration → Users** and chooses **Reset two-factor authentication**, which removes their
  passkeys too. Somebody who had only a passkey then needs **Set a password…**.
- **No passkey can be added, or none works any more.** Passkeys need `https://` and a name in
  `PUBLIC_URL`, and people must use that same name. After `PUBLIC_URL` changes, everybody makes new
  ones.
- **A passkey or provider does not work in the app.** Sign in there with
  [a code from a browser](user-guide.md#sign-in-the-app-with-a-code).
- **The directory does not answer.** People with a password of the directory cannot sign in until it
  does; others can. These attempts do not count as wrong ones.
- **Relay does not take the way somebody confirms.** **Sign out and sign in again** always works.
- **Single sign-on says there is no account, or that the email is in use.** Press **Try it** beside
  the provider under **Administration → Single sign-on** to see what it sends, and see
  [how people are matched to accounts](identity.md#how-people-are-matched-to-accounts).
- **A directory sync deactivates nobody and waits.** See
  [when many are missing](identity.md#when-many-are-missing).
- **Somebody lost a room, or cannot get into one.** A policy may keep them out: **Check a user** on
  its page under **Administration → Access policies** says what is missing. In a
  [closed team](admin-guide.md#closed-teams), they have to be in the team.
- **"A Relay server of an older version is still running".** Upgrade every server first. One that
  broke off counts for another minute and a half.
- **"Relay cannot be used from this network".** Network rules (Enterprise) refuse that IP address.
  An owner locked out by them starts Relay once with `NETWORK_RULES_RESET=true`, which clears all
  network rules, and removes the setting afterwards.
- **Everyone must accept the terms of use first.** Terms of use (Enterprise) block everything else
  until accepted; this is by design.

## Mail does not arrive

Use **Administration → Email → Send test email**; it shows the mail server's
answer. Check `SMTP_URL` (user, password, port 587 or 465) and that `MAIL_FROM` is an email address
your mail server may send for. Check the spam folder, and your domain's SPF and DKIM records.

## Calls do not connect

Look at **Administration → Calls**: failed joins mean browsers could not reach LiveKit.

- Ports 7881/tcp and 7882/udp must be open from where people are, and LiveKit must announce an
  IP address they can reach ([Calls and meetings](calls.md#call-quality-firewalls-and-turn)).
- It works inside your network and not from outside: the router has to send the ports on to the machine
  ([Behind a router](calls.md#behind-a-router)). A tunnel does not carry sound and picture
  ([Behind a tunnel](calls.md#behind-a-tunnel)).
- It works from outside and not inside your network: your router may not let people there reach its
  public IP address ([Behind a router](calls.md#behind-a-router)).
- It worked until your public IP address changed: run `docker compose --profile calls restart livekit`,
  or change `LIVEKIT_NODE_IP` first if you set it.
- The ports are open and still nothing arrives: the machine's own firewall can block them without a
  message. On a Mac or Windows PC, allow the program that runs your containers.
- Calls connect but falter, and **Settings → Devices → Test your connection** says that **Direct over
  UDP** does not work: check that port 7882 is open for UDP and not only for TCP, and that your
  container software passes UDP on.
- LiveKit keeps restarting and its log says `could not resolve external IP`: this machine cannot
  reach the internet, so set `LIVEKIT_NODE_IP` ([Without internet](calls.md#without-internet)).
- On strict office networks, switch on LiveKit's TURN server on port 443.
- No call button at all: `LIVEKIT_URL`, `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET` are not set.

## An answer to a customer did not arrive

- **It says "Not delivered".** The line gives the reason, and **Send again** when that can help. Relay
  already tried again for about a quarter of an hour when the service or mail server was away
  ([When an answer does not arrive](livechat-channels.md#when-an-answer-does-not-arrive)).
- **It says that it is not certain.** The connection broke off halfway. Ask the customer, or send it again and
  accept that they may get it twice.
- **Every answer on one channel fails.** Look at **Customer conversations → Set-up → Channels**: the list says what the
  service answered. An access token that ran out is the usual cause; enter a new one with **Edit**.
- **The service refuses files only.** WhatsApp, SMS and the others fetch files from your Relay. `PUBLIC_URL` has to be a
  URL they can reach from the internet.
- **The channel cannot call a server of your own.** Add its host name under **Internal hosts integrations may call**.
- **No mail leaves at all.** See [Mail does not arrive](#mail-does-not-arrive). An inbox without an SMTP URL sends through
  that same mail server.

## A mailbox for customers refuses

Relay signs in before it saves an inbox, and says which part failed:

- **The username or password is not accepted.** Write an `@` in the username as `%40`, and other special characters
  in their encoded form too. Some providers want a password made for one app. A mailbox that needs OAuth cannot be read:
  forward it to one with IMAP.
- **The host cannot be reached.** The IMAP URL usually starts with `imaps://` and ends with port 993. A mail server inside
  your own network must be allowed under **Internal hosts integrations may call**.
- **Relay reads the mailbox already.** It belongs to another inbox, or to the answers to notification email under
  **Administration → Email**. Each needs a mailbox of its own.
- **The certificate is not trusted.** The name in the URL has to be the name on the certificate.
- **It works, but one mail does not come in.** The list of channels names it by its subject. It may be larger than 35 MB,
  come through a mailing list or be an automatic answer ([What is not taken in](livechat-channels.md#what-is-not-taken-in)).
- **Mail is read somewhere else.** Relay takes in unread mail only. When another program opens the mailbox first, that
  mail is no longer new.

## A customer waits and nobody hears it

- **Is anybody available?** Only agents who are **Available**, are in that department and have room are told. Look under
  **Customer conversations → Set-up → Agents**. An agent whose presence is Busy, who paused notifications or who is in
  their quiet hours hears nothing.
- **Do they have the role?** Without **Customer service** somebody is no agent.
- **Does the browser play sound?** Most browsers play none until you pressed something on the page. The sound is chosen
  under **Settings → Notifications**, and can repeat there.
- **Nobody gets customers by themselves.** The department is set to **Agents pick from the queue**. Choose another
  way under **Customer conversations → Set-up → Departments**.
- **Customers get a form instead of the chat.** You are closed, or too many customers wait: look at the business hours,
  their time zone, and **Maximum queue length**.
- **The widget is not there.** The website must be in the list under **Websites that may show the widget**, with
  `https://` and exactly as in the browser, and its own content security policy must allow your Relay.
- **A visitor cannot be called.** Calls need a media server, and the visitor has to be on your website at that moment.

## Notifications do not reach the mobile apps

`PUSH_GATEWAY_URL` must be set for notifications while the app is closed ([Apps](apps.md)).
Notifications go only to someone with no Relay open anywhere, and respect do-not-disturb and
room settings.

## A restore lost secrets

A restore that signs people in but shows mail, single sign-on or two-factor as broken was started
with another `SECRET_KEY` than the backup's. Start it again with the original key.

## Enterprise features are missing

- **Administration → Licence** shows whether a licence is installed, until when, and for how many
  seats. An expired or removed licence turns the Enterprise features off; everything made with
  them stays and comes back with a valid licence.
- A subscription checks in with the licence server; a server without internet access needs an
  offline key ([Licensing](licensing.md)).

## Still stuck

See [Support](support.md) for where to ask, and what to send along.
