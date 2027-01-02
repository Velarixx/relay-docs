# Operating Relay

[Documentation](README.md) › Operate

Day-to-day running of a Relay server: health checks and monitoring, backups, new versions,
Administration, extensions and search.

## Health and monitoring

- `/healthz` answers while the process runs; `/readyz` only when Postgres and Valkey answer.
  Use them for container and load-balancer health checks.
- `/metrics` serves Prometheus metrics: request durations, live connections, messages sent
  and background job runs, plus Node.js process figures. `deploy/grafana/relay-dashboard.json`
  is a ready-made Grafana dashboard for them. Set `METRICS_TOKEN` to keep it private.
  [Figures about calls](#figures-about-calls) are among them.
- **Administration → Overview** shows people, rooms, messages and storage use.
- Logs are JSON on standard output, one line per request or event, without cookies, tokens or what
  people wrote. `LOG_LEVEL=debug` shows more while you look into a problem.

### Customer conversations in the background

Everything about customers that does not happen at once runs as a background job. `relay_job_runs_total` counts each by
its name in `job`, and by `outcome`:

| Job                                           | What it does                                                                         | When                              |
| --------------------------------------------- | ------------------------------------------------------------------------------------ | --------------------------------- |
| `livechat-email`, `livechat-email-read`       | Reads the inboxes                                                                    | every minute                      |
| `livechat-channel-in`, `livechat-channel-out` | Takes in messages, and sends answers                                                 | at once                           |
| `livechat-channel-sweep`                      | Tries again what did not go through                                                  | every minute                      |
| `livechat-autoclose`                          | Puts on hold, closes, gives back and passes on what was silent, left or not answered | every minute                      |
| `livechat-sync-agents`                        | Takes customers from who no longer is an agent                                       | every minute                      |
| `livechat-target`, `livechat-alert`           | Warns of targets, and tells agents of customers                                      | every minute, and at once         |
| `livechat-campaigns`                          | Sends campaigns, within their hours and speed                                        | every minute                      |
| `livechat-code-mail`, `livechat-transcript`   | Mails codes and transcripts                                                          | at once                           |
| `livechat-erase`                              | Deletes customers with many chats, and what customers deleted themselves             | at once, and again while it fails |
| `livechat-tidy`                               | Removes old codes, visitors who never wrote, and figures older than you keep them    | every night at 3:20 UTC           |

There are no figures about customers in `/metrics`: who waits and how fast they are helped is under **Monitoring** and
**Reports** ([Livechat: reports](livechat-reports.md)). What may be read or sent at most, such as the size of a mail or
the number of messages a minute, is fixed and stands in the livechat guides. `RATE_LIMIT_CHATS_PER_IP` is the one you set
with the environment.

### Figures about calls

| Name                                                              | What it counts                                                    |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `relay_calls_active`, `relay_call_participants_active`            | Calls going on, and the members and guests in them                |
| `relay_calls_started_total`, `relay_calls_ended_total`            | Calls by kind and the service that holds them, and how they ended |
| `relay_call_duration_seconds`                                     | How long answered calls lasted                                    |
| `relay_call_joins_total`, `relay_call_failed_joins_total`         | Joins, and browsers that could not connect                        |
| `relay_call_packet_loss_percent`, `relay_call_round_trip_seconds` | What the browsers in calls measured                               |
| `relay_call_recordings_total`, `relay_call_transcripts_total`     | Recordings and transcripts that finished or failed                |

With more than one Relay server, take `max` of the two `_active` figures and not `sum`: every
server reports the number for the whole workspace. Add the others up as usual. No figure names a
room or a user.

LiveKit has figures of its own, such as traffic and load. Set `prometheus_port: 6789` in LiveKit's
configuration and let Prometheus read that port as well. Keep it inside your network.

## Backups

A backup is a folder holding the database (a Postgres dump), every stored file and a small
manifest. Schedule one daily and keep copies away from the machine. A backup is only useful
together with your `SECRET_KEY`, which decrypts the secrets stored in the database.

**With Docker Compose**, in `deploy/compose`:

```sh
docker compose run --rm backup
```

This writes a new folder, named after the time, under `backups` (or the folder named by
`BACKUP_DIR` in `.env`). From a scheduled job, which has no terminal, add `-T`. A daily backup
at 03:00 with cron, keeping fourteen days:

```sh
0 3 * * * cd /srv/relay/deploy/compose && docker compose run --rm -T backup && find backups -mindepth 1 -maxdepth 1 -mtime +14 -exec rm -rf {} +
```

Copy the `backups` folder somewhere else as well (another machine, object storage); a backup
on the same disk does not survive the disk. To put a backup back, on the same machine or a new
one:

```sh
docker compose stop relay
docker compose run --rm restore <folder name>
docker compose up -d
```

Restoring empties the database first and then loads the backup, and replaces the stored files
with the backup's, so nothing newer survives. The `.env` must carry **the same `SECRET_KEY`**
as when the backup was made.

**On Kubernetes**, Relay keeps everything in your Postgres database and your S3 bucket; see
[High availability and disaster recovery](high-availability.md#backups-on-kubernetes).

Every release is checked by wiping a workspace and restoring it from a backup.

## New versions

The **Overview** page of Administration says when a newer Relay has been released. To know, Relay asks
the vendor's site which version is newest; the question carries nothing about your server, not
even the version it runs. Switch it off under **Administration → General** if your
server should not make that request. Moving to a new version is described in the
[upgrade guide](upgrade-guide.md); what changed is in the [release notes](release-notes.md).

## Licence

Community features need no licence. Enterprise features need a subscription or an offline key,
entered under **Administration → Licence**. What each edition includes is listed under
[Editions](editions.md); keys, seats and renewals are described in [licensing](licensing.md).

## Administration

Everyone with the matching permission sees **Administration**, the shield icon among the areas
at the far left ([the administrator guide](admin-guide.md#the-administration-area) shows it).
Its pages are listed at the side in groups (Workspace, Users and permissions, Rooms,
Sign-in and security, Compliance, Integrations, Calls, Search, AI, Customer conversations,
Reports, Licence), and **Back to chat** at the top of the list leaves it. The box above the
list filters it: type part of a page's name or of a setting, such as "password", and the
pages that have it remain, with the setting named under them.

- **Users** — invite, create, deactivate and reactivate accounts; reset two-factor sign-in and
  passkeys; set a password or end a lock ([Passwords and locks](identity.md#passwords-and-locks));
  change roles; and choose whether somebody finds everyone or
  [only their own teams](admin-guide.md#closed-teams). Deactivated people are signed out everywhere
  at once.
- **Roles** — the permission matrix: permissions in groups down the side, roles across, and a filter
  above it that finds a permission by a word. The roles Relay comes with (owner, admin,
  [four for a part of Administration](admin-guide.md#roles), member, guest, bot, customer service,
  customer service supervisor and customer service manager) can be adjusted, and roles of your own
  added. Moderators are set per room, by the room's owner. Two permissions are worth knowing:
  **groups.manage** lets people create user groups such as @design, and **message.urgent** lets them
  send urgent messages, which remind people until acknowledged (both given to admins at first).
- **Rooms** — every room in the workspace, including private ones, to manage or remove. **Without an
  owner** shows the rooms that nobody owns; **Choose an owner** gives one of them to a member who is
  in it. **Manage team** opens the page of a team. With **Public reading** switched on under
  Registration and sessions, **Open to public reading** in a channel's menu lets people without an
  account read it at `/public`, older messages included. They see names, messages, files and
  reactions, and never email addresses or other rooms. Usernames in messages, topics and file
  descriptions are shown as names; only one that is part of a URL or of code in a message stays as
  it was written. Private, encrypted, archived, shared and restricted rooms cannot be opened, and a
  channel that becomes one, or joins a team, closes at once. It stays closed when that ends, and
  switching **Public reading** off closes every channel: open again on purpose what should be read.
- **Access policies** (Enterprise) — who may be in which rooms, by group, kind of account and
  profile fields; see [Access policies](admin-guide.md#access-policies). Rooms that required
  attributes in an earlier version have a policy here.
- **Invitations** — invitation links with an expiry and a use limit.
- **General** — workspace name, announcement banner, the default theme and accent colour, logo,
  favicon, a picture and text for the sign-in page, and links to your own terms, privacy
  statement and help.
- **Own brand** (Enterprise) — see [Own brand](#own-brand).
- **Messages and files** — whether and for how long people may edit and delete what they
  sent, who sees the earlier versions, previews of links and
  pictures from other sites, retention, what a notification shows, file limits, whether files
  may have a public link, and whether pictures keep the place and camera they were taken with.
  **Map link** is the map that opens from a shared position; without one, only the coordinates show.
  Below them you add **Notification sounds** that people can choose (MP3, WAV or OGG).
- **Email** — the mail server, with a test button, and the mailbox for answers. With **Answer
  notification email by email** on, notification email has that mailbox as its reply address, each
  room or thread gets an email of its own, and Relay reads the mailbox over IMAP every minute.
  Only an answer from the email address on the account counts, within 30 days and with the
  proof that the notification carried; it is posted if its author may still write in the room.
  Use a mailbox for this alone, and not the one for customer conversations.
- **Registration and sessions** — registration mode (open, invite-only, closed), the email domains
  people may sign up from, whether an administrator approves each new account, email verification,
  [rules for passwords and locks](identity.md#passwords-and-locks), whether
  [a passkey](identity.md#passkeys) is enough to sign in, how long a sign-in lasts, and how soon
  people [confirm again](identity.md#before-important-changes) who they are. Accounts that wait
  stand above the list under **Users**. **Suggested statuses** are offered to everyone who sets a
  status. With Enterprise, **Starting sections** gives new members a room list that is already in
  order.
- **Single sign-on** — sign-in through your identity provider; see [Identity](identity.md).
  **Try it** shows what a provider sends before anybody uses it. Two-factor sign-in is required per
  role, under **Roles**.
- **Conversation settings** — the chat widget on your website, how customers get to an agent, what works by the clock,
  offline messages, the score and calls to customers; see [Livechat](livechat.md). Email inboxes and messaging channels
  are not here but under **Customer conversations → Set-up → Channels**, in the area where the people who answer
  customers work day to day.
- **AI assistant** — the models that answer, and how much is used; see
  [AI assistant](ai-assistant.md).
- **Integrations** — bots, incoming and outgoing webhooks, and slash commands; see the
  [API guide](api-guide.md).
- **Profile fields** — fields every profile can show (text, a choice from a list, or a link),
  optionally searchable in the list of people, filled at each sign-in from a claim, SAML attribute
  or LDAP attribute, or locked so that only you fill them; see
  [Profile fields](admin-guide.md#profile-fields).
- **Import** — people from CSV, a Mattermost or Slack export, or the Relay import format; each
  can be tried first without changing anything (see [Importing data](import-format.md)).
- **Audit log** — every admin and security event, searchable and exportable as CSV.
- Enterprise pages: see [Editions](editions.md). Without a licence they stay in the list,
  marked **Enterprise**; opening one says what it is for and that a licence is entered on the
  **Licence** page, and shows nothing else. **Access policies** opens, so that you can turn off what
  is on.

A page of settings has no Save button until you change something: then a bar appears at the
bottom with **Save changes** and **Discard**, and leaving the page with changes not yet saved
asks first. Every change made there is written to the audit log with who made it.

The lists of Administration (users, rooms, invitations, guests, the audit log and flagged messages)
all work the same way: a search box above the list, column headings that sort when chosen,
**Previous** and **Next** below it with the number of rows found, and what can be done to a row
in the menu at its end. The room list shows how many messages each room holds: what users wrote
and is still there, replies in threads included.

### Own brand

With an Enterprise licence, Administration → Own brand goes beyond logo and colour:

- **Name:** the workspace's name replaces Relay's in the app, on the sign-in pages, in email and
  when someone installs the web app. Administration keeps the name Relay. The desktop and mobile
  apps keep their own name and icon on the device.
- **Home page:** a page written like a message. It stands above the rooms, and people who have not
  opened a room yet start there. Guests do not see it.
- **Themes:** which themes people may choose. The high-contrast themes are always offered.
- **Team themes:** members of a team see its theme unless they chose one themselves.
- **Style sheet:** CSS added to every page after Relay's own. Scripts, and files from other sites,
  are not loaded. Relay's class names can change between versions; the colour variables
  (`--accent`, `--surface`, `--text`) and the `data-testid` attributes change least. If a style
  hides something you need, open Relay with `?styles=off` behind the URL: that tab leaves the
  style sheet out.

When the licence ends, pages look as Relay does by itself; what you set is kept and comes back with
a new licence.

## Extensions

**Administration → Extensions** lists the extensions installed: those that ship with Relay
(GitHub, GitLab, Jira, web feeds, alerts, calendars, mail to room, BigBlueButton, Jitsi Meet, polls and GIF search), those
installed from the catalogue, and any in the folder named by `EXTENSIONS_DIR`. Each card says
exactly what the extension may do; turning it on grants that and nothing more. Settings an
extension needs, such as the URL of your Jira or a shared secret, are filled in on its card;
secrets are stored encrypted and never shown again. Extensions that receive calls from another
system show the URL to give that system.

Each extension runs in its own sandboxed process: it can read only its own folder, has no
network access, no other programs and no server settings, and gets 64 MB of memory. A call that
takes longer than three seconds is stopped. Anything else (posting, storing its own small amount
of data, or fetching from the URLs it is allowed) it asks Relay for, and Relay checks
it. Extensions never see encrypted rooms. The card shows the last problem if one fails.

### The catalogue

The **Catalogue** at the top of the page lists the extensions the Relay team publishes, with
their versions and what each may do. **Install** downloads the extension's bundle and checks its
signature against the key built into Relay; a bundle that is unsigned or was changed is refused.
When a later version is published, its row offers **Update to …**; nothing is updated until an
admin chooses to. In a cluster every server picks up an installed extension within a minute.

On a server without internet access, download the bundle from the extensions page of the Relay
website and choose it under **Upload a bundle**; it is checked the same way.

### Mail to room

The mail extension gives a room an email address (`/mail address`). Your mail server hands
the mail for that domain to Relay with `deploy/mail-to-room/relay-mail.mjs`, which comes with
these guides; its first lines show a Postfix example. Fill in the domain and a token on the
extension's card, and give the script the card's URL and the same token.

To write an extension of your own, see [Writing an extension](extension-guide.md).

## Search

Out of the box, search runs in Postgres and needs nothing else. It finds words in messages and
in the text of attached PDF, office, OpenDocument and plain-text files, for people who may
read the room; never in encrypted rooms.

Large workspaces can hand search to **OpenSearch** (Enterprise). Set `OPENSEARCH_URL` (and
`OPENSEARCH_USERNAME` and `OPENSEARCH_PASSWORD` if the cluster wants them), restart, and
under **Administration → Search** choose **Rebuild index**: it copies every message people
may search into the index named by `OPENSEARCH_INDEX` (`relay-messages`) and shows how far
it has got. From then on every new, edited or deleted message is updated in the index within
moments. Relay still decides who may read what on every search, and checks every hit against
the database before showing it, so the index never widens anyone's access.

Files are found by their name as well as by their text. An index built before this version
holds no file names: choose **Rebuild index** once after upgrading.

If the cluster cannot be reached, searches are answered by the built-in search instead, and a
notice across Administration says since when. Searches go back to OpenSearch by themselves
once it answers again; rebuild the index if it was down for a long time.
