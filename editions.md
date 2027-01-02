# Editions

[Documentation](README.md) › Editions

Relay comes in two editions from the same software. **Community** is free and has no limit on
people, rooms or messages. **Enterprise** adds the features below, switched on by a licence key
([Licensing](licensing.md)); prices are on [relay.velarix.nl](https://relay.velarix.nl/#pricing).
Both are covered by the [Relay Licence Agreement](licence-agreement.md).

<!-- editions-table -->

| Capability                                                                                       | Community | Enterprise |
| ------------------------------------------------------------------------------------------------ | --------- | ---------- |
| Channels, private rooms, direct messages, threads, files and search                              | yes       | yes        |
| Voice and video calls with screen sharing                                                        | yes       | yes        |
| Single sign-on (OIDC, SAML, LDAP) and two-factor sign-in                                         | yes       | yes        |
| Roles and permissions, guests, an audit log and an admin console                                 | yes       | yes        |
| A livechat widget for your website, with agents and departments                                  | yes       | yes        |
| Webhooks, bots, slash commands, an API and extensions                                            | yes       | yes        |
| End-to-end encrypted private rooms                                                               | yes       | yes        |
| Runs with Docker Compose or on Kubernetes                                                        | yes       | yes        |
| [Message auditing](#message-auditing)                                                            | no        | yes        |
| [Read receipts](#read-receipts)                                                                  | no        | yes        |
| [Guest management](#guest-management)                                                            | no        | yes        |
| [Retention policies and legal hold](#retention-policies-and-legal-hold)                          | no        | yes        |
| [Compliance export](#compliance-export)                                                          | no        | yes        |
| [Engagement dashboard](#engagement-dashboard)                                                    | no        | yes        |
| [Attribute-based room access](#attribute-based-room-access)                                      | no        | yes        |
| [Advanced livechat](#advanced-livechat)                                                          | no        | yes        |
| [Device policy](#device-policy)                                                                  | no        | yes        |
| [Data-loss rules](#data-loss-rules)                                                              | no        | yes        |
| [AI assistant](#ai-assistant)                                                                    | no        | yes        |
| [Message translation](#message-translation)                                                      | no        | yes        |
| [SCIM provisioning and directory groups](#scim-provisioning-and-directory-groups)                | no        | yes        |
| [Audit stream to your log collector](#audit-stream-to-your-log-collector)                        | no        | yes        |
| [Terms of use, network rules and classification](#terms-of-use-network-rules-and-classification) | no        | yes        |
| [Burn after reading and message flagging](#burn-after-reading-and-message-flagging)              | no        | yes        |
| [Call recording](#call-recording)                                                                | no        | yes        |
| [Live captions, transcripts and call summaries](#live-captions-transcripts-and-call-summaries)   | no        | yes        |
| [OpenSearch as the search provider](#opensearch-as-the-search-provider)                          | no        | yes        |
| [Workflow reports and timeline exports](#workflow-reports-and-timeline-exports)                  | no        | yes        |
| [Connected workspaces](#connected-workspaces)                                                    | no        | yes        |
| [Own style sheet, home page, themes and name](#own-style-sheet-home-page-themes-and-name)        | no        | yes        |
| [Telephony over your own exchange](#telephony-over-your-own-exchange)                            | no        | yes        |

<!-- /editions-table -->

When a licence ends, Enterprise features switch off; nothing made with them is deleted, and it
all comes back with a new licence. Guests are part of Community; **guest management** (a guest
seat count, expiry dates and a report) is Enterprise.

## Enterprise features

### Message auditing

Auditors (the **admin.audit.messages** permission) search every message in the workspace,
including private rooms and direct messages, under **Administration → Message audit**. Every
audit search is itself written to the audit log. Encrypted rooms stay unreadable.

### Read receipts

People see who has read each message in a room.

### Guest management

Guests count against a separate guest seat number, can be given an expiry date after which
they can no longer sign in, and appear in a guest access report under
**Administration → Guests**.

### Retention policies and legal hold

Admins set how long messages are kept, for the workspace and per room, under
**Administration → Retention**. A legal hold on a room or person keeps everything that would
otherwise be deleted, until the hold is lifted. Nobody can delete a room or team with anything in it that
a hold keeps. When a licence ends, the periods and holds that were set still count.

### Compliance export

Export the messages of chosen rooms or people, once or on a schedule (daily or weekly), as
JSON, CSV or EML, to the storage bucket or an SFTP server. Each export has a manifest with
checksums. See [Compliance export](compliance-export.md).

### Engagement dashboard

Active users, messages and the busiest rooms over time, under **Administration → Engagement**.

### Attribute-based room access

In Relay this is called **Access policies**. A policy says who may be in rooms, in a whole team or
in every room of a classification level, by group, kind of account and profile fields such as a
department or a clearance. People who no longer meet it leave by themselves, and a policy can add
those who do. You see who leaves and who is added before you turn it on. Without a licence, policies
that are on still count; you can turn them off and delete them, but not make or change them. See
[Access policies](admin-guide.md#access-policies).

A policy can also ask from where: a network, a device that was confirmed by email, or an app. It can
cover only the files of a room, and be tried out first without refusing anybody.

File rules about who may send and open which kinds of files are part of both editions. A rule for
only the rooms from a classification level up is part of
[classification](#terms-of-use-network-rules-and-classification).

### Advanced livechat

For the people who answer:

- priorities, also to put the queue in order, with targets for the first answer, each next answer and the resolution
- an estimate of the wait for visitors in the queue
- canned responses for one department or for yourself
- departments that ask for a tag or a note before closing

For whoever runs customer service:

- the board under **Monitoring**, on which to watch customer conversations live
- units, with supervisors who see only their own
- in the reports: channels, tags, priorities and hours, next answers, targets, customers who gave up, business hours,
  when agents were available, and an export
- filtering the list of customer conversations by priority, and exporting it

For the customers:

- WhatsApp, Messenger, Instagram, SMS and Telegram as channels
- consent, and campaigns to those who gave it
- transcripts as a PDF

Everything else about customer conversations is in both editions: the chat on your website with greetings, pages,
buttons and a style sheet of its own; departments, routing, business hours and what works by the clock; an outside
service that chooses who gets a customer; email inboxes and channels from extensions; contacts with import and export;
codes, blocking and deleting; writing to a customer first; calling a visitor; transcripts by email and in print; the list
of all customer conversations; and reports per agent and department. When a licence ends, units stay as they are, campaigns
pause, and unsubscribing goes on working. See [Livechat](livechat.md).

### Device policy

Which platforms may sign in, how many devices a person may use, and whether signing in from a
new device needs confirmation by email. See [Device policy](device-policy.md).

### Data-loss rules

Patterns, such as card or account numbers, that block a message or mask the match before it is
posted. See [Data-loss rules](data-loss-rules.md).

### AI assistant

Summaries of threads and of what someone missed, answers to questions with links to the
messages they came from, reply suggestions for livechat agents, and AI agents in rooms, using a
model you choose. See [AI assistant](ai-assistant.md).

### Message translation

Translate messages into the reader's language, through your language model or a
LibreTranslate-compatible server. Incoming messages can be translated by themselves, for a room or
for one person, with the original one click away. What agents answer can be translated into the language of the
customer before it is sent. See [AI assistant](ai-assistant.md).

### SCIM provisioning and directory groups

Your identity provider creates, changes and deactivates people through SCIM 2.0, and groups
from SCIM, LDAP, SAML, CAS or OIDC become user groups that rooms and teams can follow. New members
start with a room list that is already in sections, which you set up under
**Administration → Registration and sessions**. See [Identity](identity.md).

### Audit stream to your log collector

Every audit event is sent as JSON to a syslog collector over TLS or to an HTTPS URL, kept
while the collector is unreachable and delivered afterwards, under
**Administration → Audit log**.

### Terms of use, network rules and classification

- **Terms of use:** a text people must accept before using the workspace, and again after it
  changes; acceptances can be exported.
- **Network rules:** the address ranges that may open Administration, use access tokens or
  sign in at all.
- **Classification labels:** levels you define, shown as a banner on a room and its exports,
  with a highest level guests may enter. Discussions go along when their room gets another level,
  except those that were given one of their own.
- **Moving threads:** room moderators move a message with its replies to another room, and
  what stays behind says so.

### Burn after reading and message flagging

- **Burn after reading:** a message disappears for each reader a set time after they open it,
  and stays out of search and notifications. A legal hold keeps a copy.
- **Flagging:** anyone can flag a message as sensitive; it is hidden until a reviewer restores
  or removes it, and every step is in the audit log.

### Call recording

Permitted people record a call. Everyone in it is asked first, also who joins later, and nobody is
recorded without having agreed. The recording arrives in the room as a file, in the quality and up
to the length you set. See
[Calls and meetings](calls.md).

### Live captions, transcripts and call summaries

Captions during a call, and a transcript kept with it or made from its recording, through a
speech-to-text server you choose; with the assistant on, a summary is posted to the room. See
[Calls and meetings](calls.md).

### OpenSearch as the search provider

For large workspaces, search runs on an OpenSearch cluster, with the same access rules. If the
cluster cannot be reached, Relay searches with its built-in search and tells admins. See
[Operate](operate.md#search).

### Workflow reports and timeline exports

The history of workflow runs, the time spent per stage and overdue tasks, and each run's
timeline as PDF or CSV.

### Connected workspaces

Share a room with another organisation's Relay server; each side keeps its own accounts,
permissions, retention and audit log. See [Connected workspaces](connected-workspaces.md).

### Own style sheet, home page, themes and name

Styles of your own on every page, a home page for your people, the workspace's name wherever
Relay's would be read, a choice of the themes people may use, and a theme for each team. See
[Operate](operate.md#own-brand).

### Telephony over your own exchange

Connect Relay to your telephone exchange or SIP provider. Users get an extension number: a phone
call to it rings in Relay on all their devices, and is answered there. They call numbers from Relay, put
callers on hold, transfer them and add others, within the limits you set. A shared phone book gives callers
a name, extension numbers can come from your directory, and phone links open in Relay. Customers reach the
agents of a department by telephone, and meetings can be joined with a PIN. Missed phone calls are in
their own list of calls, and administrators see every phone call of the workspace. See
[Telephony](telephony.md).
