# Editions

[Documentation](README.md) › Editions

Lockroom has two editions of the same software. **Community** is free and has no limit on people, rooms or messages.
**Enterprise** adds the features below, which you turn on with a licence key ([Licensing](licensing.md)). Prices are on
[lockroom.nl](https://lockroom.nl/#pricing). Both are covered by the [Lockroom Licence
Agreement](licence-agreement.md).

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

When a licence ends, most Enterprise features are turned off, but [what protects you stays](#when-a-licence-ends). Lockroom
keeps what you made with them, and it comes back with a new licence. Guests are part of Community. **Guest management**
(a guest seat count, expiry dates and a report) is Enterprise.

[Sign in with Lockroom](sign-in-with-lockroom.md) for other applications, Lockroom in your own portal, limits on the API, the list of
access tokens, the rules for direct messages and privacy, and the virus scanner are in both editions.

## When a licence ends

Chat, calls, files and all accounts keep working. This is what happens to the Enterprise features:

| What                                             | Without a licence                                                                                                      |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Access policies                                  | Keep working, also with an outside policy service. You can turn them off and delete them, but not make or change them  |
| Permission schemes                               | Keep working where they are used. You can remove them from a room and delete them, but not make, change or choose them |
| Classification levels and the workspace marking  | Stay as they are. You can only remove them                                                                             |
| File rules for classified rooms                  | Keep working                                                                                                           |
| Client certificates                              | Connected users can still sign in. New users cannot be connected, and you can only turn the provider off or delete it  |
| Retention periods of rooms                       | Keep working, and go before the period of the workspace. You can only remove them                                      |
| Hidden messages that were flagged                | Stay hidden, and reviewers can still decide about them. Nobody can flag new messages                                   |
| Legal holds, and the end date of a guest         | Keep working                                                                                                           |
| A waiting wipe, and approvals of devices         | The wipe is still carried out and the approvals still count. You can cancel both                                       |
| Device policy, with the rules for the mobile app | Stops, including the pinned keys. A phone removes the keys it got from the workspace the next time it connects         |
| Network rules, terms of use and data-loss rules  | Stop                                                                                                                   |
| SCIM and directory groups                        | Stop. Accounts and groups stay as they were at that moment, so **somebody who leaves is not deactivated through SCIM** |
| Scheduled compliance exports                     | Stop                                                                                                                   |
| Audit stream, connected workspaces               | Wait, and send what is due once there is a licence again                                                               |
| Everything else in the table above               | Is turned off. For customer conversations see [Advanced livechat](#advanced-livechat)                                  |

If you let a licence end on purpose, first check how people who leave are deactivated.

## Enterprise features

### Message auditing

Auditors (the **admin.audit.messages** permission) can search every message in the workspace, including private rooms
and direct messages, under **Administration → Message audit**. The audit log also records every search by an auditor.
Auditors cannot read encrypted rooms.

### Read receipts

People see who has read each message in a room.

### Guest management

Guests have a separate number of seats. You can give them an expiry date, after which they can no longer sign in. There
is a guest access report under **Administration → Guests**.

### Retention policies and legal hold

Admins set how long messages are kept, for the workspace and per room, under **Administration → Retention**. A legal
hold on a room or person keeps everything that would otherwise be deleted, until you remove the hold. Nobody can delete
a room or team that contains something under a hold. When a licence ends, the existing periods and holds still apply.
You can remove them, but not set new ones.

### Compliance export

Export the messages of chosen rooms or people, once or on a schedule (daily or weekly), as
JSON, CSV or EML, to the storage bucket or an SFTP server. Each export has a manifest with
checksums. See [Compliance export](compliance-export.md).

### Engagement dashboard

Active users, messages and the busiest rooms over time, under **Administration → Engagement**.

### Attribute-based room access

In Lockroom this is called **Access policies**. A policy says who may be in rooms, in a whole team or in every room of a
classification level. It can use the group, the kind of account and profile fields such as a department or a clearance.
People who no longer meet the policy are removed automatically, and a policy can add people who do meet it. You see who
leaves and who is added before you turn it on. Without a licence, policies that are on still apply. You can turn them
off and delete them, but not make or change them. See [Access policies](admin-guide.md#access-policies).

A policy can also check where somebody connects from: a network, a device that was confirmed by email, or an app. It
can apply to only the files of a room, and you can first try it out without refusing anybody.

A policy can also ask [your own policy service](admin-guide.md#outside-policy-service) that supports OpenID AuthZEN
1.0. Users then also need its approval.

File rules about who may send and open which kinds of files are part of both editions. A rule for only the rooms from
a classification level up is part of [classification](#terms-of-use-network-rules-and-classification).

### Advanced livechat

For the people who answer:

- priorities, which also set the order of the queue, with targets for the first answer, each next answer and the
  resolution
- an estimate of the wait for visitors in the queue
- canned responses for one department or for yourself
- departments that ask for a tag or a note before closing

For the people who run customer service:

- the board under **Monitoring**, where you can watch customer conversations live
- units, with supervisors who see only their own
- in the reports: channels, tags, priorities and hours, next answers, targets, customers who gave up, business hours,
  when agents were available, and an export
- filtering the list of customer conversations by priority, and exporting it

For the customers:

- WhatsApp, Messenger, Instagram, SMS and Telegram as channels
- consent, and campaigns to those who gave it
- transcripts as a PDF

Everything else about customer conversations is in both editions: the chat on your website with greetings, pages,
buttons and its own style sheet; departments, routing, business hours and settings that depend on time; an outside
service that chooses who gets a customer; email inboxes and channels from extensions; contacts with import and export;
codes, blocking and deleting; writing to a customer first; calling a visitor; transcripts by email and in print; the
list of all customer conversations; and reports per agent and department. When a licence ends, units stay as they are,
campaigns pause, and unsubscribing still works. See [Livechat](livechat.md).

### Device policy

Which platforms may sign in, how many devices a person may use, and whether signing in from a new device needs
confirmation by email. Administrators can also see every device, sign out a single one, remove what Lockroom stores on it,
and approve devices for access policies. For the mobile app there are rules about the app lock, screenshots, copying and
pasting, and the [keys of your server](device-policy.md#rules-for-the-mobile-app). The email about a new device and the
list of your own recent sign-ins are in every edition. See [Device policy](device-policy.md).

### Data-loss rules

Patterns, such as card or account numbers. If a message matches, Lockroom blocks it or masks the match before it is posted.
See [Data-loss rules](data-loss-rules.md).

### AI assistant

Summaries of threads and of what someone missed, answers to questions with links to the
messages they came from, reply suggestions for livechat agents, and AI agents in rooms, using a
model you choose. See [AI assistant](ai-assistant.md).

### Message translation

Translate messages into the reader's language, through your language model or a LibreTranslate-compatible server. Lockroom
can translate incoming messages automatically, for a room or for one person, and you can see the original with one
click. It can also translate agents' answers into the language of the customer before they are sent. See [AI
assistant](ai-assistant.md).

### SCIM provisioning and directory groups

Your identity provider creates, changes and deactivates people through SCIM 2.0, and groups from SCIM, LDAP, SAML, CAS
or OIDC become user groups that rooms and teams can follow. New members start with a room list that is already organised
in sections, which you set up under **Administration → Registration and sessions**. Users can also sign in with a
[client certificate or smart card](identity.md#client-certificates-enterprise). See [Identity](identity.md).

### Audit stream to your log collector

Lockroom sends every audit event as JSON to a syslog collector over TLS or to an HTTPS URL. If the collector cannot be
reached, Lockroom keeps the events and delivers them later. Set this up under **Administration → Audit log**.

### Terms of use, network rules and classification

- **Terms of use:** a text that people must accept before they use the workspace, and again after it changes. You can
  export who accepted it.
- **Network rules:** the address ranges that may open Administration, use access tokens or
  sign in at all.
- **Classification labels:** levels you define, shown as a banner on a room and its exports, with a highest level guests
  may enter. If a room gets another level, its discussions get it too, except those with their own level.
- **Permission schemes:** one set of rules for who posts, replies, reacts, mentions everyone, adds people and makes rooms,
  shared by many teams and rooms. See [Permission schemes](admin-guide.md#permission-schemes).
- **Workspace marking:** one line above every page, in exports and in mail to your users. See
  [Workspace marking](admin-guide.md#workspace-marking).
- **Moving threads:** room moderators can move a message with its replies to another room. A notice in the first room
  says so.

### Burn after reading and message flagging

- **Burn after reading:** a message disappears for each reader a set time after they open it, and does not appear in
  search and notifications. A legal hold keeps a copy.
- **Flagging:** anyone can flag a message as sensitive. It is hidden until a reviewer restores or removes it, and every
  step is in the audit log. A restored message stays visible until its author changes it or a reviewer flags it again.

When the licence ends, hidden messages stay hidden, and reviewers can still decide about them.

### Call recording

People with permission can record a call. Lockroom asks everyone in it first, including people who join later, and nobody
is recorded unless they agree. Lockroom posts the recording in the room as a file, in the quality and up to the length you
set. See [Calls and meetings](calls.md).

### Live captions, transcripts and call summaries

Captions during a call, and a transcript that is saved with the call or made from its recording. Both use a
speech-to-text server that you choose. If the assistant is on, Lockroom also posts a summary in the room. See [Calls and
meetings](calls.md).

### OpenSearch as the search provider

Large workspaces can run search on an OpenSearch cluster, with the same access rules. If Lockroom cannot reach the cluster,
it uses its built-in search and tells admins. See [Operate](operate.md#search).

### Workflow reports and timeline exports

The history of workflow runs, the time spent per stage and overdue tasks, and each run's timeline as PDF or CSV. The PDF
uses the time zone of the person who downloads it, and says which one that is.

### Connected workspaces

Share a room with another organisation's Lockroom server. Each side keeps its own accounts, permissions, retention and
audit log. See [Connected workspaces](connected-workspaces.md).

### Own style sheet, home page, themes and name

Your own styles on every page, a home page for your people, the name of your workspace instead of the name Lockroom, a
choice of the themes people may use, and a theme for each team. See [Operate](operate.md#own-brand).

### Telephony over your own exchange

Connect Lockroom to your telephone exchange or SIP provider. Users get an extension number. A phone call to it rings in
Lockroom on all their devices, and they can answer it there. They can call numbers from Lockroom, put callers on hold,
transfer them and add others, within the limits you set. A shared phone book shows the names of callers, extension
numbers can come from your directory, and phone links open in Lockroom. Customers can reach the agents of a department by
telephone, and people can join meetings with a PIN. Users see missed phone calls in their own list of calls, and
administrators see every phone call of the workspace. See [Telephony](telephony.md).
