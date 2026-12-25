# Relay administrator guide

[Documentation](README.md) › Administrator guide

For the people who install and run Relay. This page shows the **Administration** area and says
which guide to read for each part of the work. For using Relay, see
[the user guide](user-guide.md).

## The Administration area

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/admin-users-dark.png" />
  <img src="images/admin-users-light.png" alt="Administration with its pages in groups at the side and the list of users open" width="860" />
</picture>

</div>

Everyone with a permission to manage something sees **Administration**, the shield icon among
the areas at the far left. It is laid out like the rest of Relay:

- **The pages are at the side, in groups**: Workspace, Users and permissions, Rooms, Sign-in
  and security, Compliance, Integrations, Calls, Search, AI, Customer conversations, Reports
  and Licence. You see the pages your permissions cover. **Back to chat** above them leaves
  the area.
- **The filter above the pages** finds a page by part of its name, or by a setting on it: type
  "password" and the pages that have such a setting remain, with the setting named under them.
- **A page of settings** has no Save button until you change something. Then a bar appears at
  the bottom with **Save changes** and **Discard**, and leaving the page with changes not yet
  saved asks first.
- **A list** (users, rooms, invitations, guests, the audit log, flagged messages) has a search
  box above it, column headings that sort, **Previous** and **Next** below it, and what can be
  done to a row in the menu at its end.
- **Enterprise pages** stay in the list without a licence, marked **Enterprise**; opening one
  says what it is for and where the licence is entered.
- **On a phone** the list of pages is the first screen, and each page has a way back to it.

What each page does is in [Operate](operate.md#administration). Who may do what is decided
under **Roles**: permissions in groups down the side, the roles across, and a filter that
finds a permission by a word.

Two switches decide who comes into meetings from outside. **Invite others to meetings by email**
under **Roles** says who may send people who are not in the room a link of their own, and **Allow
guest links for meetings** under **Call settings** turns such links on or off for the whole
workspace. The limits, and what these guests can see, are in
[Calls and meetings](calls.md#what-people-get).

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/admin-roles-dark.png" />
  <img src="images/admin-roles.png" alt="The permission matrix under Roles, with the roles across and the permissions in groups" width="860" />
</picture>

</div>

## Setting it up

| Guide                                           | What it covers                                                          |
| ----------------------------------------------- | ----------------------------------------------------------------------- |
| [Install](install.md)                           | Requirements, Docker Compose, Kubernetes with Helm, every setting       |
| [Identity](identity.md)                         | Single sign-on with OIDC, OAuth 2.0, SAML and LDAP; SCIM; two-factor    |
| [Livechat](livechat.md)                         | The chat window on your website, and where to begin                     |
| [Livechat: routing](livechat-routing.md)        | Agents, departments, business hours, the queue, targets and units       |
| [Livechat: channels](livechat-channels.md)      | Email inboxes, messaging services and what customers are sent           |
| [Livechat: contacts](livechat-customers.md)     | Contacts, deleting data, consent and campaigns                          |
| [Livechat: reports](livechat-reports.md)        | The live board, the list, reports and scores                            |
| [Calls and meetings](calls.md)                  | LiveKit with Docker Compose or your own, recording, captions, firewalls |
| [Telephony](telephony.md)                       | Connecting your telephone exchange: ports, firewall, TLS and sizing     |
| [AI assistant](ai-assistant.md)                 | Summaries, answers, translation and AI agents with a model you choose   |
| [Connected workspaces](connected-workspaces.md) | Rooms shared with another organisation's Relay                          |
| [Apps](apps.md)                                 | Relay Desktop, the mobile apps and notifications while they are closed  |
| [Production checklist](production-checklist.md) | What to check before people rely on Relay                               |

## Keeping it running

| Guide                                     | What it covers                                                               |
| ----------------------------------------- | ---------------------------------------------------------------------------- |
| [Operate](operate.md)                     | Health and monitoring, backups, new versions, every page of Administration   |
| [Security and data flows](security.md)    | Every outside connection and how to switch it off, running without internet  |
| [Sizing](sizing.md)                       | Layouts by number of people, pooling, storage, measurements                  |
| [High availability](high-availability.md) | Running without a single point of failure, and restoring after losing it all |
| [Upgrade guide](upgrade-guide.md)         | Moving to a new version, and going back                                      |
| [Troubleshooting](troubleshooting.md)     | The most common problems and their fixes                                     |
| [Importing data](import-format.md)        | People and messages from CSV, Slack, Mattermost or the Relay format          |

## Editions and help

[Editions](editions.md) compares Community and Enterprise, [Licensing](licensing.md) explains
licence keys, and [Support](support.md) says where to ask and which versions are supported.
What changed in each version is in the [release notes](release-notes.md).
