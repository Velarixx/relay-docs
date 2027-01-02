# Security and data flows

[Documentation](README.md) › Security

How Lockroom protects the data stored in it, which connections it makes to the outside world and how to turn each one off,
and how to run it without internet access.

## What Lockroom connects to

Lockroom always needs Postgres and Valkey. The tables below list all other connections. Most are off until an admin sets
them up, and a few are [on by default](#connections-that-are-on-by-default). The web app and the livechat window do not
load anything from other sites: no fonts, CDNs, analytics or avatar services. Their content security policy forbids it.

### Your own services

| Connection          | Goes to                                                                    | What it carries                                                                                                                                                                                                   | Off by                                           |
| ------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Database and store  | `DATABASE_URL`, `DATABASE_REPLICA_URL`, `VALKEY_URL`                       | Everything                                                                                                                                                                                                        | Always needed                                    |
| File storage        | `S3_ENDPOINT` when `STORAGE_DRIVER=s3`                                     | Uploaded files, recordings, exports                                                                                                                                                                               | `STORAGE_DRIVER=local` (the default)             |
| Mail                | `SMTP_URL`, or **Administration → Email**                                  | Invitations, resets, and emails about unread messages with the sender, room and an excerpt, as **Administration → Messages and files → Notification content** allows. Each user's own mail provider gets them too | Leaving both empty                               |
| Microsoft 365 mail  | `login.microsoftonline.com`, `outlook.office365.com`, `smtp.office365.com` | The client ID and secret to get a token, the token, and the mail that is sent and read                                                                                                                            | Not [connecting Microsoft 365](microsoft-365.md) |
| Calls               | `LIVEKIT_URL` / `LIVEKIT_API_URL`                                          | Call set-up; recordings receive the storage credentials                                                                                                                                                           | Leaving the LiveKit settings empty               |
| Virus scanner       | **Administration → File rules**                                            | Every new file, over a connection that is not encrypted                                                                                                                                                           | Leaving the server address empty (the default)   |
| Search (Enterprise) | `OPENSEARCH_URL`                                                           | Message text (never of encrypted rooms)                                                                                                                                                                           | Leaving it empty: built-in search                |

### Connections an admin sets up

| Connection                                      | Goes to                                                                                  | What it carries                                                                                                                                                                            | Where to switch it off                                    |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------- |
| Calls in another service                        | An extension such as BigBlueButton or Jitsi Meet, once turned on and chosen              | The name of the workspace, and the name and user id of everyone who joins; never the name of a room                                                                                        | Turning the extension off                                 |
| Phone calls                                     | The exchange in **Administration → Telephony**, through LiveKit SIP                      | The numbers and the audio of phone calls                                                                                                                                                   | Leaving telephony off                                     |
| Single sign-on (OIDC, OAuth 2.0, CAS)           | The provider's URLs                                                                      | Sign-in codes and tickets, the client secret, and requests for people's pictures when you filled in a picture claim                                                                        | **Administration → Single sign-on**                       |
| SAML metadata                                   | The metadata URL of a provider, when you read it and every day while Lockroom follows it | A plain request                                                                                                                                                                            | **Administration → Single sign-on**                       |
| Pinned keys (Enterprise)                        | Lockroom's own server address, every day while keys are set                              | Nothing. Lockroom only reads the certificate                                                                                                                                               | Empty the list under **Administration → Device policy**   |
| LDAP                                            | The directory's URL                                                                      | The bind account, people's passwords at sign-in; a sync every hour, or as often as you set                                                                                                 | **Administration → Single sign-on**                       |
| Outside policy service (Enterprise)             | The URL under **Administration → Access policies**                                       | The ID of a user, the name of the policy, and the groups and profile fields you tick; signed                                                                                               | Turn off the policies that ask it, then empty the URL     |
| Outgoing webhooks, slash commands, card buttons | The URL set per integration                                                              | The event, signed; never direct messages. Customer conversations only when you choose their events: then also the name, email address and phone number of the customer and what they wrote | **Administration → Integrations**                         |
| Workflow webhook steps                          | The URL in the workflow                                                                  | The run, the step and who completed it                                                                                                                                                     | Edit the workflow                                         |
| Extensions                                      | The hosts each extension declares                                                        | What the extension sends                                                                                                                                                                   | **Administration → Extensions** (all off by default)      |
| Livechat channels (Enterprise)                  | The WhatsApp, Messenger, Instagram, SMS or Telegram API you enter                        | Answers from agents, campaigns, and links that the service can use for a day to download their files                                                                                       | Turn off or remove the channel                            |
| Livechat greetings                              | The URL of a greeting that asks another service                                          | The page, the language and, if your website identified them, the customer's id; signed                                                                                                     | **Customer conversations → Set-up → Proactive greetings** |
| Livechat email                                  | The IMAP mailbox of each inbox, every minute; its own SMTP server if set                 | The login of each, and the answers from agents                                                                                                                                             | **Customer conversations → Set-up → Channels**            |
| Livechat routing service                        | The URL under **Set-up → Ask an outside service**                                        | Name, email address and first message of a waiting customer, and which agents are available; signed                                                                                        | Empty the URL                                             |
| AI assistant and translation                    | The model or translation server you enter                                                | The text people ask about (never of encrypted rooms)                                                                                                                                       | **Administration → AI assistant** (off by default)        |
| Live captions                                   | The speech-to-text server you enter                                                      | Seconds of call audio at a time                                                                                                                                                            | Leave its URL empty                                       |
| Connected workspaces (Enterprise)               | The other workspace                                                                      | The shared rooms, signed                                                                                                                                                                   | **Administration → Connected workspaces**                 |
| Audit stream (Enterprise)                       | Your syslog or HTTPS collector, every minute                                             | Audit events, including IP addresses                                                                                                                                                       | **Administration → Audit log**                            |
| Scheduled exports (Enterprise)                  | Your SFTP server, checked by its host key                                                | Message exports                                                                                                                                                                            | **Administration → Exports**                              |

### Connections that are on by default

| Connection            | Goes to                                                                       | What it carries                                                                                                      | How to switch it off                                             |
| --------------------- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Link previews         | URLs people post, at most three per message                                   | A plain request for the page and its image                                                                           | **Administration → Messages and files → Show previews of links** |
| Update check          | lockroom.nl, when an admin opens the console, at most every six hours         | Nothing about your workspace                                                                                         | **Administration → General → Check for new Lockroom versions**   |
| Browser notifications | The push service of each person's browser (Google, Mozilla, Apple, Microsoft) | Encrypted; the sender, room and an excerpt, as **Administration → Messages and files → Notification content** allows | People decline notifications in their browser                    |

### Connections that need you to ask for them

| Connection                                  | Goes to                                                             | What it carries                                                                                     | When                                                                          |
| ------------------------------------------- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Licence check-in                            | lockroom.nl (or `LICENSE_SERVER_URL`), every six hours              | The activation key, an installation id, the version and the number of members and guests            | Only while a subscription key is installed; offline keys never check in       |
| Extension catalogue                         | lockroom.nl (or `EXTENSION_CATALOGUE_URL`)                          | A plain request                                                                                     | Only when an admin opens the catalogue or installs from it                    |
| Mobile push                                 | `PUSH_GATEWAY_URL`, which passes on to Apple (iPhone and iPad only) | The device, the sender, room and excerpt as that same setting allows; never text of encrypted rooms | Only when `PUSH_GATEWAY_URL` is set                                           |
| Finding the public IP address for calls     | Public STUN servers (Google, Twilio), each time LiveKit starts      | A request that shows this machine's public IP address                                               | Only when LiveKit runs with the Compose file and `LIVEKIT_NODE_IP` is not set |
| Finding the public IP address for telephony | Public STUN servers, each time LiveKit SIP starts                   | A request that shows this machine's public IP address                                               | Only when LiveKit SIP runs with the Compose file and `SIP_ADDRESS` is not set |

### Keeping requests away from your own network

Link previews, webhooks, slash commands, card buttons, workflow steps, extensions, connected workspaces, browser
notifications, livechat channels and inboxes, the services that livechat asks about a greeting or about who gets a
customer, and the outside policy service refuse IP addresses on private and local networks (`10.0.0.0/8`, `127.0.0.0/8`,
`192.168.0.0/16`, link-local, cloud metadata and their IPv6 equivalents). Lockroom checks the IP address it actually
connects to, after DNS and after every redirect, so a public name that points to your internal network does not get
through. To let integrations reach your own servers, list their names under **Administration → General → Internal hosts
integrations may call**. Link previews never reach private IP addresses. A livechat channel or inbox from before this
rule can still reach its server, until you enter another one.

## Running without internet access

Lockroom works fully on a network without internet access:

1. Copy the images into your own registry: `relay`, `postgres`, `valkey`, `caddy`, and
   `livekit` for calls. With Helm, set the image repositories in your values. Calls need
   `LIVEKIT_NODE_IP` ([Without internet](calls.md#without-internet)).
2. Give Caddy your own certificate instead of one from Let's Encrypt, or put Lockroom behind your own reverse proxy
   ([Install](install.md#behind-a-reverse-proxy-you-already-run)). Every device must [trust
   it](closed-networks.md#certificates).
3. Install an Enterprise licence as an **offline key** ([Licensing](licensing.md#offline-keys)).
4. Turn off **Show previews of links** and **Check for new Lockroom versions**, and leave `PUSH_GATEWAY_URL` empty.
   [Networks without internet](closed-networks.md) explains how users then get notifications on each kind of device.
5. Install extensions from your own folder (`EXTENSIONS_DIR`) instead of the catalogue.

Mail, sign-in, storage, calls and search then only use your own servers.

## How data is protected

### Passwords and sign-in

- Passwords are stored as Argon2id hashes. They are 10 to 256 characters (the minimum is a setting), and common,
  sequential and personal passwords are refused. You can [turn on](identity.md#passwords-and-locks) stricter rules and a
  lock after wrong attempts.
- Sign-in attempts are limited per IP address and per account; see the `RATE_LIMIT_*` settings in
  [Install](install.md#settings-from-the-environment). Lockroom takes the client IP address from a proxy only on a private
  network (`TRUST_PROXY`), so nobody can avoid the limits by sending a made-up IP address.
- A passkey that checks who the person is, with a fingerprint, face or PIN, counts as two factors. Lockroom only stores its
  public key, and nothing that somebody could sign in with.
- Lockroom asks people to confirm who they are [before an important change](identity.md#before-important-changes), so an
  open screen or a stolen session is not enough. After a sign-in in the app with a code from a browser, Lockroom always
  asks this at the first important change, whatever you set.
- An account whose email address was never confirmed is [cleared](identity.md#accounts-nobody-confirmed) when the real
  owner of the email address signs in.
- Two-factor sign-in, single sign-on and session limits are in [Identity](identity.md).

- [You can turn passwords off](identity.md#sign-in-without-passwords) for everybody except guests or one emergency
  account. Every owner gets an email each time somebody signs in with that account.

### Who sees what

- People without the permission **Find users and browse channels**, such as guests, can only find people they share a
  room with, and only see whether those people are online.
- [Closed teams](admin-guide.md#closed-teams) and, with Enterprise, [access policies](admin-guide.md#access-policies)
  are checked on the server at every request and every event, and not only when somebody joins.
- People who may only view Administration see the URLs of services up to the host name.
- The audit log records every important change, who made it and from where. For an access policy it records the
  conditions, how many people left and joined, and each person who is always let in.

- An access policy can ask for a network, a confirmed device or an app. Lockroom also checks this at every request, and an
  open connection from the wrong place does not get anything from the room. For networks, Lockroom must know [which proxy
  is yours](install.md#behind-a-reverse-proxy-you-already-run). Somebody can fake what an app says about itself.
- An [outside policy service](admin-guide.md#outside-policy-service) can only limit what a policy allows. If it does not
  answer, nobody new can read a room, and an earlier approval expires after the time you chose.
- A [permission scheme](admin-guide.md#permission-schemes) never lets somebody add people to a private room, whatever it
  says.
- [File rules](admin-guide.md#file-rules) apply to everything that gives access to a file or its contents: the app, the
  API, search, summaries, AI agents, public links and connected workspaces. Lockroom does not check what is inside an
  archive.

### Other applications and other websites

This section explains what each of these protects, and what it does not. [Sign in with Lockroom](sign-in-with-lockroom.md) and
[API access](admin-guide.md#api-access) explain how to set them up.

- **An application that users sign in to with Lockroom** only learns who somebody is. Its tokens do not give access to
  rooms, messages or the API. Lockroom only stores codes and tokens as hashes, and only sends users back to URLs that an
  administrator registered. Lockroom cannot control what the application does with a name or an email address.
- **Its access ends** when the user removes it, changes the password, is signed out everywhere or is deactivated, and
  for everybody when you turn it off. The application's own session continues. See [what ends the
  access](sign-in-with-lockroom.md#what-ends-the-access).
- **A portal that signs users in to a Lockroom in a frame** has a secret with which it can act as any user, except
  administrators and people who may read what others wrote. Treat that secret as the most sensitive one you give out.
  Such a session does not give access to administration or the account settings, and lasts 12 hours at most. See [what
  the secret can do](sign-in-with-lockroom.md#what-the-secret-can-do).
- **A website that may show Lockroom in a frame** can put something over it and trick users into clicking. Only list your
  own websites. Signing in, everything that asks for a password, the permission question of an application, and
  Administration never open in a frame.
- **A website that may call the API** never acts as the user who is signed in to Lockroom, because it needs an access
  token. If you put a token in the page, everybody who can open the page can read it.

### Client certificates

With [client certificates](identity.md#client-certificates-enterprise), Lockroom trusts the proxy when it says that
somebody has the key of a certificate.

- **The secret of the proxy is what makes this safe.** Anyone who has it and can reach Lockroom can sign in as anybody
  whose certificate they have, and certificates are not secret. Lockroom only stores a hash. Make a new secret if it may
  have leaked.
- **Every proxy in front of Lockroom must remove the headers `Client-Cert` and `Relay-Proxy-Secret`** that a browser sends,
  everywhere except where it sets them itself. Lockroom shows the lines for this. Make sure that nobody can reach Lockroom's
  own port without the proxy.
- **A withdrawn card** is only refused if the proxy checks a list. Without a list, deactivate the account.

### What pinned keys cover

With [Keys of the server](device-policy.md#keys-of-the-server) (Enterprise), the mobile app refuses a false certificate
for your server, even if it comes from an authority that the phone trusts. The keys protect the connection from the
mobile app to Lockroom, and [nothing else](device-policy.md#what-the-keys-do-not-cover).

### What a wipe cannot reach

A wipe asks the device to delete its own data. A device that stays offline does not do this, but it does not get
anything new, because its session ends at once. If a device was stolen, also change the password. [What a wipe does and
does not reach](device-policy.md#what-a-wipe-does-and-does-not-reach) lists what always stays on a device.

### Sessions and requests

- The session cookie is `HttpOnly`, `SameSite=Lax` and `Secure` when Lockroom runs on HTTPS. It
  lasts until the browser closes, or 30 days with "remember me"; admins can set an idle limit
  and a maximum age under **Administration → Registration and sessions**.
- Requests that change something must have a header that another site cannot send, which stops cross-site request
  forgery. API tokens are separate from cookies.
- Lockroom only stores session and API tokens as hashes.
- Lockroom sends every page with a strict content security policy, `X-Frame-Options: DENY`, `nosniff`, a same-origin opener
  and resource policy, and HSTS for a year on HTTPS. No website can show Lockroom in a frame until you list it under
  **Administration → API access**; the policy then names the listed ones instead of `X-Frame-Options`. The livechat
  window has a separate list.

### Secrets in the database

Mail and directory passwords, sign-in provider secrets, the key of Lockroom's SAML certificate, the key that signs for
[other applications](sign-in-with-lockroom.md), two-factor seeds, webhook secrets, channel tokens, the licence key and
other secrets are encrypted with AES-256-GCM, under a key derived from `SECRET_KEY`. Do not keep `SECRET_KEY` with your
backups. Without it, a stolen backup does not reveal these secrets, and a restore cannot read them.

### Files

- Uploads are limited in size (**Administration → Messages and files → Maximum upload size in MB**, 50 MB by default) and, if you choose, to
  a list of types. Images are decoded before they are accepted.
- Only safe types such as images, video, audio and PDF open in the browser. Other files are downloaded, under a policy
  that stops them from running as part of Lockroom.
- Lockroom does not have its own virus scanner. If you connect [yours](#virus-scanning), Lockroom sends new files to it.

### Virus scanning

Lockroom works with ClamAV, and with any other scanner that supports the clamd protocol. You run the scanner yourself, on
the same private network. Once you set it up, nobody can open a new file, and Lockroom does not use it in any way, until
the scanner has checked the whole file and found it clean. This applies everywhere: downloads, thumbnails, public links,
search, AI, exports, email and connected workspaces. Older files stay available until you ask for a check.

Set these in `clamd.conf`. **Without the first two, ClamAV can report a file as clean that it did not check
completely**:

| Setting                          | Value                                               | Why                                                                                            |
| -------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `AlertExceedsMax`                | `yes`                                               | Otherwise ClamAV skips what exceeds its own limits and does not report it                      |
| `AlertEncrypted`                 | `yes`                                               | Otherwise an archive with a password counts as clean. With it, every such archive is held back |
| `StreamMaxLength`, `MaxFileSize` | At least **Largest file to check** in Lockroom      | A smaller limit refuses or skips larger files                                                  |
| `MaxScanSize`                    | Higher than `MaxFileSize`                           | Also counts what comes out of archives                                                         |
| `MaxThreads`                     | At least 10 for each Lockroom server, and some more | Each server sends up to 10 files at once, in addition to pictures and sounds                   |

In our test, ClamAV used about 1 GB of memory with its full list of signatures. It needs about twice that while it loads
a new list. Give it 3 to 4 GB, and let it update the list every day.

A scanner only finds what it knows. It never checks the text of end-to-end encrypted rooms, and people cannot send files
there. If you turn the scanner off, waiting files become available without a check. Files that are held back stay held
back.

### End-to-end encrypted rooms

In an encrypted room, browsers encrypt messages (AES-256-GCM, keys exchanged with P-256) and the server only stores
ciphertext. It refuses plain text. Search, link previews, the assistant, captions, extensions and connected workspaces
never see those messages, and people cannot share files in these rooms. The server still knows the room's name, its
members and when messages were sent.

### Customer conversations

Customers are strangers from the internet, so the chat widget can only do a few things.

- **What a visitor can do.** The widget has its own token, which Lockroom only stores as a hash. It gives access to that
  visitor's own chats and nothing else: no list of people, no rooms and no other customers. Visitors can read answers,
  but never internal notes, threads or who is away. In a call they only get access to that one call.
- **Where the token is.** In the storage of the widget in that browser, separate from your website's storage. A link
  that opens the chat in a separate window works once, for five minutes. A link to a file works for about an hour.
- **Who somebody says they are** is not proof. If somebody types a name or email address, this does not change an
  existing contact or give access to its chats. Lockroom accepts a code by email, a token that your website signed with the
  **Identity secret**, or a channel that knows its users as proof.
- **Limits.** New chats, messages, files, codes and wrong codes are limited per visitor, email address or IP address.
  Somebody who types an unknown name or email address gets the same answer as for a known one.
- **What customers send** cannot contain HTML, scripts or styles. Lockroom does not load pictures in mail from other
  servers. The rules for uploads apply to files.
- **Links in mail.** The link to unsubscribe is signed, does not say anything about a person, and does nothing until
  somebody clicks the button. A file that is too large for a mail is sent as a link that works for seven days.
- **Services that call Lockroom** sign what they deliver, or include a secret that Lockroom chose. Lockroom refuses everything
  else, and takes in a message once if it comes twice.
- **Consent.** Lockroom records when a customer agreed to be contacted and to which text. Records are added and never
  changed. If somebody unsubscribed and was deleted, Lockroom keeps a fingerprint, so that they do not get campaigns again.
- **Deleting.** Customers can delete their own data, and a manager can delete a contact with all its data, unless there
  is a legal hold. Lockroom cannot delete what has already left it in mail, webhooks or another service ([what goes and
  what stays](livechat-customers.md#deleting-conversations-and-customers)).
- **Figures about agents.** Lockroom keeps how long each agent was available and how fast they answered until you choose
  after how many months to delete this. Only roles with **See customer service reports** can see it, and every export is
  in the audit log ([what is kept of agents](livechat-reports.md#what-is-kept-of-agents)).

### Logs

Logs are JSON on standard output. Cookies, authorization headers and secrets in URLs (webhook secrets, tokens and
sign-in codes) are removed before Lockroom writes the log. Without a mail server, a development installation logs the mail
it would send. A production installation only logs that a message could not be sent.

### Known limits

- The keys Lockroom uses to sign browser and mobile notifications are stored in the database unencrypted. With these keys,
  someone could send notifications as your workspace, but not read anything.

## Reporting a problem

See [Support](support.md#security-problems).
