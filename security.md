# Security and data flows

[Documentation](README.md) › Security

How Relay protects what is stored in it, every connection it makes to the outside world and how
to switch each one off, and how to run it without internet access.

## What Relay connects to

Relay talks only to the services you configure. Apart from Postgres and Valkey, which it
always needs, every connection below is either off by default or only happens after an admin
sets it up. The web app and the livechat window load nothing from other sites: no fonts, CDNs,
analytics or avatar services, and their content security policy forbids it.

### Your own services

| Connection          | Goes to                                              | What it carries                                              | Off by                               |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------------------ | ------------------------------------ |
| Database and store  | `DATABASE_URL`, `DATABASE_REPLICA_URL`, `VALKEY_URL` | Everything                                                   | Always needed                        |
| File storage        | `S3_ENDPOINT` when `STORAGE_DRIVER=s3`               | Uploaded files, recordings, exports                          | `STORAGE_DRIVER=local` (the default) |
| Mail                | `SMTP_URL`, or **Administration → Email**            | Invitations, resets, notification mail with message excerpts | Leaving both empty                   |
| Calls               | `LIVEKIT_URL` / `LIVEKIT_API_URL`                    | Call set-up; recordings receive the storage credentials      | Leaving the LiveKit settings empty   |
| Search (Enterprise) | `OPENSEARCH_URL`                                     | Message text (never of encrypted rooms)                      | Leaving it empty: built-in search    |

### Connections an admin sets up

| Connection                                      | Goes to                                                                               | What it carries                                                                                                                                                                            | Where to switch it off                                    |
| ----------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Calls in another service                        | An extension such as BigBlueButton or Jitsi Meet, once turned on and chosen           | The name of the workspace, and the name and user id of everyone who joins; never the name of a room                                                                                        | Turning the extension off                                 |
| Phone calls                                     | The exchange in **Administration → Telephony**, through LiveKit SIP                   | The numbers and the sound of phone calls                                                                                                                                                   | Leaving telephony off                                     |
| Single sign-on (OIDC, OAuth 2.0, CAS)           | The provider's URLs                                                                   | Sign-in codes and tickets, the client secret, and requests for people's pictures when you filled in a picture claim                                                                        | **Administration → Single sign-on**                       |
| SAML metadata                                   | The metadata URL of a provider, when you read it and every day while Relay follows it | A plain request                                                                                                                                                                            | **Administration → Single sign-on**                       |
| LDAP                                            | The directory's URL                                                                   | The bind account, people's passwords at sign-in; a sync every hour, or as often as you set                                                                                                 | **Administration → Single sign-on**                       |
| Outgoing webhooks, slash commands, card buttons | The URL set per integration                                                           | The event, signed; never direct messages. Customer conversations only when you choose their events: then also the name, email address and phone number of the customer and what they wrote | **Administration → Integrations**                         |
| Workflow webhook steps                          | The URL in the workflow                                                               | The run, the step and who completed it                                                                                                                                                     | Edit the workflow                                         |
| Extensions                                      | The hosts each extension declares                                                     | What the extension sends                                                                                                                                                                   | **Administration → Extensions** (all off by default)      |
| Livechat channels (Enterprise)                  | The WhatsApp, Messenger, Instagram, SMS or Telegram API you enter                     | What agents answer, campaigns, and links with which the service fetches their files for a day                                                                                              | Turn off or remove the channel                            |
| Livechat greetings                              | The URL of a greeting that asks another service                                       | The page, the language and, when your website vouched for them, the customer's id; signed                                                                                                  | **Customer conversations → Set-up → Proactive greetings** |
| Livechat email                                  | The IMAP mailbox of each inbox, every minute; its own SMTP server if set              | The login of each, and what agents answer                                                                                                                                                  | **Customer conversations → Set-up → Channels**            |
| Livechat routing service                        | The URL under **Set-up → Ask an outside service**                                     | Name, email address and first message of a customer who waits, and which agents are available; signed                                                                                      | Empty the URL                                             |
| AI assistant and translation                    | The model or translation server you enter                                             | The text people ask about (never of encrypted rooms)                                                                                                                                       | **Administration → AI assistant** (off by default)        |
| Live captions                                   | The speech-to-text server you enter                                                   | Seconds of call audio at a time                                                                                                                                                            | Leave its URL empty                                       |
| Connected workspaces (Enterprise)               | The other workspace                                                                   | The shared rooms, signed                                                                                                                                                                   | **Administration → Connected workspaces**                 |
| Audit stream (Enterprise)                       | Your syslog or HTTPS collector, every minute                                          | Audit events, including IP addresses                                                                                                                                                       | **Administration → Audit log**                            |
| Scheduled exports (Enterprise)                  | Your SFTP server, checked by its host key                                             | Message exports                                                                                                                                                                            | **Administration → Exports**                              |

### Connections that are on by default

