# Operating Lockroom

[Documentation](README.md) › Operate

Day-to-day running of a Lockroom server: health checks and monitoring, backups, new versions,
Administration, extensions and search.

## Health and monitoring

- `/healthz` answers as long as the process runs. `/readyz` only answers if Postgres, Valkey and the file storage do.
  Use them for container and load-balancer health checks.
- `/metrics` serves Prometheus metrics: request durations, live connections, messages sent and background job runs, plus
  Node.js process figures and [figures about calls](#figures-about-calls). `deploy/grafana/relay-dashboard.json` is a
  ready-made Grafana dashboard for them. Set `METRICS_TOKEN` to keep the metrics private.
- With a [virus scanner](security.md#virus-scanning), `relay_file_scans_total` counts the checks by `outcome`, and
  `relay_file_scans_waiting` says how many files are waiting. Every server reports the same number for the second one,
  so take the highest and not the sum. Set an alert for when it stays above zero for ten minutes.
- **Administration → Overview** shows people, rooms, messages and storage use.
- Logs are JSON on standard output, one line per request or event, without cookies, tokens or what people wrote. Set
  `LOG_LEVEL=debug` to see more while you look into a problem.

### Customer conversations in the background

Work for customer conversations that does not happen immediately runs as a background job. `relay_job_runs_total` counts
each job by its name in `job`, and by `outcome`:

| Job                                           | What it does                                                                                  | When                              |
| --------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------- |
| `livechat-email`, `livechat-email-read`       | Reads the inboxes                                                                             | every minute                      |
| `livechat-channel-in`, `livechat-channel-out` | Receives messages, and sends answers                                                          | at once                           |
| `livechat-channel-sweep`                      | Retries messages that did not go through                                                      | every minute                      |
| `livechat-autoclose`                          | Puts on hold, closes, gives back or passes on chats that were silent, left or not answered    | every minute                      |
| `livechat-sync-agents`                        | Takes customers away from people who are no longer agents                                     | every minute                      |
| `livechat-target`, `livechat-alert`           | Warns about targets, and tells agents about customers                                         | every minute, and at once         |
| `livechat-campaigns`                          | Sends campaigns, within their hours and speed                                                 | every minute                      |
| `livechat-code-mail`, `livechat-transcript`   | Mails codes and transcripts                                                                   | at once                           |
| `livechat-erase`                              | Deletes customers with many chats, and what customers deleted themselves                      | at once, and again while it fails |
| `livechat-tidy`                               | Removes old codes, visitors who never wrote, and figures that are past the time you keep them | every night at 3:20 UTC           |

`/metrics` does not contain figures about customers. You can see who is waiting and how fast they are helped under
**Monitoring** and **Reports** ([Livechat: reports](livechat-reports.md)). The limits, such as the size of a mail or the
number of messages a minute, are fixed and are listed in the livechat guides. You can only set `RATE_LIMIT_CHATS_PER_IP`
yourself, in the environment.

### Access, tokens and devices in the background

These jobs are in the same figures. The times are UTC:

| Job                                              | What it does                                                                                                                                          | When                      |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| `access-ask`                                     | Asks your [outside policy service](admin-guide.md#outside-policy-service) again                                                                       | every minute, and at once |
| `token-reminders`                                | Looks for access tokens that expire within a week                                                                                                     | every day at 6:41         |
| `token-mail`                                     | Mails their owners                                                                                                                                    | at once                   |
| `device-pins-check`                              | Checks whether your server still shows the [keys that the mobile app expects](device-policy.md#what-you-hear), and sends a mail if something is wrong | every day at 5:17         |
| `oauth-keys`                                     | Renews the key that signs for your other applications, once a year                                                                                    | every day at 3:29         |
| `file-scan` and others that begin with it        | Sends files to the virus scanner                                                                                                                      | at once, and every minute |
| `name-rule`                                      | Hides full names again if an older server left them visible                                                                                           | every ten minutes         |
| `status-tell`                                    | Tells every server from whom a status is hidden, if that failed the first time                                                                        | when needed               |
| `sessions-ended`                                 | Closes the open pages and calls of people who were signed out                                                                                         | at once                   |
| `device-mail`, `address-mail`, `guest-link-mail` | Mails about a new device or a changed email address, and sign-in links for guests                                                                     | at once                   |

### When something Lockroom uses is away

- **Valkey:** `/readyz` says not ready, and Lockroom does not work normally until Valkey is back. In the meantime, the limits on
  [the requests of a token, a user or an IP address](admin-guide.md#api-access) do not refuse anybody, even if Valkey is only
  slow. The log then says "requests are let through without counting them".
- **The outside policy service:** nobody is removed from a room, but a room closes to users once their earlier approval
  expires. [Outside policy service](admin-guide.md#outside-policy-service) explains what to do.
- **The virus scanner:** new files wait and are checked when it is back
  ([Virus scanner](admin-guide.md#virus-scanner)).
- **The mail server:** Lockroom retries mail about accounts, devices and tokens at least every hour, for about three days.
  It only retries a sign-in link for a guest for a few minutes.

### Figures about calls

| Name                                                              | What it counts                                                      |
| ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| `relay_calls_active`, `relay_call_participants_active`            | Current calls, and the members and guests in them                   |
| `relay_calls_started_total`, `relay_calls_ended_total`            | Calls by kind and by the service that runs them, and how they ended |
| `relay_call_duration_seconds`                                     | How long answered calls lasted                                      |
| `relay_call_joins_total`, `relay_call_failed_joins_total`         | Joins, and browsers that could not connect                          |
| `relay_call_packet_loss_percent`, `relay_call_round_trip_seconds` | What the browsers in calls measured                                 |
| `relay_call_recordings_total`, `relay_call_transcripts_total`     | Recordings and transcripts that finished or failed                  |

With more than one Lockroom server, take `max` of the two `_active` figures and not `sum`, because every server reports the
number for the whole workspace. Add up the others as usual. The figures never name a room or a user.

LiveKit has its own figures, such as traffic and load. Set `prometheus_port: 6789` in LiveKit's configuration and let
Prometheus read that port as well. Keep the port inside your network.

## Backups

A backup is a folder with the database (a Postgres dump), every stored file and a small manifest. Schedule a daily
backup and keep copies on another machine. You can only use a backup together with your `SECRET_KEY`, which decrypts the
secrets stored in the database.

**With Docker Compose**, in `deploy/compose`:

```sh
docker compose run --rm backup
```

This makes a new folder, named after the time, in `backups` (or in the folder that `BACKUP_DIR` in `.env` names). In a
scheduled job, which has no terminal, add `-T`. This cron line makes a daily backup at 03:00 and keeps fourteen days:

```sh
0 3 * * * cd /srv/relay/deploy/compose && docker compose run --rm -T backup && find backups -mindepth 1 -maxdepth 1 -mtime +14 -exec rm -rf {} +
```

Also copy the `backups` folder somewhere else, such as another machine or object storage. If the disk fails, a backup on
the same disk is lost too. To restore a backup, on the same machine or a new one:

```sh
docker compose stop relay
docker compose run --rm restore <folder name>
docker compose up -d
```

A restore first empties the database and then loads the backup. It also replaces the stored files with those of the
backup, so everything newer is lost. The `.env` must have **the same `SECRET_KEY`** as when the backup was made.

**On Kubernetes**, Lockroom keeps everything in your Postgres database and your S3 bucket. See [High availability and
disaster recovery](high-availability.md#backups-on-kubernetes).

We test every release by wiping a workspace and restoring it from a backup.

## New versions

The **Overview** page of Administration says when a newer Lockroom has been released. To find out, Lockroom asks the vendor's
site which version is newest. That request does not contain anything about your server, not even the version it runs. If
your server should not make this request, turn it off under **Administration → General**. The [upgrade
guide](upgrade-guide.md) explains how to upgrade, and the [release notes](release-notes.md) say what changed.

## Licence

You do not need a licence for Community features. For Enterprise features you need a subscription or an offline key,
which you enter under **Administration → Licence**. [Editions](editions.md) lists what each edition includes.
[Licensing](licensing.md) describes keys, seats and renewals.

## Administration

People with the right permission see **Administration**, the shield icon among the areas at the far left ([the
administrator guide](admin-guide.md#the-administration-area) shows it). Its pages are listed at the side in groups
(Workspace, Users and permissions, Rooms, Sign-in and security, Compliance, Integrations, Calls, Search, AI, Customer
conversations, Reports, Licence), and **Back to chat** at the top of the list takes you back. Use the box above the list
to filter it. Type part of the name of a page or a setting, such as "password", to see only the pages that have it, with
the setting below them.

- **Users** — invite, create, deactivate and reactivate accounts. You can reset two-factor sign-in and passkeys, set a
  password or end a lock ([Passwords and locks](identity.md#passwords-and-locks)), and change roles. You can also choose
  whether somebody can find everyone or [only their own teams](admin-guide.md#closed-teams). People you deactivate are
  signed out everywhere at once.
- **Roles** — a table with the permissions, in groups, down the side and the roles across the top. Use the filter above
  it to find a permission. You can adjust the roles that come with Lockroom (owner, admin, [four for a part of
  Administration](admin-guide.md#roles), member, guest, bot, customer service, customer service supervisor and customer
  service manager) and add your own roles. The owner of a room chooses its moderators. Two permissions are useful to
  know: **groups.manage** lets people create user groups such as @design, and **message.urgent** lets them send urgent
  messages, which remind people until they acknowledge them. At first, only admins have both.
- **Rooms** — every room in the workspace, including private ones, to manage or remove. **Without an owner** shows the
  rooms that nobody owns. With **Choose an owner** you give such a room to a member who is in it. **Manage team** opens
  the page of a team. If **Public reading** is on under Registration and sessions, **Open to public reading** in a
  channel's menu lets people without an account read the channel at `/public`, including older messages. They see names,
  messages, files and reactions, but never email addresses or other rooms. Usernames in messages, topics and file
  descriptions are shown as names. A username that is part of a URL or of code in a message stays as it was written. You
  cannot open private, encrypted, archived, shared and restricted rooms. If a channel becomes one of these, or joins a
  team, it closes at once. It stays closed when that ends. If you turn **Public reading** off, every channel closes, and
  you have to open each one again yourself.
- **Access policies** (Enterprise) — who may be in which rooms, by group, kind of account and profile fields; see
  [Access policies](admin-guide.md#access-policies). Rooms that required attributes in an earlier version now have a
  policy here.
- **Invitations** — invitation links with an expiry and a use limit.
- **General** — workspace name, announcement banner, the default theme and accent colour, logo,
  favicon, a picture and text for the sign-in page, and links to your own terms, privacy
  statement and help.
- **Own brand** (Enterprise) — see [Own brand](#own-brand).
- **Messages and files** — whether and for how long people may edit and delete what they sent, who sees the earlier
  versions, previews of links and pictures from other sites, retention, what a notification shows, file limits, whether
  files may have a public link, and whether pictures keep the place and camera they were taken with. **Map link** is the
  map that opens from a shared location. Without one, people only see the coordinates. Below these settings you can add
  **Notification sounds** that people can choose (MP3, WAV or OGG).
- **Email** — the mail server, with a test button, and the mailbox for answers. If **Answer notification email by
  email** is on, notification email has that mailbox as its reply address, each room or thread gets its own email, and
  Lockroom reads the mailbox over IMAP every minute. Lockroom only accepts an answer from the email address on the account,
  within 30 days and with the proof that was in the notification. It posts the answer if the person may still write in
  the room. For this, set **Notification content**, under **Messages and files**, to **The message text**, because
  people cannot answer a message that they do not see. Emails from encrypted rooms, and from rooms that only open in
  some places, never contain text. This setting does not apply to answers and transcripts to customers, or to what a
  customer writes while nobody is there. Use a separate mailbox for this, and not the one for customer conversations.
- **Permission schemes** (Enterprise) — one set of rules for posting, replying and adding people that you can use for
  many teams and rooms; see [Permission schemes](admin-guide.md#permission-schemes).
- **Registration and sessions** — registration mode (open, invite-only, closed), the email domains people may sign up
  from, whether an administrator approves each new account, email verification, [rules for passwords and
  locks](identity.md#passwords-and-locks), whether [a passkey](identity.md#passkeys) is enough to sign in, how long a
  sign-in lasts, and how soon people [confirm again](identity.md#before-important-changes) who they are. Accounts that
  are waiting for approval are above the list under **Users**. People who set a status can pick one of the **Suggested
  statuses**. With Enterprise, **Starting sections** gives new members a room list that is already organised. Here you
  also set the rules for [guests](admin-guide.md#guests), for [names and
  email addresses](admin-guide.md#names-and-email-addresses) and for [direct messages and
  privacy](admin-guide.md#direct-messages-and-privacy), and the longest life of access tokens.
- **Single sign-on** — sign-in through your identity provider; see [Identity](identity.md). **Try it** shows what a
  provider sends before anybody uses it. You can require two-factor sign-in per role, under **Roles**.
- **Applications** — other applications that users sign in to with their Lockroom account; see
  [Sign in with Lockroom](sign-in-with-lockroom.md).
- **Devices** (Enterprise) — every browser and app that is signed in. You can sign out, wipe or approve each one; see
  [Every device](device-policy.md#every-device).
- **Conversation settings** — the chat widget on your website, how customers get to an agent, settings that depend on
  time, offline messages, the score and calls to customers; see [Livechat](livechat.md). Email inboxes and messaging
  channels are under **Customer conversations → Set-up → Channels**, in the area where the people who answer customers
  work every day.
- **AI assistant** — the models that answer, and how much they are used; see [AI assistant](ai-assistant.md).
- **Integrations** — bots, incoming and outgoing webhooks, and slash commands; see the
  [API guide](api-guide.md).
- **Access tokens** — every token of users and bots. You can revoke some or all of them; see [Access
  tokens](admin-guide.md#access-tokens).
- **API access** — limits on requests, and the websites that may call the API or show Lockroom in a frame; see
  [API access](admin-guide.md#api-access).
- **Profile fields** — fields that every profile can show (text, a choice from a list, or a link). You can make them
  searchable in the list of people, fill them at each sign-in from a claim, SAML attribute or LDAP attribute, or lock
  them so that only you can fill them in; see [Profile fields](admin-guide.md#profile-fields).
- **Import** — people from CSV, a Mattermost or Slack export, or the Lockroom import format; you can try each import first
  without changing anything (see [Importing data](import-format.md)).
- **Audit log** — every admin and security event. You can search it and export it as CSV.
- Enterprise pages: see [Editions](editions.md). Without a licence they stay in the list, marked **Enterprise**. If you
  open one, it only says what the page is for and that you can enter a licence on the **Licence** page. **Access
  policies**, **Permission schemes**, **Classification** and **Devices** do open, so that you can remove [what still
  counts](editions.md#when-a-licence-ends).

When you change something on a page with settings, a bar appears at the bottom with **Save changes** and **Discard**. If
you leave the page with unsaved changes, Lockroom asks you first. The audit log records every change and who made it.

The lists of Administration (users, rooms, invitations, guests, the audit log and flagged messages) all work the same
way. There is a search box above the list, and you can click a column heading to sort. Below the list are **Previous**
and **Next** with the number of rows found. The menu at the end of a row shows what you can do with it. The room list
shows how many messages each room has. That is everything users wrote that is still there, including replies in threads.

### New in the audit log

If another system reads the audit log, from the CSV or the audit stream, these actions are new since 0.4.0:

| About               | Actions                                                                                                                                                                            |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Signing in          | `auth.login_stopped`, `account.email_changed`                                                                                                                                      |
| Access tokens       | `token.revoked_several`, `token.limit_applied`                                                                                                                                     |
| Other applications  | `oauth_app.created`, `oauth_app.updated`, `oauth_app.deleted`, `oauth_app.secret_renewed`; `oauth.allowed` and `oauth.removed` when a user allows an application or withdraws that |
| Devices             | `devices.signed_out`, `devices.approved`, `devices.approval_taken_back`, `devices.wipe_requested`, `devices.wipe_cancelled`, `devices.wiped`, `devices.pins_in_use_changed`        |
| Access and rooms    | `access.service_changed`, `scheme.created`, `scheme.changed`, `scheme.deleted`, `room.scheme_changed`, `marking.changed`                                                           |
| Files               | `file.infected`, `file.released`, `file.held_deleted`, `file_scanner.older_started`                                                                                                |
| Users and providers | `user.picture_changed`, `identity_provider.proxy_secret`                                                                                                                           |

The tokens that an application gets when somebody signs in to it are not in the audit log.

### Own brand

With an Enterprise licence, you can change more than the logo and colour under Administration → Own brand:

- **Name:** the name of your workspace replaces the name Lockroom in the app, on the sign-in pages, in email and when
  someone installs the web app. Administration keeps the name Lockroom. The desktop and mobile apps keep their own name and
  icon on the device.
- **Home page:** a page that you write like a message. It is above the rooms in the list, and people who have not opened
  a room yet start there. Guests do not see it.
- **Themes:** which themes people may choose. The high-contrast themes are always available.
- **Team themes:** members of a team see the theme of that team, unless they chose one themselves.
- **Style sheet:** CSS that Lockroom adds to every page after its own. Scripts, and files from other sites, are not loaded.
  Lockroom's class names can change between versions. The colour variables (`--accent`, `--surface`, `--text`) and the
  `data-testid` attributes change least. If a style hides something you need, open Lockroom with `?styles=off` at the end
  of the URL. That tab then does not use the style sheet.

When the licence ends, pages look like standard Lockroom again. Your settings are kept and come back with a new licence.

## Extensions

**Administration → Extensions** lists the installed extensions: those that come with Lockroom (GitHub, GitLab, Jira, web
feeds, alerts, calendars, mail to room, BigBlueButton, Jitsi Meet and polls), those installed from the catalogue, and
any in the folder named by `EXTENSIONS_DIR`. Each card says exactly what the extension may do. When you turn it on, it
can do that and nothing more. Fill in the settings an extension needs on its card, such as the URL of your Jira or a
shared secret. Lockroom stores secrets encrypted and never shows them again. If an extension receives calls from another
system, its card shows the URL to give that system.

Each extension runs in its own sandboxed process with 64 MB of memory. It can only read its own folder, and has no
access to the network, other programs or the server settings. A call that takes longer than three seconds is stopped.
For anything else, such as posting, storing its own small amount of data or fetching from the URLs it is allowed to use,
it has to ask Lockroom, and Lockroom checks the request. Extensions never see encrypted rooms. If an extension fails, its card
shows the last problem.

### The catalogue

The **Catalogue** at the top of the page lists the extensions that the Lockroom team publishes, with their versions and
what each may do. **Install** downloads the extension's bundle and checks its signature against the key built into
Lockroom. Lockroom refuses a bundle that is unsigned or was changed. When there is a later version, its row shows **Update to
…**. Nothing is updated until an admin chooses this. In a cluster, every server has an installed extension within a
minute.

On a server without internet access, download the bundle from the extensions page of the Lockroom website and choose it
under **Upload a bundle**. Lockroom checks it in the same way.

### Mail to room

The mail extension gives a room an email address (`/mail address`). Your mail server passes the mail for that domain to
Lockroom with `deploy/mail-to-room/relay-mail.mjs`, which comes with these guides. Its first lines show a Postfix example.
Fill in the domain and a token on the extension's card, and give the script the URL on the card and the same token.

To write your own extension, see [Writing an extension](extension-guide.md).

## Search

By default, search runs in Postgres and needs nothing else. It finds words in messages and in the text of attached PDF,
office, OpenDocument and plain-text files. People only find what is in rooms they may read. Search never finds anything
in encrypted rooms.

Large workspaces can use **OpenSearch** for search (Enterprise). Set `OPENSEARCH_URL` (and `OPENSEARCH_USERNAME` and
`OPENSEARCH_PASSWORD` if the cluster needs them) and restart. Then choose **Rebuild index** under **Administration →
Search**. This copies every message that people may search into the index named by `OPENSEARCH_INDEX` (`relay-messages`)
and shows its progress. From then on, every new, edited or deleted message is updated in the index within moments. Lockroom
still decides who may read what on every search, and checks every result against the database before it shows it, so
nobody gets to see more through the index.

People can find files by their name as well as by their text. An index built before this version does not contain file
names, so choose **Rebuild index** once after upgrading.

If Lockroom cannot reach the cluster, it uses the built-in search instead, and a notice across Administration says since
when. Lockroom goes back to OpenSearch automatically once it answers again. Rebuild the index if it was down for a long
time.
