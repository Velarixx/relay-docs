# Lockroom upgrade guide

[Documentation](README.md) › Upgrade guide

Lockroom upgrades itself. A new version applies its database migrations when it starts, so you only have to replace the
image and restart.

## Before you upgrade

1. Read the **Upgrade notes** of the new version in the [release notes](release-notes.md), and of every version in
   between. This page has the longer explanations, newest version first. Stop at the headings that name the version you
   have now. From 0.3.4, for example, you only need [Upgrading to 0.4.0](#upgrading-to-040).
2. Take a backup: `docker compose run --rm backup` (see [Backups](operate.md#backups); on Kubernetes, [High availability](high-availability.md#backups-on-kubernetes)).
   Keep it until you are sure the new version is working.
3. Write down the name and tag of your current image, so you can go back to it.

## Docker Compose

In `deploy/compose/.env`, set the tag of `RELAY_IMAGE` to the new version, then:

```sh
docker compose pull
docker compose up -d
```

Compose replaces the Lockroom container with the new image. Migrations run before the new
version starts answering; during that time `/readyz` reports not ready, and Caddy waits.

## Kubernetes (Helm)

```sh
helm upgrade relay deploy/helm/relay -f my-values.yaml --set image.tag=<new version>
```

With two or more replicas, Kubernetes replaces them one at a time and nobody is disconnected for long: open apps reconnect automatically and fetch anything they missed. The release checks test that no messages are lost in a rolling
restart. A call can be cut off while two versions run side by side. The release notes say so if you can expect that, and
people can start the call again at once. [While an old server still runs](#while-an-old-server-still-runs) lists what
not to use until every replica is new. If you upgrade from a version before 0.3.0, read [While two versions
run](#while-two-versions-run) as well.

## What carries over

Everything: accounts, rooms, messages and their edit history, reactions, files, custom emoji, settings, integrations and
the licence. Attributes that a room required become an [access policy](admin-guide.md#access-policies) with the same
effect. Each release is checked by upgrading a workspace saved by version 0.1.0 and confirming all of that is still
there.

There is one exception. If a new version adds a slash command with the same name as one of yours, Lockroom's command runs.
Yours stays under **Administration → Integrations**, where you can add it again under another name. This happens with
`/call` since 0.3.0.

## Upgrading to 0.4.0

Most new features do nothing until you set them up, and you do not need any new environment settings. Three things are
on right after the upgrade, and Lockroom and your [chat widget](#the-chat-widget-since-040) look different.

### Before the upgrade to 0.4.0

1. **A proxy that passes only certain paths** on to Lockroom: add `/oauth` for your other applications, and the new pages
   `/consent`, `/embed`, `/guest-link`, `/confirm-email-change` and `/wiped`. It is easier to [pass on every
   path](install.md#behind-a-reverse-proxy-you-already-run). The Caddy in the Compose file and the Ingress of the Helm
   chart already do that. Your own proxy must also not buffer `/api/v1/push/stream`, the long response that notifies
   Android phones.
2. **Docker Compose, if you want to use smart cards:** take the new `docker-compose.yml` from the deploy files, because
   your old one does not have the lines for cards. Your `.env` keeps working as it is. If you changed the old file, make
   the same changes in the new one.
3. **Tell your users about the emails.** From now on they get one when their account is used on a new device. They do
   not get one for devices that they used before.
4. **Check your own scripts** ([Your own scripts since 0.4.0](#your-own-scripts-since-040)).
5. **Several Microsoft organisations** now share one button if their providers have the same client ID. In Microsoft
   Entra, set **Supported account types** of that registration to **Multiple Entra ID tenants**. If it is set to one
   tenant, nobody can sign in through the shared button.
6. **Lockroom Desktop counts as the desktop app** from now on, and no longer as a web browser. If you allow only some kinds
   of device under **Administration → Device policy**, tick the desktop app before you upgrade. Otherwise nobody can
   sign in with Lockroom Desktop afterwards. In access policies with **App is one of**, add the desktop app wherever you
   ticked only the web app for both.
7. **If a room has its own retention period,** and your licence has ended or will end, read [Retention periods since
   0.3.4](#retention-periods-since-034) first. You can skip this if you already have 0.3.4.
8. **Choose a quiet moment if you have millions of messages.** The first start makes two indexes, and nobody can send
   messages during that time. This takes less than a second with 400,000 messages. We estimate about 20 seconds with 10
   million.

### While an old server still runs

With more than one server, old and new ones work side by side for a while. **Do not use any new features until the last
old server is replaced.** An old server does not know the new rules and does not apply them:

| Wait with                                                          | What an old server does meanwhile                                                                                                                     |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| A virus scanner                                                    | Opens files that are still waiting for the check, and can send them to customers. Files uploaded to the old server itself are checked afterwards      |
| Wiping devices, and policies that ask for an approved device       | Lets somebody sign in on a device that waits to be wiped                                                                                              |
| Guests from a room                                                 | Treats such an invitation as an ordinary one: it does not ask for proof of the email address, and says that the link from the second email is invalid |
| Domains and sign-in links for guests, refused names, locked fields | Does not know them                                                                                                                                    |
| Rules for direct messages, hidden names, hidden status             | Lets everybody write to everybody, and shows the names and the status. The new servers hide the names of accounts made there within ten minutes       |
| Policies that ask an outside service                               | Shows their preview without the service. If you turn one on there, its users wait up to a minute                                                      |
| Permission schemes                                                 | Lets the people who run a room change its rules. The new servers correct that when they start and once an hour, and those changes are lost            |
| Workspace marking                                                  | Shows none, and leaves it out of exports and email                                                                                                    |
| Applications that sign in with Lockroom                            | Answers 404 on `/oauth`                                                                                                                               |
| Lockroom in your own portal                                        | Does not block account settings and administration in the portal, and does not end the sign-in there after 12 hours                                   |
| Limits and websites under **API access**                           | Does not apply them                                                                                                                                   |
| The longest life of access tokens                                  | Makes tokens that never end                                                                                                                           |
| The link of an invitation by email, on the screen                  | Before 0.3.3, refuses one that a new server shows. The link in the mail works                                                                         |
| Mail through Microsoft 365                                         | Cannot send or read mail with it                                                                                                                      |
| Client certificates                                                | Does not show a button for them, and says that the sign-in did not work                                                                               |

Four more things can happen during that time, even if you do not use anything new:

- Accepting an invitation with a sign-in provider can end on a page that is not found, or with the message that the
  sign-in did not work. No account is made in that case. Trying again helps.
- A sign-in on an old server does not send an email about a new device.
- Signing out a device on an old server does not stop the notifications in its browser.
- The app on an Android phone can miss a notification. The message itself is there when the app opens.

We tested this with a server of version 0.3.2 next to one of 0.4.0. Still, keep that time short.

### After the upgrade to 0.4.0

Do these soon, all under **Administration → Registration and sessions**:

1. **Users can change their own email address.** Lock it under **Profiles** if you use it to match users to a sign-in
   provider.
2. **Owners and moderators can invite guests** to their rooms, if you have a mail server. If only administrators should
   do this, turn off **Rooms can invite guests**.
3. **Users get an email about new devices.** You can turn this off with **Email people about a new device**.

Good to know:

- **The sign-in page shows your provider first**, and the password form is behind **Sign in with a password**. To keep
  the password first, choose it under **Administration → Registration and sessions**, at **What comes first**. Tell
  users who have a password about this.
- **Microsoft, Google, GitHub and GitLab.com** now show the name of that company on the sign-in page instead of the
  button label that you gave them. If several providers at one company cannot share a button, they keep their labels.
- **Mail through Microsoft 365:** your current settings keep working until Microsoft stops them. From the end of January
  2027, Microsoft turns off sending with a password, one organisation after another. [Connect Microsoft
  365](microsoft-365.md) before that.
- **Buttons and links are almost black** if you never chose an accent colour. To keep the indigo from before, set
  **Accent colour** under **Administration → General** to `#4f46e5`.
- **Emails about unread messages follow "Notification content"**, under **Administration → Messages and files**. With
  **The message text**, which is the default, nothing changes. With **Only the sender**, they say who wrote and link to
  the message, without the room or the text. With **Only that there is something new**, they only say that there are new
  messages. In both cases nobody can [answer by email](operate.md#administration) any more. The choice applies to
  browsers, phones and email together.
- **More notifications on phones:** if a computer is on but nobody is using it, the phone now gets notifications too.
- **Finished background jobs** are kept for an hour instead of a week, and failed ones for a week. The old ones are
  removed from the database within a week.
- **Load Lockroom again** in windows that were open. Until you do, a wipe does not reach them, a new sign-in button is
  missing, and an invitation to a room can show an English message. Once client certificates are set up, a sign-in page
  that was already open does not show any providers. Everything else keeps working in those windows.
- **For tokens that end within a week**, the owner gets an email after the first daily run, at 06:41 UTC. Nobody loses a
  token because of the upgrade.
- **The mobile app 0.4.0** is needed to [pin the keys of your server](device-policy.md#keys-of-the-server), to block
  copying and pasting completely, and to empty the app itself with a wipe. While such a rule is on, **Mobile apps signed
  in** under **Administration → Device policy** shows which apps are too old.
- **Device management that sets the server address** of the app: if you change it there, the app now changes too, at its
  next start or when somebody returns to it.
- **Android 7 and 8:** the app no longer opens a server over plain `http://`, as on newer versions of Android.
- **Metrics:** `relay_phone_connections` counts the phones that are connected for notifications, and
  `relay_phone_dropped_total` those that were cut off because they fell behind.
- **Going back to an older version:** if Lockroom sends through Microsoft 365, first fill in a mail URL with a password. An
  older version also opens files that are waiting for the virus scanner or are held back. Downloading all files of a
  message at once does not work there if the scanner removed one of them.

### The new name since 0.4.0

Relay is now called Lockroom. It is the same product from the same company. Your data, settings and licence stay as they
are, and everyone signs in the same way.

**What to change**

1. If your firewall only allows certain hosts, allow `lockroom.nl` (HTTPS) before you upgrade. Your server checks there for
   its licence, new versions and extensions. It used `relay.velarix.nl` before.
2. The image is now `ghcr.io/velarixx/lockroom`. Change it in `RELAY_IMAGE`, or in `image.repository` with Helm. The old
   name still works for now, because new versions are also published as `ghcr.io/velarixx/relay`.
3. Install Lockroom Desktop once. On Windows, the installer removes Relay and keeps the server and the sign-in. If you
   open phone numbers with the app, choose Lockroom once under **Default apps** in Windows. On a Mac, quit the
   old Relay app first, move it to the Trash, and then open Lockroom. While Relay is open, Lockroom closes again without
   showing a window. Apple has not checked this test version, so [your Mac stops it the first time](apps.md#on-a-mac).
4. If somebody has a mail rule for the sender "Relay", change it. Mail now comes from "Lockroom", unless your workspace
   uses its own name or you chose another sender. Scripts that look for downloads called `relay-export-...` or
   `relay-audit-log.csv` need the new names, which begin with `lockroom-`.

**What to leave as it is**

Do not rename settings that begin with `RELAY_`, or the containers, volumes and database. Lockroom would no longer find
its data.

**What still works**

- `relayChat` on your website, next to the new `lockroomChat`.
- Webhook headers that begin with `x-relay-`. Lockroom sends the same headers with `x-lockroom-` as well.

### The chat widget since 0.4.0

The top of the chat on your website is now white, or almost black on a dark page, instead of the widget colour. Look at
the preview under **Administration → Conversation settings → Look and texts of the widget**.

- **Widget colour:** if you never chose one, buttons and the customer's own messages change from indigo to almost black,
  or almost white on a dark page. Choose `#4f46e5` to keep the old colour.
- **Logo:** if yours was made for a coloured background, upload one that is visible on white and on almost black.
- **Style sheet:** if you have your own, the top keeps the widget colour. Check that the text on it is readable, in
  light and in dark ([A style sheet of your own](livechat.md#a-style-sheet-of-your-own)).

### Your own scripts since 0.4.0

- **CSV files:** find columns by name. With a [workspace marking](admin-guide.md#workspace-marking) there is an extra
  column, always the last one.
- **The audit log** has `auth.login_stopped`. It means that the password was right but something else was still needed,
  even if that was given a moment later. In `auth.login`, `with` now always says how somebody signed in.
- **The announcement** of the workspace, `general.banner` in `GET /api/v1/settings/public`, is now only sent to people
  who are signed in, or with an access token.
- **`displayName`** is the username when you hide full names. Match users by `id`.
- **Starting a direct message** can be refused with `dm_role` or `dm_person`, if you have rules for them or if the user
  does not want them.
- **Changing the rules of a room** can be refused with `rules_from_scheme`, once the room follows a permission scheme.
- **Requests** can be refused with `429` once you set a limit ([Too many requests](api-guide.md#too-many-requests)).
- **Making a bot, or a new token for it,** answers with `expiresAt`. It is `null` while you set no longest life for tokens.
- **Adding people to a room** now lists in `leftOut` who could not be added, for example because of an access policy.
- **The ways to sign in,** `GET /api/v1/auth/providers`, are in the same order as on the page, with `passwordFirst`. A
  button for a company has an `id` such as `~microsoft`, which you use in `/api/v1/auth/sso/~microsoft/start`.
- **Email domains for signing up** are no longer named in `GET /api/v1/auth/registration`. `signupDomains` is always empty
  there, and `someDomains` says whether there are any.
- **Requests for files** can return `409` or `410` once you use a virus scanner ([Upload a
  file](api-guide.md#upload-a-file)).

## Retention periods since 0.3.4

**Read this before you upgrade if a room has its own retention period, and your licence has ended or will end.** That
period now also applies without a licence. In older versions such a room followed the period of the workspace once the
licence had ended. If your licence has ended, messages in the room that are older than its own period are **deleted for
good** within an hour after the upgrade.

If you do not want that, [take a backup](#before-you-upgrade) and change the period **before** you upgrade:

- **While your licence runs**, open **Administration → Retention**. If you delete the period of the room, it follows the
  period of the workspace. If you set it to 0, its messages are kept forever.
- **When your licence has ended**, you cannot open that page. Change the period in the database instead. The first
  command shows the rooms with their own period, in days. The second makes all of them keep their messages forever:

  ```sh
  docker compose exec postgres psql -U relay -d relay -c "select r.name, p.days from retention_policies p join rooms r on r.id = p.room_id"
  docker compose exec postgres psql -U relay -d relay -c "update retention_policies set days = 0"
  ```

  On Kubernetes, or with your own database, run the same two statements there.

After the upgrade, an administrator without a licence can remove the period of a room under **Administration →
Retention**. In 0.3.4 you can only do this through the API, with `DELETE /api/v1/admin/retention/rooms/<room id>`.

## Accounts since 0.3.4

**Forgot password?** now does more for an account with an email address that nobody had confirmed, because somebody else
could have made it. After the change, only the new password is enough to sign in:

- **Passkeys** become a second step. To sign in with only your own passkey again, use it on the sign-in page and then
  sign in with the new password.
- **Providers that do not vouch for email addresses** are no longer connected. Connect them again under
  **Settings → Security**.
- **An authenticator app or passkey that is not yours** is still asked for after the password. Ask an administrator for
  **Reset two-factor authentication**, under **Administration → Users**. The mail about the change and the sign-in page
  say this too.
- **Access tokens and notifications** stop working, and other devices are signed out.

**Check once who chose a new password by mail before this version.** A passkey that somebody else added to such an
account earlier can still sign in. This matters if people can sign up themselves or with an open invitation link, and
you do not ask them to confirm their email address. Under **Administration → Audit log**, search for
`auth.password_reset`. For each person:

1. Choose **Reset two-factor authentication** under **Administration → Users**. This removes all passkeys and the
   authenticator app, including their own.
2. Ask them to choose a new password with **Forgot password?** once more. This signs out anyone else who is signed in.
3. Ask them to open **Settings → Security**, disconnect any provider that they do not know, and add their own passkey or
   authenticator app again.

While an old server runs next to the new one, choosing a new password there changes only the password.

## Accounts and bots since 0.3.3

- **Invitations by email** now have two links, one in the mail and one on the screen. Both open the same invitation,
  which works once. Only the one in the mail confirms the email address. People who use the other link have to confirm
  it first if you ask that of everybody. A provider or your directory can later give the account to somebody else
  ([Accounts nobody confirmed](identity.md#accounts-nobody-confirmed)).
- **Forgot password?** confirms an email address only when the account has no passkey and no authenticator app. If it
  has one, remove it first and add it again afterwards. Since 0.4.0, **Change email address** under **Profile**, with
  the same email address, always confirms it.
- **Notifications in the browser** stop when somebody with an unconfirmed email address chooses a new password by mail. Since 0.4.0 they come back once that person has signed in there again.
  With 0.3.3, remove the permission for notifications in the browser's settings, load Lockroom again and choose **Turn
  on**.
- **Bots:** when somebody makes a new token, the bot is removed from every room that this person cannot read. In private
  rooms, closed teams and rooms with an access policy, its role becomes no higher than theirs. **Direct messages and
  customer conversations stay**, so the person who makes the token can read those of the bot. To put the bot back, add
  it to the closed team first, or to the room itself. If an access policy applies, put the bot under **Always let in**
  before you add it, because otherwise nothing happens. Existing tokens keep working.
- **Plain OAuth 2.0:** Lockroom no longer follows the token and user info URLs to another server, port or protocol. Fill in
  the final URLs, and choose **Try it** after the upgrade.
- **Fetching from other servers** takes at most 10 seconds for the page of a link preview and 10 more for its picture, 15
  for a picture in a message, 4 minutes for a file of a messaging service, 15 minutes for one of a connected workspace,
  and 30 seconds for most other things.

Check your accounts once. Everybody who was invited by email before this version counts as confirmed, even if the link
was passed on by hand. Deactivate accounts that nobody knows.

While an old server runs next to the new one, send invitations by mail. The old server refuses the link that the new one
shows on the screen.

## Limits since 0.3.2

- **Requests without an account** can be up to 128 KB. Larger ones are refused with 413. With an account, a token or the
  URL of a webhook the limit stays 1 MB. Uploading files works as before.
- **Limits for one IP address** count everybody in an IPv6 network of 64 bits together, just like an office that uses
  one IP address.
- **SAML answers** with more than 5,000 tags or attributes are refused. An answer with 1,200 groups stays below that.
- **Mail to customer service:** if a text is very long, the first 500,000 characters become the message. The full text
  is attached as `message.txt`.
- **Photos above 52 million pixels** keep their size, do not get a small version and are not rotated. Photos from most
  phones are smaller than that.
- **The announcement of the workspace** is no longer visible in the API without an account.

**With a cache or CDN in front of Lockroom,** such as Cloudflare, empty it for Lockroom once every server runs the new
version. It can still have older exports.

## Private rooms since 0.3.1

Only owners and moderators of a private room can now let people in ([Private rooms](admin-guide.md#private-rooms)). The
upgrade does not change stored data. Everybody who is in a private room stays, with their role, and so do agents, bots,
webhooks, extensions and shared rooms.

Before you upgrade, check for:

- **Private rooms without an owner**, under **Administration → Rooms**. Give them one. If the only owner is deactivated,
  the room counts as one without an owner.
- **Private rooms that used to be a channel.** Check who is owner or moderator there, because they can let people in.
- **Private rooms that a whole team joins, or that follow a directory group.** The group keeps adding people until an
  owner removes it. With a team, only people who are added by an owner or moderator of that team are still added to the
  room.
- **A private room that new accounts start in.** New accounts are no longer added to it.
- **Access policies that add people to private rooms.** They stay on and still keep people out, but no longer add anyone
  there.
- **Scripts with a token of the bot of a webhook, an AI agent or an extension.** Make a bot for them under
  **Administration → Integrations**.

Afterwards:

- **Links and guest invitations** made by somebody who cannot add people to that room no longer work. Ask an owner for a
  new one.
- **Outgoing webhooks** stop sending if the person who made them has left the room or is deactivated. The audit log then
  says `webhook.outgoing_held`. An owner or moderator of the room can make a new one.
- **Workflows:** a room that follows a workflow in a private room only gets its updates while the person who set that up
  is in that private room. A task no longer runs `/invite` or a command of an extension in a private room. Somebody has
  to type it.
- **Nobody becomes owner by their own change**, such as closing a team or deactivating an account. Another moderator
  becomes owner, or the room waits for an owner under **Administration → Rooms**.
- **Offers of a private room to a connected workspace** that were not accepted yet are refused. An administrator who is
  owner or moderator of the room can share it again.
- **While an old server runs next to the new one,** it still lets people into private rooms and accepts old tokens.
  Until the last old server is replaced, do not end connections with other workspaces and do not offer them private
  rooms.

## Signing in since 0.3.1

Providers keep their settings, including the entity ID `relay`. Check four things:

- **People who have only Google:** most of them get a code by email before their first important change, because Google
  often lets people in without asking. Set up a mail server, or let owners add a passkey or an authenticator app.
- **SAML with a NameID that changes at every sign-in** (transient) no longer creates new accounts. Let the provider send
  one that stays the same. People who are already connected can sign in if the provider sends their email address.
- **Prepared moves by username**, with a provider that sends an email address as username: somebody only moves if it is
  the email address of their account. Move the others by email address, or let them connect the provider themselves.
- **Google with email domains:** write the issuer as `https://accounts.google.com`, without a slash at the end, and put
  your main domain first on the list. With a slash, Lockroom does not check what Google says about the organisation.

While an old server runs next to the new one, do not add SAML providers from ready settings yet, and do not save a SAML
provider on the old server. An old server loses the setting **This provider vouches for email addresses**, so only turn
that off when the last old server is replaced. It also accepts every Google sign-in as proof, and cuts names of SCIM
groups at 80 characters.

## Signing in and access since 0.3.0

**Upgrade at a quiet moment.** The database changes while people may still be working on a server with the earlier
version. In those seconds a request can fail, and sometimes a message is refused. The sender sees this and can send it
again.

**Before the upgrade, if you have your own proxy** in front of Lockroom, check that it passes on the host name that people
use. In nginx that is `proxy_set_header Host $http_host;`. `X-Forwarded-Host` works too, if the IP address of the proxy
is in `TRUST_PROXY`. Without the host name, people who do not use the URL in `PUBLIC_URL` do not get a live connection,
and new messages do not appear automatically. The log then says "a live connection from another site was refused". The
Caddy in the Compose file already does this.

**After the upgrade**, first [check for strangers](#check-for-strangers-after-the-upgrade). Then:

- **Load Lockroom again** in windows that were open. If you do not, they can ask people to sign out, sign in and repeat a
  change.
- **Everybody who is signed in has to confirm once who they are**, at their first important change. A script that signs
  in with a password and works in Administration for longer than 15 minutes is refused with `confirm_required`. Give it
  a [personal access token](api-guide.md#authentication), let it [confirm](api-guide.md#confirming-who-you-are), or
  change **Minutes until asked who you are again** under **Administration → Registration and sessions**.
- **Check the access policies.** Each set of attributes that rooms required is now one policy under **Administration →
  Access policies**, with a name such as "Requires finance". Members do not see that name, only that there is a policy.
  Give it your own name if they can know it. Its page lists the people who stayed in a room without meeting the policy.
  **Hold the policy for them too** removes them, and so does a change to the conditions of the policy.
- **Check the roles.** A role that could manage all rooms can now manage access policies. The admin role, and your own
  roles that open every page of Administration, can now view every page, including data-loss rules and scheduled
  exports.
- **Check the accounts that a provider made**, if you had a provider that lets anybody in besides your own. Lockroom counts
  the email addresses of those accounts as confirmed.
- **SCIM with more than one sign-in provider:** turn on **This provider vouches for email addresses** for your own
  OpenID Connect provider. This is for people who sign in through that provider for the first time from now on, because
  they can lose the connection when SCIM finds them. Nearly everybody who already has an account keeps the connection
  ([Accounts nobody confirmed](identity.md#accounts-nobody-confirmed)).
- **Active Directory and other directories with IDs in bytes:** the first sync writes these IDs in another form. That
  sync can run twice or stop halfway. The next one finishes it.
- **Bots and scripts** that write to people by id, or add them to rooms, need the permission **Find users and browse
  channels**, or a room they share with them. Otherwise Lockroom answers `user_not_found`.
- **Your own roles that manage users or roles** can no longer give away rights that they do not have, or change
  people with more rights. An owner can. This also applies to invitations, imports, SCIM and the groups of a sign-in
  provider. In earlier versions these roles could take over the account of an owner, so check under **Administration →
  Users** that the owners are who you expect.
- **A provider's group can no longer give the guest or bot role.** People who got the guest role that way keep it until
  you remove it.
- **Open guest invitations** keep their rooms, except direct messages, customer conversations and, since 0.3.1, [some
  private rooms](#private-rooms-since-031). Check them.
- **A role that is the only one somebody has** cannot be deleted. Give those people another role first.
- **Guests, and others who cannot find users,** now only see who is online among people they share a room with.

Mail for a new password is sent a moment after the request. If the mail server cannot be reached, Lockroom tries again.

### Check for strangers after the upgrade

This is only for upgrades from version 0.2.0. In that version, a stranger could sign in to an account without a password
in Lockroom: a bot, or somebody who was added through a provider, a directory, SCIM or an import. Accounts with a password
were safe, and two-factor sign-in was still required. The new version prevents this, but does not end existing sessions
and access tokens. Check the following once every server runs the new version:

1. Under **Administration → Audit log**, search for `auth.login` and choose **Export CSV**. The file has the latest
   10,000 entries. Choose dates to get older ones.
2. Look at the column `details`. `via` means a sign-in through a provider or a directory, and `twoFactor` one with a
   second step. An empty one (`{}`) is a sign-in with a password in Lockroom. From 0.4.0 on, `with` always says how
   somebody signed in.
3. An empty one is suspicious for a bot, and for somebody who never had a password in Lockroom. The columns `at` and `ip`
   show when it was and from where. People who were imported or added by an administrator may have chosen a password
   since then, so ask them.
4. For such an account, choose **Sign out everywhere** in its menu under **Administration → Users**. That ends its
   access tokens as well, so a bot needs a new one.
5. Search the audit log for the name of that account, to see what was done with it. Check its roles, and who the owners
   are. The audit log does not show which messages were read, so assume that everything the account could read was read.

### While two versions run

With more than one server, old and new ones work side by side for a while. An old server does not know the new features.
Until the last old server is replaced, strangers can still use it to get into accounts without a password. So do not
leave it running, and keep Lockroom off the internet until then if you can. Also:

- **Do not use new features:** passkeys, signing in without a password, access policies that ask for more than the
  attributes they had, file rules, locked profile fields, password rules and locks, CAS, and the new settings of SAML
  and other providers. An old server does not apply them, and with a CAS provider its sign-in page can lose the buttons
  of all providers.
- **Do not save a sign-in provider.** An old server loses the settings it does not know.
- **Do not change what a room requires.** The new servers check this once an hour. Until the next check, they let in
  people who should be kept out after the change.
- **People who get a provider's group through an old server** can only read the rooms that require it after signing in
  again.
- **Try again** when a sign-in through SAML fails once, a list or a role cannot be opened, or a change is not found.
- **Customer channels** such as WhatsApp can be refused by an old server. The service then sends the message again. We
  did not test this.
- **A theme** chosen on an old server has to be chosen again. A device that is signed out disappears from an old server
  within half a minute.

Lockroom refuses to turn passwords off, to close a team, or to let somebody find only their own teams, while an old server
runs, and for a minute and a half after one stopped unexpectedly. **Never start an older server again once a team is
closed:** it shows the rooms and people of that team to everybody. To go back, use the backup ([If something goes
wrong](#if-something-goes-wrong)).

## Calls since 0.3.0

LiveKit's own relay is on in the new Compose file, so that browsers in a call no longer ask public
STUN servers for their IP address. When you run LiveKit with `--profile calls`:

- Open port 3478 (UDP) in the firewall, as well as 7881 and 7882. Calls also work without it.
- If another program uses that port, choose another one with `LIVEKIT_TURN_PORT` in `.env`.
- On a network without internet, set `LIVEKIT_NODE_IP` in `.env`
  ([Without internet](calls.md#without-internet)).

Your own LiveKit server keeps its own configuration. Turn on the relay there as well ([Call quality, firewalls and
TURN](calls.md#call-quality-firewalls-and-turn)).

With two or more replicas on Kubernetes, upgrade at a moment without calls ([Kubernetes](#kubernetes-helm)).

Users can now invite anybody to a meeting by email, also people outside your organisation. If you do not want that,
remove **Invite others to meetings by email** from a role under **Roles**, or turn guest links off for everyone.

## Installation and licence since 0.3.0

- **Docker Compose:** take the new `docker-compose.yml` and `.env.example` from the deploy files. Your `.env` keeps
  working as it is.
- **Own brand and telephony:** a licence from before this version does not include them. Ask for a new one.
- **The URL of your mail server** only accepts options about the connection after the `?`, such as `requireTLS` and
  `tls.rejectUnauthorized`. Lockroom ignores the rest.
- **When a licence lapses**, WhatsApp, SMS and Telegram channels, the audit stream, scheduled compliance exports and
  connected workspaces pause until there is a valid licence again. Nothing is lost.

## Customer conversations since 0.3.0

You do not have to do anything for the chat, the support mailbox and your existing channels. They keep working, and your
support mailbox is now an inbox under **Customer conversations → Set-up → Channels**. After the upgrade, check these:

1. Choose **Check now** on that inbox, to see that it still reads your mail.
2. Your own roles, if agents have one. **Start customer conversations**, **Make and send campaigns**, **Delete closed
   customer conversations** and **Supervise customer service of their own units** were only added to Lockroom's own roles.
   Tick them in your own roles where needed. Your roles that answer customers can now also invite a colleague, block a
   contact and send a transcript. Remove that where you do not want it.
3. **Calls to customers**, under **Administration → Conversation settings**: this is on. Turn it off if agents should
   not call visitors.
4. **Customers can delete their data**, under **Set-up → Customers and their data**. This is on as well.
5. Your privacy statement. Agents now see which pages of your website a customer visits during a chat, and reports keep
   figures about agents until you choose after how many months they are deleted ([What is kept of
   agents](livechat-reports.md#what-is-kept-of-agents)).
6. `RATE_LIMIT_CHATS_PER_IP`, if many people chat from one office. At most 20 chats can start from one IP address in an
   hour.

If you have many chats and contacts, the migration takes longer, because Lockroom calculates their figures once.

These work differently from before:

- **Answers by email and on messaging channels are sent in the background.** If one does not arrive, the conversation
  says so, with **Send again**.
- **A new channel cannot call a server inside your own network** until its host name is among the **Internal hosts
  integrations may call**. Your existing channels keep working.
- **Customers see the cards of your bots and extensions**, also in chats that were already open. Check what your bots
  post there.
- **Only a person's answer counts as the first answer.** Before, an answer from a bot counted too. Lockroom has
  recalculated your existing figures. A target can now count business hours only. Your minutes to a first answer have
  not changed.
- **The PDF of a conversation has what the customer read**, without the internal notes. To include those, open
  **Print**, tick **Include internal notes** and choose **Download PDF** there.
- **Threads stay between colleagues.** Before, they were also sent to customers who wrote by email, WhatsApp, SMS or
  Telegram. A transcript for agents includes them, but the customer never gets them.
- **The URL of a page is saved without the part after `?` or `#`**, also in existing conversations.
- **An email conversation begins with its subject.**
- **The mailbox for answers to notifications** can no longer be the same as the mailbox of a customer service inbox.

## Your own scripts since 0.3.0

Signing in and access:

- For `confirm_required`, see [Signing in and access](#signing-in-and-access-since-030).
- `permissions` in `GET /api/v1/me` and `GET /api/v1/admin/roles` leaves out the new permissions. They are in
  `newPermissions` next to it. Send both when you change a role.
- Changing a room's level or team can be refused with `people_would_leave`, and a profile field with `field_has_values`,
  `people_would_lose_access` or `choice_in_use`, until you confirm that you want this ([Errors](api-guide.md#errors)).
- Signing in through a directory that cannot be reached now answers 503 with `directory_away` instead of 401. Your
  monitoring may notice that.
- A provider that an access policy names cannot be deleted: `provider_in_policy`.
- A program that is sent as a picture is refused with 400 and `file_type`.
- A file that is too large is refused with 413 and `file_too_large`. The logo of the widget, the import of contacts and
  your own sounds return 400. Before, some uploads returned `fst_req_file_too_large`.

Customer conversations:

- The texts of the chat on your website and the minutes to a first answer moved out of `PATCH /api/v1/admin/settings`.
  The keys `livechat.title`, `livechat.titleNl`, `livechat.intro`, `livechat.introNl` and the four `livechat.sla…` are
  now refused there. Use `livechat.texts`, which has every language, and `PUT /api/v1/livechat/priorities`. Your
  settings are kept.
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
- Outgoing webhooks now also get `livechat.requeued`, `livechat.transferred`, `livechat.held`, `livechat.resumed` and
  `livechat.target_missed`. Each event also has your own fields, the priority, how the customer was verified, and the
  outcome ([Customer conversation events](api-guide.md#customer-conversation-events)).
- In extensions, an error about your input starts with `invalid_input: `.

## If something goes wrong

- If the new version does not become ready, its log says why (bad settings are listed by
  name). Fix the setting and start it again.
- To go back, restore the backup taken before the upgrade and start the previous image with the same `SECRET_KEY`.
  Versions before 0.4.0 are only available as `ghcr.io/velarixx/relay`, so change the name back too:
  `RELAY_IMAGE=ghcr.io/velarixx/relay:0.3.4`, or `image.repository` and `image.tag` with Helm. With Docker Compose,
  `docker compose run --rm restore <folder name>` empties the database first
  ([Backups](operate.md#backups)); on Kubernetes, follow [Restoring on
  Kubernetes](high-availability.md#restoring-on-kubernetes). Migrations only move forward, so an older version cannot
  run on a database that a newer one has already migrated. That is why you need the backup.

## Versions

Lockroom follows semantic versioning. Patch and minor releases upgrade in place. What you have to do is under **Upgrade
notes** in the release notes. You never have to install the versions in between. You can always go straight from any
older version to the newest. See [Support](support.md#versions) for which versions receive fixes.
