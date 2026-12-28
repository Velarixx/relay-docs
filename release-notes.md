# Release notes

[Documentation](README.md) › Release notes

What changed in each version of Relay, newest first. Read the version you are moving to, and
any in between, before you [upgrade](upgrade-guide.md). Anything you must do is under
**Action needed**.

## 0.3.1

**Action needed**

- **Only the people of a private room let others in.** An owner adds people, and so does a moderator whom an owner
  chose. Administrators and access policies no longer do. Everybody who is in a room stays. Links and guest invitations
  made by somebody who may not add people there have ended: ask an owner for a new one.
- **Private rooms without an owner:** give them one under **Administration → Rooms**, best before you upgrade. A room
  whose only owner is switched off counts as one without an owner.
- **Private rooms that were a channel once:** look at who is owner or moderator there, because they let people in.
- **Private rooms that a whole team joins, or that follow a directory group:** the group goes on bringing people in until
  an owner lets it go. With a team, only people whom an owner or moderator of that team brings in still come along.
- **Scripts that use a token of the bot of a webhook, an AI agent or an extension** stop working. Make a bot for them
  under **Administration → Integrations**.
- **People who have only Google:** most of them get a code by email before their first important change, because Google
  often lets people in without asking. Set up a mail server, or let owners add a passkey or an authenticator app.
- **SAML with a NameID that changes at every sign-in** (transient): it opens no new accounts any more. Let the provider
  send a lasting one. Who is connected already gets in when the provider sends their email address.
- **Outgoing webhooks of private rooms** send nothing when whoever made them has left the room or is switched off. The
  audit log then says `webhook.outgoing_held`. An owner or moderator of the room makes a new one.

