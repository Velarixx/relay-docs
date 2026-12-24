# Release notes

[Documentation](README.md) › Release notes

What changed in each version of Relay, newest first. Read the version you are moving to, and
any in between, before you [upgrade](upgrade-guide.md). Anything you must do is under
**Action needed**.

## Next version

Changes on the way to the next release.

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

**Action needed:** with Docker Compose, take the new `docker-compose.yml` and `.env.example`
from the deploy files; your `.env` keeps working as it is. With calls in the stack, open port 3478
(UDP) as well. To use Own brand, ask for your licence
to be issued again: one made before this version does not name it. On Kubernetes with two or more
replicas, upgrade at a moment without calls: while the old and the new version run side by side, a
call can be cut off. People can start it again at once. If you have a slash command of your own
called `/call`, give it another name: Relay now has one, and yours no longer runs.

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
