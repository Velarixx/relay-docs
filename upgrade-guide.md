# Relay upgrade guide

[Documentation](README.md) › Upgrade guide

Relay upgrades itself: a new version applies its database migrations when it starts. You only
replace the image and restart.

## Before you upgrade

1. Read the **Upgrade notes** of the new version in the [release notes](release-notes.md), and of any version in
   between. What takes more than a line is below.
2. Take a backup: `docker compose run --rm backup` (see [Backups](operate.md#backups); on Kubernetes, [High availability](high-availability.md#backups-on-kubernetes)).
   Keep it until you are sure the new version is working.
3. Note your current image tag, so you can go back to it.

## Docker Compose

In `deploy/compose/.env`, set the tag of `RELAY_IMAGE` to the new version, then:

```sh
docker compose pull
docker compose up -d
```

Compose replaces the Relay container with the new image. Migrations run before the new
version starts answering; during that time `/readyz` reports not ready, and Caddy waits.

## Kubernetes (Helm)

```sh
helm upgrade relay deploy/helm/relay -f my-values.yaml --set image.tag=<new version>
```

With two or more replicas, Kubernetes replaces them one at a time and nobody is disconnected for long: open apps
reconnect by themselves and fetch anything they missed. The release checks prove that a rolling restart loses no
messages. A call can be cut off while two versions run side by side; the release notes say so when that is to be
expected, and people can start it again at once. Which parts of Relay to leave alone until every replica is new is under
[While two versions run](#while-two-versions-run).

## What carries over

Everything: accounts, rooms, messages and their edit history, reactions, files, custom emoji, settings, integrations and
the licence. Attributes that a room required become an [access policy](admin-guide.md#access-policies) with the same
effect. Each release is checked by upgrading a workspace saved by version 0.1.0 and confirming all of that is still
there.

One thing can give way: when a new version brings a slash command with the name of one of your own,
Relay's is the one that runs. Yours stays under **Administration → Integrations**, where you
can add it again under another name. This happens with `/call` since 0.3.0.

## Signing in and access since 0.3.0

**Upgrade at a quiet moment.** The database changes while people may still be working on a server of the version before.
In those seconds a request can fail, and now and then a message is refused. Whoever sent it sees that, and can send it
again.

**Before the upgrade, with a proxy of your own** in front of Relay: see that it passes on the host name that people use.
In nginx that is `proxy_set_header Host $http_host;`. `X-Forwarded-Host` works too, when the IP address of the proxy is
in `TRUST_PROXY`. Without the host name, people who do not use the URL in `PUBLIC_URL` get no live connection, and new messages do
not appear by themselves. The log then says "a live connection from another site was refused". The Caddy of the Compose
file does this already.

**After the upgrade**, first [check for strangers](#check-for-strangers-after-the-upgrade). Then:

- **Load Relay again** in windows that were open. Without that they can ask to sign out, sign in and repeat a change.
- **Everybody who is signed in is asked once who they are**, at their first important change. A script that signs in
  with a password and works in Administration for longer than 15 minutes is refused with `confirm_required`. Give it a
  [personal access token](api-guide.md#authentication), let it [confirm](api-guide.md#confirming-who-you-are), or change
  **Minutes until asked who you are again** under **Administration → Registration and sessions**.
- **Look at the access policies.** Each set of attributes that rooms required is now one policy under **Administration →
  Access policies**, with a name such as "Requires finance". Members do not see that name, only that there is a policy;
  give it one of your own when they may know. Its page names the people who stayed in a room without meeting it. **Hold
  the policy for them too** takes them out, and so does a change of what the policy asks.
- **Look at the roles.** A role that could manage all rooms can now manage access policies. The admin role, and a role
  of your own that opens every page of Administration, can look at every page, also at data-loss rules and scheduled
  exports.
- **Look through accounts that a provider made**, if you had a provider that lets anybody in beside your own. Relay
  counts the email addresses of those accounts as confirmed.
- **SCIM beside more than one sign-in provider:** turn on **This provider vouches for email addresses** for your own
  OpenID Connect provider. It is for people who come through that provider for the first time from now on, and who can
  lose the connection when SCIM finds them. Nearly everybody who has an account already keeps theirs
  ([Accounts nobody confirmed](identity.md#accounts-nobody-confirmed)).
- **Active Directory and other directories with IDs in bytes:** the first sync writes these IDs in another form. That
  sync can run twice or stop halfway; the next one finishes it.
- **Bots and scripts** that write to people by id, or add them to rooms, need the permission **Find users and browse
  channels**, or a room they share with them. Otherwise Relay answers `user_not_found`.
- **Roles of your own that manage users or roles** can no longer give rights that they do not have, nor change people
  with more rights. An owner can. This also holds for invitations, imports, SCIM and the groups of a sign-in provider.
  In earlier versions they could take over the account of an owner, so see under **Administration → Users** whether the
  owners are who you expect.
- **A group of a provider that gave the guest or bot role** gives it to nobody any more. People who got the guest role
  that way keep it until you take it away.
- **Open guest invitations** keep their rooms, except direct messages, customer conversations and, since 0.3.1,
  [some private rooms](#private-rooms-since-031). Look through them.
- **A role that is the only one somebody has** cannot be deleted. Give those people another role first.
- **Who is online** is shown to guests, and to others who may not find users, only of people they share a room with.

Mail for a new password goes out a moment after the request, and is tried again when the mail server is away.

### Check for strangers after the upgrade

This is for who comes from version 0.2.0. There a stranger could sign in to an account that has no password in Relay: a
bot, or somebody who came through a provider, a directory, SCIM or an import. Accounts with a password were safe, and
two-factor sign-in was still asked. The new version refuses that, but does not end sessions and access tokens from
before. Check this once every server runs it:

1. Under **Administration → Audit log**, search for `auth.login` and choose **Export CSV**. The file holds the latest
   10,000 entries; choose dates to get older ones.
2. Look at the column `details`. `via` means a sign-in through a provider or a directory, and `twoFactor` one with a
   second step. An empty one (`{}`) is a sign-in with a password in Relay.
3. An empty one is wrong for a bot, and for somebody who never had a password in Relay. The columns `at` and `ip` say
   when it was and from where. People who were imported or added by an administrator may have chosen a password since:
   ask them.
4. For such an account, choose **Sign out everywhere** in its menu under **Administration → Users**. That ends its
   access tokens as well, so a bot needs a new one.
5. Search the audit log for the name of that account, to see what was done with it. Look at its roles, and at who the
   owners are. Reading messages is not in the audit log, so count what the account could read as read.

### While two versions run

With more than one server, old and new ones answer side by side for a while. An old server does not know what is new.
Until the last one is replaced, strangers can still get into accounts without a password through it, so do not leave it
running, and keep Relay off the internet until then where you can. Also:

- **Do not use what is new:** passkeys, going on without a password, access policies that ask for more than the
  attributes they had, file rules, locked profile fields, password rules and locks, CAS, and the new settings of SAML and other
  providers. An old server does not hold anybody to them, and with a CAS provider its sign-in page can lose the buttons
  of all providers.
- **Do not save a sign-in provider.** An old server drops the settings it does not know.
- **Do not change what a room requires.** Until their next check, once an hour, the new servers let in people whom the
  change keeps out.
- **Whoever gets a group of a provider through an old server** reads the rooms that ask for it only after signing in
  again.
- **Try again** when a sign-in through SAML fails once, a list or a role cannot be opened, or a change is not found.
- **Customer channels** such as WhatsApp can be refused by an old server; the service then sends the message again. This
  was not tried.
- **A theme** chosen at an old server has to be chosen again. A device that is signed out disappears from an old server
  within half a minute.

Relay refuses to turn passwords off, to close a team, or to let somebody find only their own teams, while an old server runs, and for a minute
and a half after one broke off. **Never start an older server again once a team is closed:** it shows the rooms and
people of that team to everybody. Go back with the backup ([If something goes wrong](#if-something-goes-wrong)).

## Private rooms since 0.3.1

Only owners and moderators of a private room let people into it ([Private rooms](admin-guide.md#private-rooms)). No
stored data is rewritten: everybody who is in a private room stays, with their role, and so do agents, bots, webhooks,
extensions and shared rooms.

Before you upgrade, look for:

- **Private rooms without an owner**, under **Administration → Rooms**. Give them one. A room whose only owner is
  switched off counts as one without an owner.
- **Private rooms that were a channel once.** Look at who is owner or moderator there, because they let people in.
- **Private rooms that a whole team joins, or that follow a directory group.** The group goes on bringing people in
  until an owner lets it go. With a team, only people whom an owner or moderator of that team brings in still come
  along.
- **A private room that new accounts start in.** It takes in nobody any more.
- **Access policies that add people to private rooms.** They stay on and still keep people out, but add nobody there.
- **Scripts with a token of the bot of a webhook, an AI agent or an extension.** Make a bot for them under
  **Administration → Integrations**.

Afterwards:

- **Links and guest invitations** made by somebody who may not add people to that room have ended. Ask an owner for a
  new one.
- **Outgoing webhooks** send nothing when whoever made them has left the room or is switched off. The audit log then
  says `webhook.outgoing_held`. An owner or moderator of the room makes a new one.
- **Workflows:** a room that follows a workflow in a private room hears from it only while somebody who had it follow is
  in that room. A task no longer runs `/invite` or a command of an extension in a private room; somebody types it.
- **Nobody becomes owner by their own change**, such as closing a team or switching off an account. Another moderator
  does, or the room waits for an owner under **Administration → Rooms**.
- **Offers of a private room to a connected workspace** that were not accepted yet are refused. An administrator who is
  owner or moderator of the room shares it again.
- **While an old server runs beside the new one,** it lets people into private rooms and accepts old tokens as before.
  Until the last one is replaced, do not end connections with other workspaces and do not offer them private rooms.

## Signing in since 0.3.1

Providers keep their settings, also the entity ID `relay`. Look at four things:

- **People who have only Google:** most of them get a code by email before their first important change, because Google
  often lets people in without asking. Set up a mail server, or let owners add a passkey or an authenticator app.
- **SAML with a NameID that changes at every sign-in** (transient) opens no new accounts any more. Let the provider send
  a lasting one. Who is connected already gets in when the provider sends their email address.
- **Prepared moves by username**, with a provider that sends an email address as username: somebody moves only when it is
  the email address of their account. Move the others by email address, or let them connect the provider themselves.
- **Google with email domains:** write the issuer as `https://accounts.google.com`, without a slash at the end, and put
  your main domain first on the list. With a slash, what Google says about the organisation is not checked.

While an old server runs beside the new one, wait with adding SAML providers from ready settings and do not save a SAML
provider there. An old server drops **This provider vouches for email addresses**, so turn that off only when the last
one is replaced. It also counts every Google sign-in as proof, and cuts names of SCIM groups at 80 characters.

## Retention periods since 0.3.4

**Read this before you upgrade when a room has a retention period of its own, and your licence has ended or will end.**
That period now counts without a licence too. In older versions such a room followed the period of the workspace once the
licence had ended. Where it has ended, messages in the room that are older than its own period are **deleted for good**
within an hour after the upgrade.

If you do not want that, [take a backup](#before-you-upgrade) and change the period **before** you upgrade:

- **While your licence runs**, open **Administration → Retention**. Delete the period of the room, and the room follows
  the one of the workspace. Or set it to 0, and its messages are kept for ever.
- **When your licence has ended**, that page is closed. Change it in the database instead. The first command shows the
  rooms with a period of their own, in days. The second makes all of them keep their messages for ever:

  ```sh
  docker compose exec postgres psql -U relay -d relay -c "select r.name, p.days from retention_policies p join rooms r on r.id = p.room_id"
  docker compose exec postgres psql -U relay -d relay -c "update retention_policies set days = 0"
  ```

  On Kubernetes, or with a database of your own, run the same two statements there.

After the upgrade, an administrator without a licence can remove the period of a room through the API only, with
`DELETE /api/v1/admin/retention/rooms/<room id>`.

## Accounts since 0.3.4

**Forgot password?** now does more for an account whose email address nobody had confirmed, because somebody else can have
made it. From then on the new password is the only thing that signs in by itself:

- **Passkeys** become a second step. To use your own by itself again, try it on the sign-in page and then sign in with
  the new password.
- **Providers that do not vouch for email addresses** are no longer connected. Connect them again under
  **Settings → Security**.
- **An authenticator app or passkey that is not yours** is still asked for after the password. Ask an administrator for
  **Reset two-factor authentication**, under **Administration → Users**. The mail about the change and the sign-in page
  say this too.
- **Access tokens, other devices and notifications** stop.

**Look once at who chose a new password by mail before this version.** A passkey that somebody else added to such an
account earlier can still sign in. This matters where people sign up by themselves or with an open invitation link, and
you do not ask them to confirm their email address. Under **Administration → Audit log**, search for
`auth.password_reset`. For each person:

1. Choose **Reset two-factor authentication** under **Administration → Users**. This takes all passkeys and the
   authenticator app away, also their own.
2. Ask them to choose a new password with **Forgot password?** once more. Whoever else is signed in is then out.
3. Ask them to look under **Settings → Security**, disconnect a provider that they do not know, and add their own
   passkey or authenticator app again.

While an old server runs beside the new one, a new password that is chosen there changes only the password.

## Accounts and bots since 0.3.3

- **Invitations by email** now have two links, one in the mail and one on the screen. Both open the same invitation, which
  works once. Only the one in the mail confirms the email address. People who come in by the other one confirm it first
  where you ask that of everybody, and a provider or your directory can later make the account somebody else's
  ([Accounts nobody confirmed](identity.md#accounts-nobody-confirmed)).
- **Forgot password?** confirms an email address only when the account has no passkey and no authenticator app. Who has one
  of those removes it first, and adds it again afterwards.
- **Notifications in the browser** stop when somebody whose email address was not confirmed chooses a new password by mail.
  **Settings → Notifications** still says **On**. To get them again, take the permission for notifications back in the
  settings of the browser, load Relay again and choose **Turn on**.
- **Bots:** a new token takes the bot out of every room that whoever makes the token cannot read, and gives it no higher
  role than theirs in private rooms, closed teams and rooms with an access policy. **Direct messages and customer
  conversations stay**, so whoever makes the token can read those of the bot. To put the bot back, add it to the closed
  team first, or to the room itself. Where an access policy applies, put the bot under **Always let in** before you add
  it, or nothing happens. Tokens from before keep working.
- **Plain OAuth 2.0:** Relay no longer follows the token and user info URLs to another server, port or protocol. Type the
  final ones, and choose **Try it** after the upgrade.
- **Fetching from other servers** takes at most 10 seconds for the page of a link preview and 10 more for its picture, 15
  for a picture in a message, 4 minutes for a file of a messaging service, 15 minutes for one of a connected workspace,
  and 30 seconds for most other things.

Look once through your accounts: whoever was invited by email before this version counts as confirmed, also when the link
was passed on by hand. Switch off accounts that nobody knows.

While an old server runs beside the new one, send invitations by mail. The old one refuses the link that the new one shows
on the screen.

## Limits since 0.3.2

- **Requests without an account** may hold 128 KB. A larger one is refused with 413. With an account, a token or the URL
  of a webhook the limit stays 1 MB. Uploading files works as before.
- **Limits for one IP address** count everybody in an IPv6 network of 64 bits together, as they do for an office that
  goes online with one IP address.
- **SAML answers** with more than 5,000 tags or attributes are refused. One with 1,200 groups stays under that.
- **Mail to customer service:** of a very long text the first 500,000 characters become the message. The whole text comes
  along as `message.txt`.
- **Photos above 52 million pixels** keep their size, get no small version and are not turned upright. Those of most
  phones stay under it.
- **The announcement of the workspace** is no longer in what the API tells without an account.

**With a cache or CDN in front of Relay,** such as Cloudflare, empty it for Relay once every server runs the new version.
It can hold exports from before.

## Calls since 0.3.0

LiveKit's own relay is on in the new Compose file, so that browsers in a call no longer ask public
STUN servers for their IP address. When you run LiveKit with `--profile calls`:

- Open port 3478 (UDP) in the firewall, beside 7881 and 7882. Calls also work without it.
- When another program has that port, choose another with `LIVEKIT_TURN_PORT` in `.env`.
- On a network without internet, set `LIVEKIT_NODE_IP` in `.env`
  ([Without internet](calls.md#without-internet)).

A LiveKit of your own keeps its own configuration; switch the relay on there as well
([Call quality, firewalls and TURN](calls.md#call-quality-firewalls-and-turn)).

With two or more replicas on Kubernetes, upgrade at a moment without calls ([Kubernetes](#kubernetes-helm)).

Users can now invite anybody to a meeting by email, also outside your organisation. Where that does not fit, take
**Invite others to meetings by email** from a role under **Roles**, or turn guest links off for everyone.

## Installation and licence since 0.3.0

- **Docker Compose:** take the new `docker-compose.yml` and `.env.example` from the deploy files. Your `.env` keeps
  working as it is.
- **Own brand and telephony:** a licence from before this version does not name them. Ask for it to be issued again.
- **The URL of your mail server** takes only options about the connection behind the `?`, such as `requireTLS` and
  `tls.rejectUnauthorized`. Relay leaves out the rest.
- **When a licence lapses**, WhatsApp, SMS and Telegram channels, the audit stream, scheduled compliance exports and
  connected workspaces wait until there is a valid one again. Nothing is lost.

## Customer conversations since 0.3.0

Nothing has to be done for the chat, the support mailbox and the channels you have: they go on, and your support mailbox
is now an inbox under **Customer conversations → Set-up → Channels**. After the upgrade, look at these:

1. **Check now** on that inbox, to see that it still reads your mail.
2. The roles of your own, when agents have one. **Start customer conversations**, **Make and send campaigns**, **Delete
   closed customer conversations** and **Supervise customer service of their own units** went only to the roles that
   Relay brings: tick them where somebody should have them. Your roles that answer customers can now also ask a
   colleague along, block a contact and send a transcript: take that away where it does not fit.
3. **Calls to customers**, under **Administration → Conversation settings**: it is on. Turn it off when agents should not
   call visitors.
4. **Customers can delete their data**, under **Set-up → Customers and their data**: it is on as well.
5. What your privacy statement says. Agents now see which pages of your website a customer goes to during a chat, and
   reports keep figures about agents until you choose after how many months they are deleted
   ([What is kept of agents](livechat-reports.md#what-is-kept-of-agents)).
6. `RATE_LIMIT_CHATS_PER_IP`, when many people chat from one office: no more than 20 chats can begin from one IP address
   in an hour.

A lot of chats and contacts makes the migration take longer, because their figures are counted once from what is there.

These work differently from before:

- **Answers by email and on messaging channels go out in the background.** One that does not arrive says so in the
  conversation, with **Send again**.
- **A new channel cannot call a server inside your own network** until its host name is among the **Internal hosts
  integrations may call**. The channels you have keep working.
- **Customers see the cards of your bots and extensions**, also in chats that were open already. Look at what your bots
  post there.
- **Only a person's answer counts as the first answer.** What a bot said counted before; the figures you have were
  counted again. A target can count business hours only; your minutes to a first answer were kept as they were.
- **The PDF of a conversation holds what the customer read**, without the internal notes. For those, open **Print**,
  tick **Include internal notes** and choose **Download PDF** there.
- **Threads stay between colleagues.** They were also sent to customers who wrote by email, WhatsApp, SMS or Telegram. A
  transcript for agents has them; the customer never gets them.
- **The URL of a page is kept without what follows a `?` or `#`**, also in the conversations you have.
- **An email conversation begins with its subject.**
- **The mailbox for answers to notifications** can no longer be one that an inbox of customer service reads, nor the
  other way round.

## Your own scripts since 0.3.0

Signing in and access:

- For `confirm_required`, see [Signing in and access](#signing-in-and-access-since-030).
- `permissions` in `GET /api/v1/me` and `GET /api/v1/admin/roles` leaves out the permissions that are new; they are in
  `newPermissions` beside it. Send both when you change a role.
- Changing a room's level or team can be refused with `people_would_leave`, and a profile field with `field_has_values`,
  `people_would_lose_access` or `choice_in_use`, until you say that you know ([Errors](api-guide.md#errors)).
- Signing in through a directory that cannot be reached answers 503 with `directory_away`, where it was 401. Monitoring
  can notice that.
- A provider that an access policy names cannot be deleted: `provider_in_policy`.
- A program that is sent as a picture is refused with 400 and `file_type`.
- A file that is too large is refused with 413 and `file_too_large`. The logo of the widget, the import of contacts and
  your own sounds answer 400. Some uploads gave `fst_req_file_too_large` before.

Customer conversations:

- The texts of the chat on your website and the minutes to a first answer moved out of `PATCH /api/v1/admin/settings`.
  The keys `livechat.title`, `livechat.titleNl`, `livechat.intro`, `livechat.introNl` and the four `livechat.sla…` are
  refused there now: use `livechat.texts`, which has every language, and `PUT /api/v1/livechat/priorities`. What you had
  set is kept.
- The three `livechat.email…` settings and the request that checked the support mailbox are gone. Inboxes are channels:
  `/api/v1/livechat/channels`.
- `GET /api/v1/livechat/tags` answers with `{ name, departmentIds }` for each tag, `GET /api/v1/livechat/canned` with
  `responses` and `values`, `GET /api/v1/livechat/priorities` with targets, counts and `warnPercent`, and
  `GET /api/v1/livechat/monitor` with a board.
- New are `PUT /api/v1/livechat/priorities/levels`, which needs the `rev` you read, and `GET /api/v1/livechat/waiting`.
- `GET /api/v1/livechat/conversations/{roomId}/transcript` includes what was said in threads.
- `GET /api/v1/livechat/conversations/{roomId}/transcript.pdf` leaves out the internal notes unless you add
  `notes=true`.
- Closing can be refused with `tags_required` or `summary_required`.
- Outgoing webhooks also hear `livechat.requeued`, `livechat.transferred`, `livechat.held`, `livechat.resumed` and
  `livechat.target_missed`. Each event also has your own fields, the priority, how the customer was verified, and the
  outcome ([Customer conversation events](api-guide.md#customer-conversation-events)).
- In extensions, an error about what you passed on begins with `invalid_input: `.

## If something goes wrong

- If the new version does not become ready, its log says why (bad settings are listed by
  name). Fix the setting and start it again.
- To go back, restore the backup taken before the upgrade and start the previous image with the
  same `SECRET_KEY`. With Docker Compose, `docker compose run --rm restore <folder name>` empties the
  database first ([Backups](operate.md#backups)); on Kubernetes, follow
  [Restoring on Kubernetes](high-availability.md#restoring-on-kubernetes). Migrations only move
  forward, so an older version cannot run on a database that a newer one has already
  migrated; that is what the backup is for.

## Versions

Relay follows semantic versioning. Patch and minor releases upgrade in place. What you have to do is under **Upgrade
notes** in the release notes. You never have to step through the versions in between: you can always go straight from
any older version to the newest. See [Support](support.md#versions) for which versions receive fixes.