| Connection            | Goes to                                                                       | What it carries                                                                                                      | How to switch it off                                             |
| --------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Link previews         | URLs people post, at most three per message                                   | A plain request for the page and its image                                                                           | **Administration → Messages and files → Show previews of links** |
| Update check          | relay.velarix.nl, when an admin opens the console, at most every six hours    | Nothing about your workspace                                                                                         | **Administration → General → Check for new Relay versions**      |
| Browser notifications | The push service of each person's browser (Google, Mozilla, Apple, Microsoft) | Encrypted; the sender, room and an excerpt, as **Administration → Messages and files → Notification content** allows | People decline notifications in their browser                    |

### Connections that need you to ask for them

| Connection                                  | Goes to                                                        | What it carries                                                                                     | When                                                                          |
| ------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Licence check-in                            | relay.velarix.nl (or `LICENSE_SERVER_URL`), every six hours    | The activation key, an installation id, the version and the number of members and guests            | Only while a subscription key is installed; offline keys never check in       |
| Extension catalogue                         | relay.velarix.nl (or `EXTENSION_CATALOGUE_URL`)                | A plain request                                                                                     | Only when an admin opens the catalogue or installs from it                    |
| Mobile push                                 | `PUSH_GATEWAY_URL`, which passes on to Apple and Google        | The device, the sender, room and excerpt as that same setting allows; never text of encrypted rooms | Only when `PUSH_GATEWAY_URL` is set                                           |
| Finding the public IP address for calls     | Public STUN servers (Google, Twilio), each time LiveKit starts | A request that shows this machine's public IP address                                               | Only when LiveKit runs with the Compose file and `LIVEKIT_NODE_IP` is not set |
| Finding the public IP address for telephony | Public STUN servers, each time LiveKit SIP starts              | A request that shows this machine's public IP address                                               | Only when LiveKit SIP runs with the Compose file and `SIP_ADDRESS` is not set |

### Keeping requests away from your own network

Link previews, webhooks, slash commands, card buttons, workflow steps, extensions, connected
workspaces, browser notifications, livechat channels and inboxes, and the services that livechat asks about a greeting or
about who gets a customer refuse IP addresses on private and local networks
(`10.0.0.0/8`, `127.0.0.0/8`, `192.168.0.0/16`, link-local, cloud metadata and their IPv6
equivalents). Relay checks the IP address it actually connects to, after DNS and after every
redirect, so a public name pointing inside does not get through. To let integrations reach
your own servers, list their names under **Administration → General → Internal hosts integrations may call**;
link previews never reach private IP addresses. A livechat channel or inbox from before this rule was there keeps
reaching the server it had, until you enter another.

## Running without internet access

Relay works fully on a network without internet access:

