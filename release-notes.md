# Release notes

[Documentation](README.md) › Release notes

What changed in each version of Relay, newest first. Read the version you are moving to, and
any in between, before you [upgrade](upgrade-guide.md). Anything you must do is under
**Action needed**.

## Next version

Changes on the way to the next release.

**Action needed**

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
- **Your own scripts:** see [Customer conversations for your own systems](#customer-conversations-for-your-own-systems).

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
