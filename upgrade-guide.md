# Relay upgrade guide

[Documentation](README.md) › Upgrade guide

Relay upgrades itself: a new version applies its database migrations when it starts. You only
replace the image and restart.

## Before you upgrade

1. Read the [release notes](release-notes.md) for anything marked **Action needed**.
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

**Before the upgrade, with a proxy of your own** in front of Relay: see that it passes on the host name that people
use. In nginx that is `proxy_set_header Host $http_host;`. Without it, people who do not use the URL in `PUBLIC_URL`
get no live connection, and new messages do not appear by themselves. The Caddy of the Compose file does this already.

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
- **Bots and scripts** that write to people by id need the permission **Find users and browse channels**, or a room they
  share with them.

Mail for a new password goes out a moment after the request, and is tried again when the mail server is away. Monitoring
that signs in through a directory gets 503 (`directory_away`) when that directory is away, and no longer 401.

### Check for strangers after the upgrade

This is for who comes from version 0.2.0. There a stranger could sign in to an account that has no password in Relay.
The new version refuses that, but does not end sessions and access tokens from before. Check this once every server runs
it:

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
running. And until then:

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

- **Private rooms without an owner**, under **Administration → Rooms**. Give them one.
- **Access policies that add people to private rooms.** They stay on and still keep people out, but add nobody there.
- **Scripts with a token of the bot of a webhook, an AI agent or an extension.** Make a bot for them.

Afterwards:

- **Offers of a private room to a connected workspace** that were not accepted yet are refused. An administrator who is
  owner or moderator of the room shares it again.
- **While an old server runs beside the new one,** it lets people into private rooms and accepts old tokens as before.
  Until the last one is replaced, do not end connections with other workspaces and do not offer them private rooms.

## Signing in since 0.3.1

Providers keep their settings, also the entity ID `relay`. Look at two things:

- **Prepared moves by username**, with a provider that sends an email address as username: somebody moves only when it is
  the email address of their account. Move the others by email address, or let them connect the provider themselves.
- **Google with email domains:** write the issuer as `https://accounts.google.com`, without a slash at the end, and put
  your main domain first on the list. With a slash, what Google says about the organisation is not checked.

While an old server runs beside the new one, wait with adding SAML providers from ready settings and do not save a SAML
provider there. An old server drops **This provider vouches for email addresses**, so turn that off only when the last
one is replaced. It also counts every Google sign-in as proof, and cuts names of SCIM groups at 80 characters.

## Calls since 0.3.0

LiveKit's own relay is on in the new Compose file, so that browsers in a call no longer ask public
STUN servers for their IP address. When you run LiveKit with `--profile calls`:

- Open port 3478 (UDP) in the firewall, beside 7881 and 7882. Calls also work without it.
- When another program has that port, choose another with `LIVEKIT_TURN_PORT` in `.env`.
- On a network without internet, set `LIVEKIT_NODE_IP` in `.env`
  ([Without internet](calls.md#without-internet)).

A LiveKit of your own keeps its own configuration; switch the relay on there as well
([Call quality, firewalls and TURN](calls.md#call-quality-firewalls-and-turn)).

## Customer conversations since 0.3.0

Nothing has to be done for the chat, the support mailbox and the channels you have: they go on, and your support mailbox
is now an inbox under **Customer conversations → Set-up → Channels**. After the upgrade, look at these:

1. **Check now** on that inbox, to see that it still reads your mail.
2. The roles of your own, when agents have one: some new rights went only to the roles that Relay brings.
3. **Calls to customers**, under **Administration → Conversation settings**: it is on. Turn it off when agents should not
   call visitors.
4. **Customers can delete their data**, under **Set-up → Customers and their data**: it is on as well.
5. What your privacy statement says about pages visited and figures about agents.

A lot of chats and contacts makes the migration take longer, because their figures are counted once from what is there.
Everything that is new and what changed is in the [release notes](release-notes.md#customer-conversations).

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

Relay follows semantic versioning. Patch and minor releases upgrade in place. A major release
may need an action described in its release notes. You never have to step through the
versions in between: you can always go straight from any older version to the newest. See
[Support](support.md#versions) for which versions receive fixes.
