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
- **Enterprise pages** stay in the list without a licence, marked **Enterprise**; opening one says
  what it is for and where the licence is entered. **Access policies** also opens without one,
  because policies that are on still count.
- **Before an important change** Relay asks you to confirm that it is you
  ([Identity](identity.md#before-important-changes)).
- **On a phone** the list of pages is the first screen, and each page has a way back to it.

What each page does is in [Operate](operate.md#administration). Who may do what is decided
under **Roles**: permissions in groups down the side, the roles across, and a filter that
finds a permission by a word. The [ready roles](#roles) cover a part of it each.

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

## Who may do what, and who sees what

### Roles

A person can have more than one role, and gets the permissions of all of them. Beside the owner, the
admin and the member, Relay has four ready roles for a part of Administration. Give one beside the
member role, and change it like any other role:

| Role                      | What it opens                                                                                             |
| ------------------------- | --------------------------------------------------------------------------------------------------------- |
| Read-only administrator   | Nearly every page, to look at, the audit log and the figures. A page then says that you cannot change it. |
| User administrator        | Users, groups and invitations                                                                             |
| Room administrator        | Rooms and teams, and not access policies                                                                  |
| Integration administrator | Bots, webhooks, commands and extensions                                                                   |

- **Looking without changing** is the permission **View administration without changing it**. It
  shows the URLs of services up to the host name only, because the rest can hold a secret. It does
  not open emoji, imports, the message audit, retention, flagged messages, phone calls, finished
  exports, the questions people asked the assistant and what AI agents did.
- **Two roles add up page by page.** With the read-only and the room administrator role, somebody
  changes rooms and looks at the rest.
- **You can only give away permissions that you have**, and only change people who have no more than
  you do. An owner can do both.
- **Find users and browse channels** decides whether somebody can find people at all. Without it,
  they reach only the people they share a room with. Bots do not have it: give it to a role for a
  bot that has to write to people by itself.

### Private rooms

Only the people of a private room let others in: its owners, and the moderators they choose. No role in Administration
changes that.

- **What an administrator can do** with a private room: rename, archive or delete it, take it out of its team, and mute or
  remove people who are not its owner.
- **What an administrator cannot do:** add people or themselves, give roles, make a link, answer who asks to come in,
  choose how people come in or which groups it follows, put it into a team, or turn it into one.
- **A room without an active owner** is named under **Administration → Rooms**. Choose one of its people there. You cannot
  choose yourself. When nobody can be chosen, switch the account of an earlier owner on again, or archive or delete the
  room.
- **Integrations:** a webhook, an AI agent, an extension or a connected workspace comes into a private room by an owner or
  moderator of it. The lists of rooms leave out private rooms that you do not run. An outgoing webhook stops when
  whoever made it leaves the room or is switched off.
- **A new token for a bot** takes the bot out of every room that you cannot read, and gives it no higher role than yours in
  the private ones you can. Its people can add it again. Its direct messages and customer conversations stay. Bots of
  webhooks, AI agents and extensions have no token of their own.

Private means closed to colleagues, not encrypted. These ways to what is said there remain, so give the roles behind them
to few people:

- The message audit, exports and whoever runs the server or its database.
- An owner's own choice to have a whole team or a directory group join. Who comes that way later is up to whoever runs
  that team or directory.
- Taking over an account: whoever resets the password of an owner, or runs your sign-in provider, can sign in as them.
  This is in the audit log.
- Guests in a call of the room hear that call.

For more than that, use an [encrypted room](user-guide.md#end-to-end-encryption).

### Closed teams

A closed team is there for its own members only: nobody else finds its rooms or reads them. Guests
and bots can still be added to a room of it by hand. Whoever manages all rooms closes a team in its
room settings, under **Who finds this team**, with **Closed team**. When you are not in the team, go
there from **Administration → Rooms** with **Manage team**, on the tab **Access**.

Before a team closes, Relay shows what happens:

- **People who are in its rooms without being in the team leave those rooms.** When a room loses its
  owner by that, the moderator who has been there longest takes over. A room without one is named,
  and you choose an owner for it.
- **Guests, bots and people of connected workspaces stay** where they are. Remove them there if they
  should not read along.
- **Links to its rooms and requests to join end.** Links do not come back when the team is opened
  again.

From then on, only you take a room out of the team or delete the team. When you delete it, its rooms
stay as private rooms for the people who are in them. When you open it again, its invitations end;
Relay refuses that while a room outside the team has the same name as one inside.

**Who may invite people** into a team is **Nobody**, **Owners**, or **Owners and moderators**. They
do it under **Manage team → Invitations**, by email or with a link that works for 1, 7 or 30 days.
At most 50 invitations can be open at the same time, and only an owner of the team, or whoever
manages all rooms, invites a moderator. Whoever is new gets an account. In a closed team that
account finds only this team.

**What this person finds**, in the menu of a member under **Administration → Users**, keeps somebody
to **Only their own teams**. You first see which rooms they leave. They then find only the people
and rooms of their teams, do not see the shared phone book, and start with the channels of their
team. A role for customer service does not fit such a person. The filter **Finds** shows who is set
to this.

### Access policies

With Enterprise, **Administration → Access policies** decides who may be in a room by what is known
of them. Everybody who does not meet the policy leaves the room and cannot come in.

1. Choose **New policy** and give it a name. Members of its rooms see that name, so do not say in it
   what you ask of them.
2. Under **Who may come in**, add conditions about a **Group** (of Relay, or one that a provider
   reports), the **Kind of account**, or a **profile field**. Users meet every condition or any of
   them; a group of conditions can stand among them. A policy has at most 50 conditions. Only fields
   that users cannot change themselves can be used ([Profile fields](#profile-fields)).
3. Under **What it applies to**, choose rooms, teams, or **Levels**
   ([classification](editions.md#terms-of-use-network-rules-and-classification)). With **Also the
   rooms of this team**, a policy covers all rooms of a team, also later ones. A discussion follows
   its room.
4. **Add users who meet this policy to these rooms** brings people in as well. Without it, a policy
   only keeps people out. Nobody is added to a private or an encrypted room, because
   its own people let others in.
5. Under **Always let in**, name up to 50 users or bots who may be there all the same, each with a
   reason. This is in the audit log.
6. Save it, and choose **Turn on**. Relay first says who leaves, who is added, and which rooms lose
   their owner.

### From where

Under **From where**, a policy can also ask for a place. Choose **Add a place**, and whether users
must meet all of the places or any of them:

- **Network is one of**: IP addresses or ranges, such as `192.0.2.0/24`. Behind a proxy,
  `TRUST_PROXY` must name exactly that proxy, and the proxy must replace `X-Forwarded-For` and not
  add to it. Otherwise somebody can make up an IP address. Relay warns you when it trusts every
  private network.
- **Device is confirmed by email**: users confirm a browser or app with a link that Relay sends them.
  This needs a mail server. A personal access token has no device, so it cannot open these rooms.
- **App is one of**: the web, desktop or mobile app. The app itself says what it is, so this does not
  stop somebody who means harm.

Users in the wrong place stay in the room. It stays in their list with a lock, they cannot read
anything in it, and Relay says what to do: connect to the network, or **Confirm this device**.
**Always let in** does not change this: from where still counts for those people. What somebody
downloaded, printed or got by email or as a notification before stays with them.

### Only the files

For each room, team or level, a policy covers **The whole room** or **Only the files in it**. With
only the files, everybody stays in the room and reads the messages, and only users who meet the
policy open the files. Whoever sent a file can always open it. Such a policy adds nobody to a room.

### Try it out first

**Try out** lets a policy count without refusing anybody. Under **What would have happened** you see
whom it would have refused, in which room and why, for the last 30 days, and you can download that
as CSV. Choose **Turn on** when it is right. When you change a policy that is on to **Try out**, it
keeps nobody out any more, and users it took out do not come back by themselves.

### File rules

Under **Administration → Roles**, **Send files** and **Open and download files** say who may do that
at all. **Administration → File rules** goes further: a rule says that nobody may open files, send
files or both, for the kinds you tick, except the roles you name.

- **Kinds** are pictures, video, sound, documents, archives, programs and other files. Relay looks at
  the first bytes and the extension of a file, so another name does not help. Programs are known by
  extensions such as `.exe`, `.bat`, `.ps1`, `.js`, `.py`, `.jar` and `.iso`; no list has them all.
- **What is inside an archive is not looked at.** Add archives to the rule where that matters.
- **Except** can also name **Customers** and **People of connected workspaces**. Without that, a rule
  holds for them too.
- **Owners** are always allowed, and whoever sent a file can always open it.
- **Rooms classified … and higher** limits a rule to a classification level, with Enterprise. When the
  licence ends such a rule still holds, and can be deleted but not changed.
- **A file that a rule closes** also stays out of search results, summaries, AI agents and public
  links for whoever may not open it.

There can be 50 rules. The allowed file types and the largest size stay under
**Administration → Messages and files**.

When something changes, such as somebody's department, they leave by themselves, and come in where
the policy adds people. Good to know:

- **Held back.** When more than ten people, and more than one in five, would leave the rooms of a
  policy within an hour, they cannot get in but are not removed yet, and whoever manages access
  policies gets an email. Look at the policy: **Check again** when the directory was wrong, or
  **Remove them**.
- **Check a user** says whether somebody meets the policy, and what is missing.
- **Turning a policy off** lets nobody back in by itself: whoever it took out has to be added again.
- **A room shared with a connected workspace** cannot have a policy.
- **Giving a room another level or team** can bring a policy to it. Whoever does that first sees how
  many people have to leave. A moderator cannot do it when an owner of the room would have to leave.
- **Users who stayed** were in a room before the upgrade without meeting what it required. They read
  on until you choose **Hold the policy for them too**, or change what the policy asks. Relay counts
  them among those who leave before you save that.
- **Without a licence** the policies that are on still count. You can look at them, turn them off
  and delete them.

### Profile fields

Under **Administration → Profile fields** you choose what every profile can show. Beside a name and
a type, a field can have:

- **Users cannot change this**: you fill it in with **Fill in for a user**. When people had already
  filled in the field, Relay asks whether to clear that or keep it.
- **Fill from sign-in attribute**: the provider or directory fills it in
  ([Identity](identity.md#profile-fields-from-sign-in)).
- **The choices are in order**: the first is the lowest, as with clearances. An access policy can
  then ask for at least, or at most, one of them. A choice that somebody has cannot be renamed or
  removed while a policy uses the field.

## Setting it up

| Guide                                           | What it covers                                                          |
| ----------------------------------------------- | ----------------------------------------------------------------------- |
| [Install](install.md)                           | Requirements, Docker Compose, Kubernetes with Helm, every setting       |
| [Identity](identity.md)                         | Single sign-on, LDAP and SCIM; passwords, locks, passkeys, two-factor   |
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
