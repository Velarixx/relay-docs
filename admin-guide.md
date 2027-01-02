# Lockroom administrator guide

[Documentation](README.md) › Administrator guide

This guide is for the people who install and run Lockroom. It describes the **Administration** area and points to the right
guide for each part of the work. For everyday use, see [the user guide](user-guide.md).

## The Administration area

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/admin-users-dark.png" />
  <img src="images/admin-users-light.png" alt="Administration with its pages in groups at the side and the list of users open" width="860" />
</picture>

</div>

Everyone with a permission to manage something sees **Administration**, the shield icon among
the areas at the far left. It is laid out like the rest of Lockroom:

- **The pages are at the side, in groups.** You only see the pages your permissions cover. All of them are [listed
  below](#all-pages). **Back to chat** above them takes you out of the area.
- **The filter above the pages** finds a page by part of its name, or by a setting on it. If you type "password", you
  see the pages with such a setting, and the setting under each of them.
- **A page of settings** has no Save button until you change something. Then a bar appears at the bottom with **Save
  changes** and **Discard**. If you leave the page with unsaved changes, Lockroom asks first.
- **A list** (users, rooms, invitations, guests, the audit log, flagged messages) has a search box above it, column
  headings to sort by, **Previous** and **Next** below it, and a menu at the end of each row with what you can do.
- **Enterprise pages** stay in the list without a licence, marked **Enterprise**. If you open one, it explains what it
  is for and where to enter the licence. **Access policies**, **Permission schemes**, **Classification** and **Devices**
  also open without one, because what is set there still applies.
- **Before an important change** Lockroom asks you to confirm that it is you
  ([Identity](identity.md#before-important-changes)).
- **On a phone** the list of pages is the first screen, and each page has a way back to it.

The [list of pages](#all-pages) links to the explanation of each page. The others are in
[Operate](operate.md#administration). Under **Roles** you decide who can do what. The permissions are in groups down the
side and the roles across the top, and a filter helps you find a permission. Each of the [ready roles](#roles) covers
one part of Administration.

Two settings decide who can join meetings from outside. With **Invite others to meetings by email** under **Roles** you
choose who can send a personal link to people who are not in the room. With **Allow guest links for meetings** under
**Call settings** you turn such links on or off for the whole workspace. The limits, and what these guests can see, are
in [Calls and meetings](calls.md#what-people-get).

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/admin-roles-dark.png" />
  <img src="images/admin-roles.png" alt="The permission matrix under Roles, with the roles across and the permissions in groups" width="860" />
</picture>

</div>

### All pages

Pages marked with an E need an Enterprise licence.

| Group                  | Pages                                                                                                                                                                                                                                                                                                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Workspace              | Overview, General, [Own brand (E)](operate.md#own-brand), Messages and files, Email, Emoji, [Import](import-format.md), [Connected workspaces (E)](connected-workspaces.md)                                                                                                                                                                                              |
| Users and permissions  | Users, [Guests (E)](#guests), Invitations, [Roles](#roles), [Profile fields](#profile-fields), [Provisioning (E)](identity.md#scim-20-provisioning-enterprise)                                                                                                                                                                                                           |
| Rooms                  | Rooms, [Access policies (E)](#access-policies), [Permission schemes (E)](#permission-schemes), [Classification (E)](editions.md#terms-of-use-network-rules-and-classification)                                                                                                                                                                                           |
| Sign-in and security   | Registration and sessions, [Single sign-on](identity.md), [Applications](#applications), [Device policy (E)](device-policy.md), [Devices (E)](device-policy.md#every-device), [Access tokens](#access-tokens), [File rules](#file-rules), [Network rules (E)](editions.md#terms-of-use-network-rules-and-classification)                                                 |
| Compliance             | Audit log, [Message audit (E)](editions.md#message-auditing), [Retention (E)](editions.md#retention-policies-and-legal-hold), [Exports (E)](compliance-export.md), [Data-loss rules (E)](data-loss-rules.md), [Flagged messages (E)](editions.md#burn-after-reading-and-message-flagging), [Terms of use (E)](editions.md#terms-of-use-network-rules-and-classification) |
| Integrations           | [Integrations](api-guide.md), [Extensions](operate.md#extensions), [API access](#api-access)                                                                                                                                                                                                                                                                             |
| Calls                  | [Call settings, Calls](calls.md), [Telephony (E), Phone numbers (E), Phone calls (E)](telephony.md)                                                                                                                                                                                                                                                                      |
| Search                 | [Search (E)](operate.md#search)                                                                                                                                                                                                                                                                                                                                          |
| AI                     | [AI assistant, AI agents (E)](ai-assistant.md)                                                                                                                                                                                                                                                                                                                           |
| Customer conversations | [Conversation settings](livechat.md)                                                                                                                                                                                                                                                                                                                                     |
| Reports                | [Engagement (E)](editions.md#engagement-dashboard)                                                                                                                                                                                                                                                                                                                       |
| Licence                | [Licence](licensing.md)                                                                                                                                                                                                                                                                                                                                                  |

## Who may do what, and who sees what

### Roles

A person can have more than one role, and gets the permissions of all of them. Besides the owner, the admin and the
member, Lockroom has four ready roles that each cover a part of Administration. Give somebody one of these in addition to
the member role. You can change them like any other role:

| Role                      | What it opens                                                                                                          |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Read-only administrator   | Nearly every page, the audit log and the figures, without changing anything. Each page says that you cannot change it. |
| User administrator        | Users, groups and invitations                                                                                          |
| Room administrator        | Rooms and teams, but not access policies                                                                               |
| Integration administrator | Bots, webhooks, commands and extensions                                                                                |

- **Looking without changing** is the permission **View administration without changing it**. It shows the URLs of
  services only up to the host name, because the rest can contain a secret. It does not give access to emoji, imports,
  the message audit, retention, flagged messages, phone calls, finished exports, the questions people asked the
  assistant and what AI agents did.
- **Two roles add up page by page.** Somebody with both the read-only and the room administrator role can change rooms
  and view the rest.
- **You can only give away permissions that you have**, and only change people who have no more than
  you do. An owner can do both.
- **Find users and browse channels** decides whether somebody can find people at all. Without it, they can only reach
  people they share a room with. Bots do not have this permission. If a bot has to start direct messages with people,
  give it a role that has it.

### Private rooms

Only the owners of a private room, and the moderators they choose, can let others in. No role in Administration changes
that.

- **What an administrator can do** with a private room: rename, archive or delete it, take it out of its team, and mute or
  remove people who are not its owner.
- **What an administrator cannot do:** add people or themselves, give roles, make a link, answer requests to join,
  choose how people join or which groups it follows, put it into a team, or turn it into one.
- **A room without an active owner** is listed under **Administration → Rooms**. Choose one of its members as the new
  owner there. You cannot choose yourself. If there is nobody to choose, reactivate the account of an earlier owner, or
  archive or delete the room.
- **Integrations:** only an owner or moderator can add a webhook, an AI agent, an extension or a connected workspace to
  a private room. The lists of rooms do not show private rooms that you do not run. An outgoing webhook stops when the
  person who made it leaves the room or is deactivated.
- **A new token for a bot** removes the bot from every room that you cannot read. In private rooms and in rooms with an
  access policy, its role becomes no higher than yours. The people who run those rooms can add it again. Its direct
  messages and customer conversations stay. Bots of webhooks, AI agents and extensions do not have their own token.

Private means closed to colleagues, not encrypted. There are still other ways to read what is said there, so give only a
few people the roles that allow this:

- The message audit and exports, and access to the server or its database.
- An owner can let a whole team or directory group join. From then on, the people who run that team or directory decide
  who is added.
- Taking over an account: somebody who resets the password of an owner, or runs your sign-in provider, can sign in as
  them. This is in the audit log.
- Guests in a call of the room hear that call.

If you need more protection, use an [encrypted room](user-guide.md#end-to-end-encryption).

### Guests

A guest only sees the rooms you add them to. Under **Administration → Registration and sessions**:

- **Email domains for guests** limits who can become a guest. List each subdomain separately, because `example.com` does
  not allow `mail.example.com`. Guests without an email address are then refused as well, and people who only typed one
  have to confirm it by email first. Existing guests stay.
- **Guests can sign in with a link** lets them in without a password. It works once, for 15 minutes. Two-factor sign-in,
  device rules, network rules and terms of use still apply. When you turn this off, Lockroom tells you how many guests have
  no other way to sign in.
- **Rooms can invite guests** is on by default. Owners and moderators can then [invite a guest from their
  room](user-guide.md#invite-a-guest) without being an administrator. In a private room, only its own owners and
  moderators can. Guests can never invite anyone. This needs a working mail server. When you turn it off, open
  invitations from rooms stop working until you turn it on again.

One email address gets at most 5 of these invitations a day, and one person sends at most 100. You cannot invite guests
to an encrypted or archived room, a team, a discussion for members only, a room that follows a directory group, or a
room above the level that guests may enter. **Administration → Invitations** also lists the open invitations from rooms.
For a private room that you are not in, it does not show the name, and the audit log only has its ID.

Guests can also sign in with the account of their own organisation: see [Guests through a
provider](identity.md#guests-through-a-provider).

### Names and email addresses

On the same page:

- **Email domains that are refused** and **Usernames that are refused** apply to what people choose themselves, at
  sign-up or later. If you refuse a domain, its subdomains are refused too. In a username, `*` stands for any letters,
  such as `support*`. Existing accounts stay, and administrators can still use these names.
- **Fields that people cannot change themselves** locks the full name, username, email address or picture. A directory,
  a provider and an administrator can still change them. Lock the email address if you use it to match people to a
  provider.

You change these fields for somebody under **Administration → Users**. When their email address changes, the old one
gets a notice.

### Direct messages and privacy

By default, everybody can write to everyone they can find, and everybody sees full names. You can change that under
**Administration → Registration and sessions**.

**Who may write to whom.** Under **Direct messages**, choose **Add rule**. Choose the role under **Users with the
role**, and then who they **May start a direct message** with: **Everyone**, **People they share a room with**, or
**People with certain roles**.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/direct-messages-dark.png" />
  <img src="images/direct-messages-light.png" alt="Direct messages under Registration and sessions, with one rule: users with the role Contractor may start a direct message with people they share a room with" width="860" />
</picture>

</div>

A rule only applies to a user if all their other roles have a rule too. The rule that allows the most then counts. Most
colleagues have the role Member, which has no rule until you make one. To limit contractors, for example, make a role
Contractor, give it to them instead of Member, and make a rule for it.

- **What counts as a shared room:** teams, channels and private rooms. Direct messages, discussions, customer
  conversations and the channels that new members start in do not count.
- **Somebody can add people to a channel** and then write to them, because they share a room from that moment. This
  applies to guests too. To prevent it, choose in the settings of that channel who can add people, or use a private
  room.
- **Existing direct messages keep working**, and so do calls in them.
- **The rules do not apply to** people who manage users, bots and extensions.
- **A role that you delete** stays in the rule as a deleted role until you untick it. It does not let anyone reach
  anybody.

Users can also choose [who may write to them](user-guide.md#privacy). When somebody cannot start a direct message, Lockroom
says whether that is because of a rule or because of that person's own choice.

**What people see of each other.** Under **Privacy** you decide this for everybody, or leave it to **Each person chooses**:

| Setting         | What it is about                                                   | At first            |
| --------------- | ------------------------------------------------------------------ | ------------------- |
| Full names      | The full name, or only the username, wherever a name is shown      | Everybody sees them |
| Email addresses | The email address on the profile card                              | Nobody sees it      |
| Last here       | The day somebody was last here on the profile card, never the time | Nobody sees it      |

Guests never see an email address or the day. The day is also left out for somebody who chose to appear offline.

A hidden full name is hidden from administrators too, except on the pages of Administration, in the audit log and in
exports. You set what customers see separately, under [Name of the agent](livechat.md#the-look-of-the-widget). Names
that were saved earlier stay, for example in forwarded messages. Outgoing webhooks and extensions still get the status
of the person who wrote a message, even if that person hides it from others.

### Closed teams

A closed team is only for its own members. Nobody else can find or read its rooms. You can still add guests and bots to
one of its rooms by hand. If you manage all rooms, you can close a team in its room settings: choose **Closed team**
under **Who finds this team**. If you are not in the team, go to **Administration → Rooms**, choose **Manage team** and
open the tab **Access**.

Before a team closes, Lockroom shows what happens:

- **People who are in its rooms without being in the team leave those rooms.** If a room loses its owner this way, the
  moderator who has been there longest takes over. If there is no moderator, Lockroom names the room and you choose an
  owner for it.
- **Guests, bots and people of connected workspaces stay** where they are. Remove them there if they should not be able
  to read it.
- **Links to its rooms and requests to join stop working.** Links do not work again when you reopen the team.

From then on, only people who manage all rooms can take a room out of the team or delete the team. When you delete it,
its rooms stay as private rooms for the people who are in them. When you open the team again, its invitations end. Lockroom
refuses to open it while a room outside the team has the same name as one inside.

**Who may invite people** into a team is **Nobody**, **Owners**, or **Owners and moderators**. They invite people under
**Manage team → Invitations**, by email or with a link that works for 1, 7 or 30 days. An invitation by email also shows
you a link, in case the mail does not arrive. People who use that link may have to confirm their email address first. At
most 50 invitations can be open at the same time. Only owners of the team, and people who manage all rooms, can invite a
moderator. New people get an account. In a closed team, that account can only find this team.

**What this person finds**, in the menu of a member under **Administration → Users**, limits somebody to **Only their
own teams**. Lockroom first shows which rooms they leave. After that they can only find the people and rooms of their
teams, do not see the shared phone book, and start with the channels of their team. Do not use this for people with a role for customer service. The filter **Finds** shows who has this setting.

### Permission schemes

With Enterprise, **Administration → Permission schemes** gives many teams and rooms the same rules: who can post, reply
in threads, react, mention everyone and add people, and who can make rooms in a team.

1. Choose **New scheme**, give it a name and choose the rules. People who run a room see the name next to the rules.
2. Under **Used by**, choose the teams and rooms that use it. Each choice applies at once. You can also choose the
   scheme in the settings of a room, and for a team on **Manage team**, on the tab **Access**.

Good to know:

- **A team's scheme applies to all its rooms**, also to rooms that are added later. A room that has its own scheme
  follows that one. Discussions do not follow a scheme.
- **A change applies everywhere at once.** Nobody can change these rules in the rooms themselves. The room settings show
  which scheme they come from.
- **Who makes rooms in the team** can be everyone in it. They can then also move a room that they own into the team.
  Guests can never make rooms in a team.
- **In a private room** only owners and moderators can add people, whatever the scheme says.
- **When you remove a scheme from a room**, the room follows the scheme of its team, or goes back to its own earlier
  rules.
- **When you delete a scheme**, the rooms keep its rules as their own. A room that had chosen it in a team with another
  scheme follows that one from then on. Lockroom tells you how many rooms this affects before you delete the scheme.
- **Without a licence** the schemes in use still apply. You can remove and delete them, but you cannot make or change
  them.

### Access policies

With Enterprise, **Administration → Access policies** decides who can be in a room, based on what Lockroom knows about
them. People who do not meet the policy are removed from the room and cannot join it.

1. Choose **New policy** and give it a name. Members of its rooms see that name, so do not mention the conditions in it.
2. Under **Who may come in**, add conditions about a **Group** (of Lockroom, or one that a provider reports), the **Kind of
   account**, or a **profile field**. Choose whether users must meet every condition or any of them. You can also add a
   group of conditions. A policy has at most 50 conditions. Only fields that users cannot change themselves can be used
   ([Profile fields](#profile-fields)).
3. Under **What it applies to**, choose rooms, teams, or **Levels**
   ([classification](editions.md#terms-of-use-network-rules-and-classification)). With **Also the rooms of this team**,
   a policy covers all rooms of a team, also those added later. A discussion follows its room.
4. **Add users who meet this policy to these rooms** also adds people. Without it, a policy only keeps people out.
   Nobody is added to a private or encrypted room, because there the owners and moderators decide who gets in.
5. Under **Always let in**, add up to 50 users or bots who can be there anyway, each with a reason. This is in the audit
   log.
6. Save it, and choose **Turn on**. Lockroom first shows who will be removed, who will be added, and which rooms lose their
   owner.

### From where

Under **From where**, a policy can also ask for a place. Choose **Add a place**, and whether users
must meet all of the places or any of them:

- **Network is one of**: IP addresses or ranges, such as `192.0.2.0/24`. If you use your own proxy, first [tell Lockroom
  which one it is](install.md#behind-a-reverse-proxy-you-already-run). Otherwise somebody can pretend to have another
  IP address. Lockroom warns you when it trusts every private network.
- **Device is confirmed by email**: users confirm a browser or app with a link that Lockroom sends them.
  This needs a mail server. A personal access token has no device, so it cannot open these rooms.
- **Device approved by administrator**: you approve it under **Administration → Devices**
  ([Every device](device-policy.md#every-device)). A personal access token cannot open these rooms either.
- **App is one of**: the web, desktop or mobile app. Lockroom relies on what the app says it is, so this does not stop an
  attacker.

Users in the wrong place stay in the room. It stays in their list with a lock, they cannot read anything in it, and
Lockroom tells them what to do: connect to the network, or **Confirm this device**. This also applies to people under
**Always let in**. People keep what they downloaded, printed or received by email or as a notification before.

### Only the files

For each room, team or level, a policy covers **The whole room** or **Only the files in it**. With only the files,
everybody stays in the room and can read the messages, but only users who meet the policy can open the files. The person
who sent a file can always open it. Such a policy does not add anyone to a room.

### Try it out first

With **Try out** you can test a policy without refusing anybody. Under **What would have happened** you see who it would
have refused in the last 30 days, in which room and why. You can download this as CSV. Choose **Turn on** when it is
right. If you change a policy that is on to **Try out**, it no longer keeps anybody out. Users it removed do not come back automatically.

### Once a policy is on

When something changes, such as somebody's department, Lockroom removes them from the rooms they no longer fit, and adds
them to rooms where the policy adds people. Good to know:

- **Held back.** If more than ten people, and more than one in five, would be removed from the rooms of a policy within
  an hour, they cannot get in but are not removed yet. The people who manage access policies get an email. Look at the
  policy and choose **Check again** if the directory was wrong, or **Remove them**.
- **Check a user** shows whether somebody meets the policy, and what is missing.
- **Turning a policy off** does not bring anybody back. You have to add the people it removed again.
- **A room shared with a connected workspace** cannot have a policy.
- **Giving a room another level or team** can make a policy apply to it. Lockroom first shows how many people will be
  removed. A moderator cannot do this if an owner of the room would be removed.
- **Users who stayed** were already in a room before the upgrade without meeting its requirements. They can keep reading
  it until you choose **Hold the policy for them too**, or change the conditions of the policy. Before you save that,
  Lockroom counts them among the people who will be removed.
- **Without a licence** the policies that are on still apply. You can view them, turn them off and delete them.

### Outside policy service

With Enterprise, your own server can also help decide who may enter the rooms of a policy. It must support the open
standard OpenID AuthZEN 1.0. Lockroom only asks it about users who meet the conditions of the policy. The service can
therefore keep users out, but never lets in anybody whom the conditions refuse. Lockroom does not ask about people under
**Always let in**.

Set it up under **Administration → Access policies → Outside policy service**:

1. Enter the **URL**. Lockroom adds the paths of the standard to it. If the service runs on a private network, first add
   its host name to **Internal hosts integrations may call** ([Keeping requests
   away](security.md#keeping-requests-away-from-your-own-network)).
2. Enter an **Access token** if the service asks for one.
3. **Ask again after, in minutes** sets how long an answer is valid: 1 to 1440, and 15 by default. **Keep an earlier
   yes, in minutes** sets how much longer a yes stays valid when the service does not answer: 0 to 1440, and 60 by
   default. An answer is always valid for at least three minutes.
4. Under **What Lockroom sends**, tick what the service gets to know. Lockroom always sends the user's ID in Lockroom. It only
   sends groups and profile fields if you tick them, and only fields that users cannot change themselves.
5. Choose **Save changes** and copy the **signing secret**. Lockroom shows it once.
6. Choose **Try the service**. Lockroom asks about you, for something called `relay-test`. It is fine if the answer is no.

Then open a policy and tick **Also ask the outside service**. Fill in **Name for the service** if the service uses
another name for the policy. Before you turn the policy on, Lockroom asks about everybody, and shows who would be removed
and for whom it got no answer.

- **A no** removes somebody from the rooms, or closes the files to them if the policy only covers files. If many people
  would be removed at once, they are [held back](#once-a-policy-is-on).
- **A yes** lets somebody in as the policy says. It does not add anyone to a private room.
- **No answer** does not remove anyone. An earlier yes stays valid for the time you chose. After that, the room stays in
  the list with a lock and nobody can read it. It opens automatically when the service says yes again. If you chose 0
  minutes, the room is locked within three minutes.
- **Users who are new** and join through an invitation, a team or a directory group are members at once. They see the
  room with a lock until the service says yes. A no removes them. For somebody you add by hand, the service must say yes
  first.
- **An error about one user** leaves only that user without an answer. It does not affect the others.
- **After an hour without an answer**, the people who manage access policies get an email.
- **If the service does not come back**, turn off the policies that ask it. That always works, also without a licence.

What the service must answer is in the [API guide](api-guide.md#decide-about-access-with-a-service-of-your-own).

### File rules

Under **Administration → Roles**, **Send files** and **Open and download files** decide who can do that at all. With
**Administration → File rules** you can go further. A rule stops everybody from opening files, sending files or both,
for the kinds you tick, except the roles you name.

- **Kinds** are pictures, video, sound, documents, archives, programs and other files. Lockroom looks at the first bytes
  and the extension of a file, so renaming a file does not help. Lockroom recognises programs by extensions such as `.exe`,
  `.bat`, `.ps1`, `.js`, `.py`, `.jar` and `.iso`. No list is complete.
- **Lockroom does not check what is inside an archive.** Add archives to the rule if that matters.
- **Except** can also name **Customers** and **People of connected workspaces**. Without that, a rule applies to them
  too.
- **Owners** are always allowed, and the person who sent a file can always open it.
- **Rooms classified … and higher** limits a rule to a classification level, with Enterprise. When the licence ends,
  such a rule still applies. You can delete it, but not change it.
- **A file that a rule closes** also stays out of search results, summaries, AI agents and public links for people who
  cannot open it.

There can be 50 rules. The allowed file types and the largest size stay under
**Administration → Messages and files**.

### Virus scanner

Lockroom can have every new file checked by a virus scanner that you run, such as ClamAV. First set up the scanner as
described in [Virus scanning](security.md#virus-scanning). Then, under **Administration → File rules → Virus scanner**:

1. Enter the **Server address of the scanner**: its host and port, such as `scanner:3310`.
2. Choose the **Largest file to check, in MB**.
3. Choose what happens to **Files that cannot be checked**: hold them back until released, or let them through.
4. **Check the connection**, then **Save changes**.

What people notice:

- A message appears at once. Its file says **Being checked for viruses…** and opens once it is found clean.
- A harmful file is removed. The message stays and says so, with the scanner's name for what it found.
- Customers and people without an account only see that a file is being checked or cannot be opened.
- A harmful picture, emoji, logo or sound is not used, and Lockroom asks the person who chose it for another one.
- In a room shared with a connected workspace, a file that cannot be checked within a minute is not sent.

**Held back and removed** lists the files that need a decision. You see the name, size, sender and room, and why, but
never what is in it. **Release** lets everybody in the room open the file although it was not checked. **Delete**
removes the file and keeps the message. A file released after its customer conversation was closed is not sent to the
customer.

If the scanner does not answer, new files wait and are checked automatically later. The overview of Administration warns
you about this, and about files that are held back. **Check older files** checks files from before you had the scanner.
They stay available in the meantime.

### Profile fields

Under **Administration → Profile fields** you choose what every profile can show. Besides a name and a type, a field can
have:

- **Users cannot change this**: you fill it in with **Fill in for a user**. If people had already filled in the field,
  Lockroom asks whether to clear or keep that.
- **Fill from sign-in attribute**: the provider or directory fills it in
  ([Identity](identity.md#profile-fields-from-sign-in)).
- **The choices are in order**: the first is the lowest, as with clearances. An access policy can then ask for at least,
  or at most, one of them. While a policy uses the field, you cannot rename or remove a choice that somebody has.

### Workspace marking

With Enterprise, you can show a line such as "Restricted" above every page of Lockroom, also before somebody signs in. Set
it under **Administration → Classification → Marking for the whole workspace**: a text of at most 60 characters, and one
of five colours. Leave the text empty to show no marking.

| Where it stands                                                                           | Where it does not                                   |
| ----------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Every page in the browser and in the desktop and mobile apps, also during calls           | The chat on your website, and mail to customers     |
| The page for a customer's video call, public rooms, and the page to unsubscribe from mail | Notifications, and what the API answers             |
| What is printed from a room, and exports as CSV, JSON, PDF, EML, calendar and ZIP files   | Files downloaded one by one, and workflow templates |
| Mail to users and guests                                                                  | A film in full screen on an iPhone                  |

An export has the marking from the moment it was made. PDF files cannot show every writing system. The page warns you if
your text has this problem. A script that reads Lockroom's CSV files should find columns by name, because the marking adds
a column, always the last one. **Without a licence** the marking stays, and you can only remove it.

## Tokens, the API and other applications

### Access tokens

With an access token, a script or bot uses Lockroom as the user or bot that the token belongs to. **Administration → Access
tokens** lists all tokens, with their owner, when they were made and last used, and when they end. You need the
permission to manage users.

- **To revoke some**, tick them and choose **Revoke selected**.
- **To revoke all**, choose **Revoke all**. Tokens of bots stay unless you tick **Also those of bots**. Your own tokens
  are revoked too.

Everything that uses a revoked token stops working at once, and you cannot undo it. Tokens of users with permissions
that you do not have stay, and Lockroom tells you how many. Two kinds of tokens are not in the list: tokens for
provisioning, and tokens that [applications](#applications) get when users sign in to them.

**To make tokens end**, fill in **Longest life of an access token, in days** under **Administration → Registration and
sessions**. 0 means no limit. This applies to new tokens. A token for a bot gets the longest life that you allow.
Existing tokens stay as they are. If some of them last longer, Lockroom tells you how many and offers **Give those an end
too**. They then end after the number of days you set, but never within 8 days. You cannot undo this, not even with a
higher limit later.

Users get an email a week before their token ends. For a bot, everybody who manages integrations gets it. Lockroom does not
send an email for a token made for a week or less, so do not expect one if your limit is that short.

A script can do all of this too, with a token that has the `admin` scope
([API guide](api-guide.md#users-access-and-teams)).

### API access

**Administration → API access** limits how many requests Lockroom accepts, and sets which websites can work with it.
Everything here is off until you fill something in.

**Limits** are in requests a minute, and 0 means no limit:

| Setting                            | Lowest | What it counts                                                                  |
| ---------------------------------- | ------ | ------------------------------------------------------------------------------- |
| Requests a minute per access token | 10     | Each token separately, also tokens of bots                                      |
| Requests a minute per user         | 600    | Everything a user does, in the app and with tokens. Every picture is a request. |
| Requests a minute per IP address   | 600    | Everybody behind that IP address together, such as an office                    |

- **With your own proxy**, first check that Lockroom gets the IP address of each user ([Behind a reverse
  proxy](install.md#behind-a-reverse-proxy-you-already-run)). Otherwise all users can count as one. The page warns you
  when most sessions come from one IP address.
- **With IPv6**, a whole /64 network counts as one IP address, so devices on it share the limit.
- **To leave out your office**, fill in its IP address under **IP addresses without a limit**, one IP address or range
  per line.
- **You cannot lock yourself out.** The limits never apply in the browser to people who can change this page. They do
  apply to their tokens.
- **Signing in** does not count. It has its own limits.

When people reach a limit, they see "Too many requests" and how many seconds they have to wait. The app then continues
by itself and sends what was waiting. If they sign out before that, Lockroom asks first. **Refused in the last hour** shows
who reached a limit. A script gets error 429 ([API guide](api-guide.md#too-many-requests)).

Write **websites** one per line, such as `https://intranet.example.com`, without a page after it:

- **Websites that may call the API** lets scripts in the pages of that website use the API from the browser. They need
  an access token, and never act as the person who is signed in to Lockroom. Everybody who can open the page can read that
  token. How such a page calls the API is in the [API guide](api-guide.md#call-the-api-from-a-web-page).
- **Websites that may show Lockroom** lets a website show Lockroom in a frame. Add only your own, on the same domain as Lockroom:
  `intranet.example.com` with `chat.example.com`. On another domain nobody stays signed in. Signing in and
  Administration open in a separate window. To let your portal sign users in, see [Lockroom in your own
  portal](sign-in-with-lockroom.md#lockroom-in-your-own-portal).

The [chat widget](livechat.md) has its own list.

### Applications

Users can sign in to your other applications, such as a wiki, with their Lockroom account. Add each of them under
**Administration → Applications**, and choose what it can see about a user and who can use it. It never sees rooms or
messages. Users can [remove an application](user-guide.md#applications-with-your-account) from their account again. The
steps are in [Sign in with Lockroom](sign-in-with-lockroom.md).

## Setting it up

| Guide                                             | What it covers                                                               |
| ------------------------------------------------- | ---------------------------------------------------------------------------- |
| [Install](install.md)                             | Requirements, Docker Compose, Kubernetes with Helm, every setting            |
| [Identity](identity.md)                           | Single sign-on, LDAP and SCIM; passwords, locks, passkeys, two-factor        |
| [Sign in with Lockroom](sign-in-with-lockroom.md) | Your other applications with a Lockroom account, and Lockroom in your portal |
| [Mail through Microsoft 365](microsoft-365.md)    | Mailboxes at Microsoft 365, without a password                               |
| [Device policy](device-policy.md)                 | Rules for devices and the mobile app, signing out and wiping devices         |
| [Livechat](livechat.md)                           | The chat window on your website, and where to start                          |
| [Livechat: routing](livechat-routing.md)          | Agents, departments, business hours, the queue, targets and units            |
| [Livechat: channels](livechat-channels.md)        | Email inboxes, messaging services and what customers are sent                |
| [Livechat: contacts](livechat-customers.md)       | Contacts, deleting data, consent and campaigns                               |
| [Livechat: reports](livechat-reports.md)          | The live board, the list, reports and scores                                 |
| [Calls and meetings](calls.md)                    | LiveKit with Docker Compose or your own, recording, captions, firewalls      |
| [Telephony](telephony.md)                         | Connecting your telephone exchange: ports, firewall, TLS and sizing          |
| [AI assistant](ai-assistant.md)                   | Summaries, answers, translation and AI agents with a model you choose        |
| [Connected workspaces](connected-workspaces.md)   | Rooms shared with another organisation's Lockroom                            |
| [Apps](apps.md)                                   | Lockroom Desktop, the mobile apps and notifications while they are closed    |
| [Production checklist](production-checklist.md)   | What to check before people rely on Lockroom                                 |

## Keeping it running

| Guide                                           | What it covers                                                                        |
| ----------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Operate](operate.md)                           | Health and monitoring, backups, new versions, every page of Administration            |
| [Networks without internet](closed-networks.md) | What works on phones and computers without internet, certificates and managed devices |
| [Security and data flows](security.md)          | Every outside connection and how to switch it off, running without internet           |
| [Sizing](sizing.md)                             | Layouts by number of people, pooling, storage, measurements                           |
| [High availability](high-availability.md)       | Running without a single point of failure, and restoring after losing it all          |
| [Upgrade guide](upgrade-guide.md)               | Moving to a new version, and going back                                               |
| [Troubleshooting](troubleshooting.md)           | The most common problems and their fixes                                              |
| [Importing data](import-format.md)              | People and messages from CSV, Slack, Mattermost or the Lockroom format                |

## Editions and help

[Editions](editions.md) compares Community and Enterprise, [Licensing](licensing.md) explains licence keys, and
[Support](support.md) tells you where to ask questions and which versions are supported. What changed in each version is
in the [release notes](release-notes.md).