More in the upgrade guide: [private rooms](upgrade-guide.md#private-rooms-since-031) and
[signing in](upgrade-guide.md#signing-in-since-031).

**New and changed**

- **Ready settings for SAML** with Microsoft Entra ID, Okta, Google Workspace, Keycloak and AD FS, made from what they
  document ([SAML 2.0](identity.md#saml-20)). **Try it** says what is missing: an email address, a name, groups or a
  lasting ID.
- SAML providers that sign only the answer or only the assertion work, and people can start at the app page of their
  provider. A sign-in page that was left open starts again by itself, and signing in from two tabs works.
- Whoever is in more groups than Entra ID sends keeps their groups, roles and rooms. Administrators see that it happened.
- A SAML provider can be set not to vouch for email addresses. A SAML answer counts only in the browser that asked for it.
- A username that comes from an email address moves somebody's sign-in only when it is the email address of the account.
- A passkey that was only a second step can become enough to sign in ([Passkeys](user-guide.md#passkeys)).
- SCIM keeps names of groups up to 256 characters.
- When a channel becomes private, bots and guests lose their role as owner or moderator there, the whole team no longer
  joins by itself, and whoever makes the change first sees who the other owners and moderators are.
- In a private room only an owner or moderator sets up a webhook, has an AI agent serve it, lets an extension stay, or
  shares it with a connected workspace.
- A new token for a bot takes it out of private rooms you are not in, and gives it no higher role than yours in the
  others. Relay asks first.
- A room that follows a workflow in a private room hears from it only while somebody who had it follow is in that room.
  A task no longer runs `/invite` or a command of an extension in a private room; somebody types it.
- The room shows who made somebody an owner, a moderator or a regular member, and the audit log has it.
- Nobody becomes owner of a room by their own change, such as closing a team or switching off an account. Another
  moderator does, or the room waits for an owner under **Administration → Rooms**.
- The last active owner of a room chooses another before leaving.
- A private room set as a room that new accounts start in takes in nobody any more.

## 0.3.0

**Action needed**

- **Security, for everybody on 0.2.0: upgrade today, then check your audit log.** In that version a stranger could sign
  in to an account that has no password in Relay: people who come through a sign-in provider, a directory, SCIM or an
  import, and bots. Version 0.1.0 has no such accounts. Accounts with a password were safe from this, and two-factor
  sign-in was still asked where somebody had it on. The upgrade closes this once **every** server runs the new version;
  until then, keep Relay off the internet where you can. It does not sign out anybody who came in before:
  [see whether somebody did](upgrade-guide.md#check-for-strangers-after-the-upgrade).
- **Security, where others than owners manage users:** they could take over an owner's account. That is closed too
  ([Safer accounts](#safer-accounts)). See under **Administration → Users** whether the owners are who you expect.
- **Upgrade at a quiet moment, and finish every server.** While the database changes, a message can be refused; it can
  be sent again. With more than one server, use passkeys, access policies, file rules, closed teams, password rules, locks, CAS and
  the new SAML settings only when all of them run the new version
  ([Upgrade guide](upgrade-guide.md#signing-in-and-access-since-030)).
- **Everybody is asked once who they are**, at their first important change after the upgrade. A script that signs in
  with a password and changes Administration for longer than 15 minutes is refused with `confirm_required`: give it a
  personal access token.
- **Behind a proxy of your own, before you upgrade:** it must pass the host name on (`Host`, or `X-Forwarded-Host` from
  an address in `TRUST_PROXY`), or people must use the address in `PUBLIC_URL`. Live connections from any other address
  are now refused; the log then says "a live connection from another site was refused". The Caddy of the Compose file
  does this already.
- **Rooms that require attributes** now have an access policy that asks the same. Who was in such a room without meeting
  it stays until you decide. Give these policies a name of your own: members do not see the one the update made up.
  Every role that could manage all rooms can now also manage access policies: take **Manage access policies** away where
  it does not fit.
- **SCIM beside more than one sign-in provider:** turn on **This provider vouches for email addresses** for your own
  OpenID Connect provider. Otherwise people who come through it for the first time from now on can lose that connection
  when SCIM finds them. Who has an account already normally keeps theirs
  ([Accounts nobody confirmed](identity.md#accounts-nobody-confirmed)).
- **Roles of your own that manage users or roles:** they can no longer give rights that they do not have, nor change people
  with more rights. An owner can.
- **Bots and scripts that write to people or add them to rooms by id:** give their role **Find users and browse
  channels**, or let them share a room with those people. Otherwise Relay answers `user_not_found`.
- **Open guest invitations:** look through them. They keep their rooms, except direct messages and customer conversations.
- **Docker Compose:** take the new `docker-compose.yml` and `.env.example` from the deploy files; your `.env` keeps
  working as it is. With calls in the stack, open port 3478 (UDP) as well.
- **Own brand:** ask for your licence to be issued again: one made before this version does not name it.
- **Kubernetes with two or more replicas:** upgrade at a moment without calls. While the old and the new version run
  side by side, a call can be cut off. People can start it again at once.
- **A slash command of your own called `/call`:** give it another name. Relay now has one, and yours no longer runs.
- **Roles of your own for customer service:** tick **Start customer conversations**, **Make and send campaigns**,
  **Delete closed customer conversations** or **Supervise customer service of their own units** where somebody should have
  them. Only the roles that Relay brings got these; everything they could do before, your own roles kept. Your roles that
  answer customers can now also ask a colleague along, block a contact and send a transcript: take that away where it does
  not fit.
- **An office where many people chat from one IP address:** no more than 20 chats can begin from one IP address in an
  hour. Raise `RATE_LIMIT_CHATS_PER_IP` when that is too few.
- **Privacy statement:** your agents now see which pages of your website a customer goes to during a chat, and reports keep
  figures about agents until you choose after how many months they are deleted. Say so where you have to
  ([What is kept of agents](livechat-reports.md#what-is-kept-of-agents)).
- **Your own scripts:** see [Signing in and access for your own systems](#signing-in-and-access-for-your-own-systems)
  and [Customer conversations for your own systems](#customer-conversations-for-your-own-systems).

### Signing in

- **Passkeys.** Sign in with a fingerprint, face or PIN, or with a security key, in place of the password or as the
  second step. With a passkey you can also go on without a password ([Passkeys](user-guide.md#passkeys)). They were
  tried with a stand-in for the phone and the key, and not with the devices themselves.
- **Relay confirms that it is you** before an important change in Administration or to your own account. You are then
  not asked again for 15 minutes, and what you filled in stays. Administrators choose how long
  ([Confirm that it is you](user-guide.md#confirm-that-it-is-you)).
- **Sign in the app with a code** that you make in a browser, for passkeys and providers that do not work in the desktop
  and mobile apps ([Sign in the app with a code](user-guide.md#sign-in-the-app-with-a-code)).
- **See how you sign in**, and connect or disconnect a provider yourself, under **Settings → Security**.
- **Rules for passwords:** kinds of character, earlier passwords that are refused, and a number of days after which a
  password ends. The rules stand under the field while you type. All of them are off until you turn them on
  ([Passwords and locks](identity.md#passwords-and-locks)).
- **A lock after wrong passwords.** Off until you turn it on. Browsers the person signed in with before are counted
  apart, so that a stranger does not lock somebody out of their own computer.
- **Set a password for somebody** under **Administration → Users**. They choose their own at the next sign-in.
- **Turn passwords off** for everybody but guests, or for everybody but one emergency account
  ([Sign in without passwords](identity.md#sign-in-without-passwords)).
- **Move people to another way of signing in.** Nothing changes for them until they sign in the new way, and you see how
  many have moved
  ([Move people](identity.md#move-people-to-another-way-of-signing-in)).

### Sign-in providers and directories

What you have set up keeps working as it did. What there is new is off until you turn it on, except two protections: the
stop of a directory sync, and what happens to accounts nobody confirmed. The ready settings, CAS and what is new for
SAML were tried with stand-ins, and not with the services themselves.

- **Ready settings for twelve providers**, such as Microsoft Entra ID, Google Workspace, Okta and Keycloak: choose one
  and fill in what only you know ([Ready settings](identity.md#ready-settings)).
- **Try it first.** **Try it** shows what a provider sends and which account it opens, and **Try these settings** whom a
  directory finds and what a sync would do. Nothing is changed by it.
- **SAML from metadata.** Relay reads a provider's metadata and can go on following it, so that a new certificate there
  locks nobody out. It can sign its requests, accept only encrypted answers, and sign people out on both sides
  ([SAML 2.0](identity.md#saml-20)).
- **CAS** 2 and 3 ([CAS](identity.md#cas)).
- **Only these email domains** limits who may come in through a provider, and **This provider vouches for email
  addresses** lets an OpenID Connect or CAS provider connect people to the account they have.
- **Pictures** can come from the provider or the directory.
- **A directory sync stops** and waits for you when it would deactivate more than 20 users and more than half of those
  connected ([When many are missing](identity.md#when-many-are-missing)). This holds at once, also for the directories
  you have.
- **An account nobody confirmed becomes its owner's.** When a provider, the directory or SCIM says whose email address
  it is, the old password, second step, sessions and tokens stop, and the person gets an email.
- **Deleting or hiding a provider** says how many people would have no other way to sign in.

### Who finds and reads what

- **Closed teams.** Only the members of a closed team find its rooms and can read them. You see who leaves which rooms
  before you close it. People can be invited into a team by email or with a link, and **Manage team** shows its people,
  invitations and rooms ([Closed teams](admin-guide.md#closed-teams)).
- **Somebody can find only their own teams.** Choose it under **Administration → Users**, after seeing which rooms they
  leave.
- **Access policies** (Enterprise) replace the page where a room required attributes. Who may be in a room depends on
  groups, the kind of account and profile fields, for rooms, whole teams or every room of a classification level. You
  see who leaves and who is added before it counts ([Access policies](admin-guide.md#access-policies)).
- **An access policy can ask from where** somebody opens a room: a network, a confirmed device or an app. It can cover
  only the files of a room, and you can try it out first to see whom it would refuse
  ([From where](admin-guide.md#from-where)).
- **File rules** say which kinds of files nobody may send or open, except the roles you name. **Send files** and **Open and
  download files** are now permissions of a role; everybody keeps them until you take them away
  ([File rules](admin-guide.md#file-rules)).
- **A program that calls itself a picture is refused** from now on. Otherwise nothing changes for files.
- **A role that is the only one somebody has** can no longer be deleted. Give those people another role first.
- **Discussions follow the policy of their room.** Before, a discussion could be read by people whom its room kept out.
- **Four ready roles** for a part of Administration, one of which only looks: **Read-only administrator**, **User
  administrator**, **Room administrator** and **Integration administrator** ([Roles](admin-guide.md#roles)).
- **Profile fields** can be locked, so that only you or the sign-in fills them, and their choices can have an order.
- **Rooms without an owner** are listed under **Administration → Rooms**, where you give them one.
- **Who is online** is shown to guests, and to others who may not find users, only of people they share a room with.
  They can no longer write to others, add or block them by their id.

### Signing in and access for your own systems

- A script that signs in as a browser does is refused an important change with `confirm_required` when it proved too
  long ago who it is ([Confirming who you are](api-guide.md#confirming-who-you-are)). Personal access tokens are never
  asked.
- `permissions` in `GET /api/v1/me` and `GET /api/v1/admin/roles` leaves out the permissions that are new; they are in
  `newPermissions` beside it. Send both when you change a role.
- Changing a room's level or team can be refused with `people_would_leave`, and a profile field with `field_has_values`,
  `people_would_lose_access` or `choice_in_use`, until you say that you know ([Errors](api-guide.md#errors)).
- Signing in through a directory that cannot be reached answers 503 with `directory_away`, where it was 401.
- A provider that an access policy names cannot be deleted: `provider_in_policy`.

### Customer conversations

What there is new is off or empty after the upgrade. Some things are there at once, for they have no switch or begin
switched on:

- **For customers:** their place in the queue, that somebody is writing, a tone and a number for new answers, formatting
  and emoji, and a menu to change department, open the chat in a window, end it or delete their own data. What a bot or an
  extension shows as a card is now visible to them, also in chats that were open already.
- **For agents:** a bar and a sound when a customer waits, wherever they are in Relay, and a notification on their devices
  when they have no Relay open. Under **Settings → Notifications** they choose the sound or none. Where read
  receipts are on, they see that a customer has read their answer.
- **Agents can call customers on your website** when calls are set up. **Calls to customers** turns that off, and
  **Customers can delete their data** the menu entry for customers.

New to set up, in the order of the [guides](livechat.md#in-which-order):

- **Questions before a chat**, who can start one, a privacy notice, and a code by email that proves an email address.
  Codes need a mail server.
- **The look of the widget:** texts in every language, a logo, left or right, a style sheet, and hidden names of agents.
  Your pages can open the chat, fill it in and hear what happens.
- **Greetings** by page, time, visitor or signal, also decided by a service of your own; questions with buttons.
- **Clocks:** give back or close the chats of an agent who went offline, pass on a chat nobody answers, put a silent one on
  hold, close one whose customer left. All are off until you set them.
- **Teams:** ask a colleague along, give back to the queue, departments that take over from each other or hand over only to
  some, an owner for a contact, and with Enterprise units with supervisors, and a tag or note that is asked before closing.
- **Offline messages in the queue**, answered by email.
- **A service of your own that chooses** who gets a customer.
- **More than one email inbox**, each with a department. Your support mailbox became the first by itself.
- **Channels from extensions**, and the extension **Own system** for your own app or shop.
- **Messenger and Instagram** (Enterprise), next to WhatsApp, SMS and Telegram. They were tried against stand-ins and not
  against the services themselves.
- **An opening and a closing message** for each channel, and **writing to a customer first**.
- **Answers that are translated** for the customer (Enterprise), and **transcripts** by email, in print, or sent by
  themselves when a conversation ends.
- **Contacts:** add, block, import and export them, and delete a customer with everything there is of them.
- **Consent and campaigns** (Enterprise) by email, SMS or WhatsApp to customers who agreed.
- **Priorities of your own with three targets** (Enterprise), warnings before one is missed, and a live board.
- **A list of every conversation** that searches what was said, and reports with many more figures (Enterprise).

What works differently from before:

- **Answers by email and on messaging channels go out in the background.** One that does not arrive says so in the
  conversation, with **Send again**.
- **A new channel cannot call a server inside your own network** until its host name is among the **Internal hosts
  integrations may call**. The channels you have keep working.
- **An email conversation begins with its subject.**
- **Only a person's answer counts as the first answer.** What a bot said counted before; the figures you have were
  counted again.
- **A target can count business hours only.** Your minutes to a first answer were kept as they were.
- **The URL of a page is kept without what follows a `?` or `#`**, also in the conversations you have.
- **The PDF of a conversation holds what the customer read.** It always had the internal notes. For those, open **Print**, tick
  **Include internal notes** and choose **Download PDF** there.
- **The mailbox for answers to notifications** can no longer be one that an inbox of customer service reads, nor the other way
  round.
- **A transcript also has what colleagues said in a thread** where agents read it. The customer never gets that.

### Customer conversations for your own systems

- The texts of the chat on your website and the minutes to a first answer moved out of
  `PATCH /api/v1/admin/settings`. The keys `livechat.title`, `livechat.titleNl`, `livechat.intro`, `livechat.introNl` and
  the four `livechat.sla…` are refused there now: use `livechat.texts`, which has every language, and
  `PUT /api/v1/livechat/priorities`. What you had set is kept.
- The three `livechat.email…` settings and the request that checked the support mailbox are gone. Inboxes are channels:
  `/api/v1/livechat/channels`.
- `GET /api/v1/livechat/tags` answers with `{ name, departmentIds }` for each tag, `GET /api/v1/livechat/canned` with
  `responses` and `values`, `GET /api/v1/livechat/priorities` with targets, counts and `warnPercent`, and
  `GET /api/v1/livechat/monitor` with a board.
- New are `PUT /api/v1/livechat/priorities/levels`, which needs the `rev` you read, and `GET /api/v1/livechat/waiting`.
- `GET /api/v1/livechat/conversations/{roomId}/transcript` includes what was said in threads.
- `GET /api/v1/livechat/conversations/{roomId}/transcript.pdf` leaves out the internal notes unless you add `notes=true`.
- Closing can be refused with `tags_required` or `summary_required`.
- Outgoing webhooks also hear `livechat.requeued`, `livechat.transferred`, `livechat.held`, `livechat.resumed` and
  `livechat.target_missed`. Each event also has your own fields, the priority, how the customer was verified, and the
  outcome ([Customer conversation events](api-guide.md#customer-conversation-events)).
- In extensions, an error about what you passed on begins with `invalid_input: `.

### Safer accounts

- **An account without a password cannot be signed in to with one.** In 0.2.0 it could
  ([Check for strangers](upgrade-guide.md#check-for-strangers-after-the-upgrade)).
- **Owners are changed by owners only.** Whoever manages users can no longer change, reset, sign out, export or switch off
  an owner or a person with more rights, nor give a role with rights they do not have. That holds for roles, invitations,
  imports, SCIM and the groups of a sign-in provider as well.
- **Imported people can sign in.** They, and people an administrator adds, choose a password through the welcome mail or
  **Forgot password**. Who signs in through a provider or a directory gets a mail that says where.
- **Guessing is harder.** Wrong two-factor codes count per person, also when somebody starts to sign in again. Only
  failed sign-ins count towards the limit per account. Wrong passwords that are typed to change a password or two-factor
  authentication, or to delete an account, count as well.
- **Sign-in providers.** Owners are not linked by email address any more; links that exist stay. Changing the address of a
  provider asks for its secret again. A group can be mapped to a role that exists, and not to guest or bot: people who got
  the guest role that way keep it until you take it away. A failed sign-in ends on a page that says why, the page you were
  going to is kept through the second step, and OpenID providers without a userinfo address work.
- **Files follow their message.** A file of a message that was deleted or waits for a reviewer cannot be opened by anybody,
  also not by a link or in a connected workspace, and such a message cannot be forwarded. After a restore, the file reaches
  the connected workspace when both have this version. **Download all** works for supervisors who read a customer
  conversation without being in it.
- **Logs** no longer hold sign-in codes, tokens or secrets that were part of an address.

### Everything else

- **A file that is too large** is refused with 413 and `file_too_large`. The logo of the widget, the import of contacts and
  your own sounds answer 400. Some uploads gave `fst_req_file_too_large` before.
- **Themes and display.** Four themes (light, dark and a high-contrast version of each), a theme
  of your own with its accent and tint, and choices for spacing, text size, motion, the key that
  sends, how names are shown and whether pictures start folded. They follow you to every device
  ([Theme and display](user-guide.md#theme-and-display)).
- **Your organisation's brand.** A sign-in picture, a default theme and links to your own terms,
  privacy statement and help. With Enterprise also a style sheet, a home page, your own name in
  place of Relay's, the themes people may choose and a theme per team
  ([Own brand](operate.md#own-brand)).
- **Enterprise features stop when a licence lapses.** WhatsApp, SMS and Telegram channels no
  longer take messages in or send agents' replies out without a valid licence, and the audit
  stream, scheduled compliance exports and connected-workspace delivery wait until there is one
  again. Nothing is lost: waiting events and messages go out once a licence is back.
- **Threads in a customer conversation stay between colleagues.** What agents wrote in a thread was
  also sent to customers who wrote by email, WhatsApp, SMS or Telegram. It no longer is. In earlier
  versions, use an internal note instead.
- **The URL of your mail server can only send mail.** Someone who may change the email settings could
  put options behind the question mark that made the server start a program. Relay now takes only
  options about the connection, such as `requireTLS` and `tls.rejectUnauthorized`, and leaves out the
  rest. In earlier versions, give the right to change settings only to people who also run the server.
- **No message from a customer is lost over `@all` or `@here`.** Relay refused a message with these
  words, and an email with them was tried again every minute, each time with a new conversation.

- **Calls from the Compose file.** `docker compose --profile calls up -d` runs LiveKit in the
  stack, under a name of its own with a certificate from Caddy
  ([Calls and meetings](calls.md#calls-with-docker-compose)).
- **Any setting with Compose.** Settings the Compose file does not list go in `relay.env`
  ([Install](install.md#settings-the-compose-file-does-not-list)).
- **Restoring a backup empties the database first**, so going back to an earlier version leaves
  nothing a newer one added behind.

- **Extensions without a network, also in the image.** The image ran on a version of Node.js that
  left the network open to extensions; it now runs on Node.js 26, which closes it, and Relay starts
  no extension on a version that cannot.
- **Recording with Docker Compose.** `--profile recording` runs the recorder in the stack
  ([Recording](calls.md#recording)).
- **Recordings that always end.** Stopping a recording right after it started could be missed and
  leave it running; Relay now asks until it has ended. A recording that reaches a limit is kept.
- **Bring others into a call.** Add people to a call that is going on, also from outside the room;
  start or join a call with `/call`, or with a link to a room's call. Administrators see which calls
  are going on and who took part in past ones ([Calls and meetings](calls.md#what-people-get)).
- **Meetings that repeat.** A meeting can repeat every day, from Monday to Friday, every week or
  every month. Change or cancel one date or all of them; **Meetings** in a room's More menu lists
  what is coming ([Meetings](user-guide.md#meetings)).
- **Invitations by email.** Members you invite get a mail with a calendar file when a meeting is planned,
  changed or cancelled. Colleagues from outside the room and any other email address can be invited
  too: each gets a link of their own and waits until someone lets them in. So Relay now sends mail
  to addresses outside your organisation. Users may do this from the start, and guests may not: take
  **Invite others to meetings by email** from a role under **Roles**, or turn guest links off for
  everyone ([Calls and meetings](calls.md#what-people-get)).
- **A guest is let in for one date.** Whoever was let into a meeting asks again for its next date.
- **Relay Desktop says when a server is away.** It used to remember a server address with a mistake in
  it and then show an error page at every start. It now checks the address before keeping it, keeps
  trying a server that does not answer, and offers to change it, in all five languages
  ([Relay Desktop](apps.md#relay-desktop)).
- **Test your connection.** Under **Settings → Devices** everyone can check whether calls work from
  where they are: each route to the media server, the microphone and the camera, with what to tell
  you when one fails and a log to download ([Test a connection](calls.md#test-a-connection)).
- **Call figures.** `/metrics` and the Grafana dashboard show calls going on, how they end and
  their quality ([Figures about calls](operate.md#figures-about-calls)).
- **Nobody is recorded without agreeing.** A recording now asks everyone in the call first, guests
  and those who join later too; who does not agree can listen and watch. You set how long a
  recording may last, its quality and the spoken language, and a recording gets a transcript also
  when captions were off ([Recording](calls.md#recording)).
- **Calls in BigBlueButton or Jitsi Meet.** A workspace or a single room can hold its calls in a meeting
  service you already run; ringing, joining and the history stay in Relay. An extension can add other
  services ([Calls in another meeting service](calls.md#calls-in-another-meeting-service)).
- **Phone calls in Relay.** Connect your own telephone exchange or SIP provider and give users an extension
  number: phone calls to it ring in Relay on all their devices (Enterprise,
  [Telephony](telephony.md)). Licences issued before this version do not include telephony yet; ask for
  a new one.
- **Calling out, hold and transfer.** Users call numbers from the new page **Telephone**, put a call on hold
  with music, press keys in a menu, transfer to a colleague (asked first or not) or a number, and add a
  number. Calling outside takes the permission **Call outside numbers**, and limits on countries, numbers,
  calls and minutes guard the bill ([What calling may cost](telephony.md#what-calling-may-cost)).
- **A phone book and phone links.** Everyone who phones shares a phone book, filled by hand or from a CSV
  file, and callers in it have a name. Extension numbers can come from LDAP or SCIM
  ([Telephony](telephony.md#extension-numbers-from-your-directory)). A phone link in a browser or another
  program fills in the number in Relay, which calls it only after a press.
- **Customer service by telephone.** A phone number for a department rings its available agents, the first to
  answer gets the caller, and the call is kept in the conversation of that customer. Missed calls wait in the
  queue to be called back
  ([Telephony](telephony.md#customer-service-by-telephone)).
- **Joining a meeting by phone.** Turn it on when you plan a meeting: the card and the invitations show a
  number and a PIN. Hosts mute and remove callers, and nobody who calls is recorded without a yes
  ([Telephony](telephony.md#meetings-by-telephone)).
- **A telephone service for your exchange.** `--profile telephony` runs LiveKit SIP in the stack, and
  the Helm chart can run it too ([Telephony](telephony.md)).
- **Calls without internet.** Calls work on a network that is cut off from the internet, and browsers
  in a call no longer ask public STUN servers for their IP address
  ([Without internet](calls.md#without-internet)).
- **No call buttons without a media server.** A server that runs without LiveKit no longer
  shows the call and meeting buttons, which could only answer that calls are not set up.
- **Small repairs.** Forwarding to somebody who cannot be written to no longer leaves an empty direct message behind.
  Somebody who has to accept the terms of use and set up two-factor authentication can do both. Letting somebody in who
  may not come into the room says why.
- **Dutch keeps the usual IT words.** The Dutch interface says thread, workspace, direct message,
  call and audit log, as Dutch teams do, and names the Enterprise features as the site does.

## 0.2.0 (25 November 2026)

The first public Community release.

- **Messaging:** channels, private rooms, direct messages, threads, discussions, teams,
  broadcast rooms, mentions and user groups, reactions, custom emoji, pins, bookmarks,
  forwarding, scheduled messages, reminders, message priority with acknowledgement, files with
  previews, voice and video messages, link previews, drafts, and end-to-end encrypted rooms.
- **Calls and meetings** on LiveKit, with screen sharing, host controls, planned meetings and
  guest links.
- **Customer conversations:** the livechat window for your website, email, departments,
  routing, canned responses, transcripts, contacts and reports.
- **Accounts and administration:** single sign-on (OIDC, OAuth 2.0, SAML, LDAP with sync),
  two-factor sign-in, roles and permissions, guests, the audit log, profile fields, imports from
  CSV, Slack, Mattermost and the Relay format, and data export.
- **Integrations:** the REST API, access tokens, bots, webhooks, slash commands, interactive
  cards, and signed extensions from a catalogue.
- **Enterprise:** everything listed under [Editions](editions.md), switched on by a licence key.
- **Running it:** Docker Compose with automatic HTTPS, a Helm chart, backups and restores,
  Prometheus metrics and a Grafana dashboard, five languages (English, Dutch, German, French and
  Spanish), Relay Desktop for Windows.

**Action needed:** none.

## 0.1.0 (23 November 2026)

The first version, for early installations: messaging, notifications, search, roles, the admin
console and the Compose stack. Every release since is checked by upgrading a workspace saved by
0.1.0.