1. Copy the images into your own registry: `relay`, `postgres`, `valkey`, `caddy`, and
   `livekit` for calls. With Helm, set the image repositories in your values. Calls need
   `LIVEKIT_NODE_IP` ([Without internet](calls.md#without-internet)).
2. Give Caddy a certificate of your own instead of one from Let's Encrypt, or put Relay behind
   your own reverse proxy ([Install](install.md#behind-a-reverse-proxy-you-already-run)).
3. Install an Enterprise licence as an **offline key** ([Licensing](licensing.md#offline-keys)).
4. Switch off **Show previews of links** and **Check for new Relay versions**, and leave `PUSH_GATEWAY_URL`
   empty. Browsers on the network then get no notifications while Relay is closed.
5. Install extensions from your own folder (`EXTENSIONS_DIR`) instead of the catalogue.

Mail, sign-in, storage, calls and search then use only your own servers.

## How data is protected

### Passwords and sign-in

- Passwords are stored as Argon2id hashes. They are 10 to 256 characters (the minimum is a setting),
  and common, sequential and personal passwords are refused. Stricter rules, and a lock after wrong
  attempts, are [yours to turn on](identity.md#passwords-and-locks).
- Sign-in attempts are limited per IP address and per account; see the `RATE_LIMIT_*` settings in
  [Install](install.md#settings-from-the-environment). Relay takes the client IP address from a
  proxy only on a private network (`TRUST_PROXY`), so the limits cannot be dodged by sending a
  made-up IP address.
- A passkey that checks the person, by a fingerprint, face or PIN, counts as two factors. Relay
  keeps its public key and nothing that somebody could sign in with.
- Relay asks again who somebody is
  [before an important change](identity.md#before-important-changes), so that an open screen or a
  stolen session is not enough for it. A sign-in in the app with a code from a browser is asked at
  its first important change, whatever you set.
- An account whose email address was never confirmed is
  [cleared](identity.md#accounts-nobody-confirmed) when its real owner comes.
- Two-factor sign-in, single sign-on and session limits are in [Identity](identity.md).

- [Passwords can be turned off](identity.md#sign-in-without-passwords) for everybody but guests or one
  emergency account. Each sign-in with that account is mailed to every owner.

### Who sees what

- Somebody without the permission **Find users and browse channels**, such as a guest, finds only
  people they share a room with, and sees only of them whether they are online.
- [Closed teams](admin-guide.md#closed-teams) and, with Enterprise,
  [access policies](admin-guide.md#access-policies) are checked in the server at every request and
  every event, and not only when somebody joins.
- Whoever may only look at Administration sees the URLs of services up to the host name.
- The audit log has every important change with who made it and from where. Of an access policy it
  keeps what it asked, how many people left and came, and each person who is always let in.

- An access policy can ask for a network, a confirmed device or an app. This too is checked at every
  request, and an open connection from the wrong place gets nothing of the room. For networks,
  `TRUST_PROXY` must name exactly your proxy. What an app says about itself can be made up.
- [File rules](admin-guide.md#file-rules) hold for everything that gives a file or its contents: the
  app, the API, search, summaries, AI agents, public links and connected workspaces. What is inside an
  archive is not looked at.

### Sessions and requests

- The session cookie is `HttpOnly`, `SameSite=Lax` and `Secure` when Relay runs on HTTPS. It
  lasts until the browser closes, or 30 days with "remember me"; admins can set an idle limit
  and a maximum age under **Administration → Registration and sessions**.
- Requests that change something must carry a header a foreign site cannot send, which stops
  cross-site request forgery. API tokens are separate from cookies.
- Session and API tokens are stored only as hashes.
- Every page is sent with a strict content security policy, `X-Frame-Options: DENY`,
  `nosniff`, a same-origin opener and resource policy, and HSTS for a year on HTTPS. The
  livechat window may be framed only by the sites you list.

### Secrets in the database

Mail and directory passwords, sign-in provider secrets, the key of Relay's SAML certificate,
two-factor seeds, webhook secrets, channel tokens, the licence key and other secrets are encrypted
with AES-256-GCM, under a key derived from `SECRET_KEY`. Keep `SECRET_KEY` apart from your backups:
a stolen backup without it does not reveal them, and a restore without it cannot read them.

### Files

- Uploads are limited in size (**Administration → Messages and files → Maximum upload size in MB**, 50 MB by default) and, if you choose, to
  a list of types. Images are decoded before they are accepted.
- Files open in the browser only for safe types such as images, video, audio and PDF;
  anything else downloads, under a policy that stops it from running in Relay's name.
- Relay does not scan files for viruses. If you need that, scan the storage bucket with your
  own tooling.

### End-to-end encrypted rooms

In an encrypted room, browsers encrypt messages (AES-256-GCM, keys exchanged with P-256) and
the server stores only ciphertext; it refuses plain text. Search, link previews, the
assistant, captions, extensions and connected workspaces never see those messages, and files
cannot be shared in them. The server still knows the room's name, its members and when
messages were sent.

### Customer conversations

Customers are strangers from the internet, so what the chat widget may do is kept small.

- **What a visitor can do.** The widget holds a token of its own, which Relay stores only as a hash. It opens that
  visitor's own chats and nothing else: no list of people, no room, no other customer. They read answers, never an
  internal note, a thread or who is away. In a call they get a pass for that one call.
- **Where the token is.** In the storage of the widget in that browser, apart from your website's. A link that opens the
  chat in a window of its own works once, for five minutes. A link to a file works for about an hour.
- **Who somebody says they are** proves nothing. A typed name or email address changes nothing on a contact that is
  there and opens none of its chats. Proof is a code by email, a token that your website signed with the
  **Identity secret**, or a channel that knows its users.
- **Limits.** New chats, messages, files, codes and wrong codes are limited per visitor, email address or IP address.
  A name or email address that is not known gets the same answer as one that is.
- **What customers send** can carry no HTML, script or style. Pictures in mail that stand on another server are not
  fetched. Files follow the rules for uploads.
- **Links in mail.** The link to unsubscribe is signed, says nothing about anybody, and does nothing until the button is
  pressed. A file that is too large for a mail goes as a link that works for seven days.
- **Services that call Relay** sign what they deliver, or carry a secret that Relay chose. Anything else is refused, and
  a message that comes twice is taken in once.
- **Consent.** Relay keeps when a customer agreed to be contacted and to which words. Records are added and never
  changed. Of somebody who unsubscribed and was deleted, a fingerprint stays, so that no campaign reaches them again.
- **Deleting.** A customer can delete their own data, and a manager a contact with everything there is of them, unless a
  legal hold keeps it. What has left Relay in mail, webhooks or another service is not called back
  ([what goes and what stays](livechat-customers.md#deleting-conversations-and-customers)).
- **Figures about agents.** How long each agent was available and how fast they answered is kept until you choose after how
  many months it is deleted. Only roles with **See customer service reports** see it, and every export is in the audit log
  ([what is kept of agents](livechat-reports.md#what-is-kept-of-agents)).

### Logs

Logs are JSON on standard output. Cookies, authorization headers and secrets in URLs
(webhook secrets, tokens and sign-in codes) are removed before writing. Without a mail server,
a development installation logs the mail it would send; a production one logs only that a
message could not be sent.

### Known limits

- The keys Relay uses to sign browser and mobile notifications are stored in the database
  unencrypted. They let someone send notifications as your workspace, not read anything.

## Reporting a problem

See [Support](support.md#security-problems).
