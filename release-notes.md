# Release notes

[Documentation](README.md) › Release notes

What is new in each version of Relay, newest first. Before you [upgrade](upgrade-guide.md), read the **Upgrade notes**
of the new version and of every version in between.

## 0.3.4

2 January 2027

**Security update: upgrade soon.** It closes the faults below, which are in earlier versions too. The
[upgrade guide](upgrade-guide.md#accounts-since-034) says which accounts to look at afterwards.

**Security**

- After a new password by mail for an email address that nobody had confirmed, only that password signs in by itself.
  A mail says what else changed on the account.
- When an account goes to the person whose email address it has, access tokens end at the same moment as sessions.
- Directory sync no longer keeps what somebody else left on an account that once had a password.
- While somebody still has to choose another password, set up a second step or accept the terms, notifications and
  emails tell them only that messages wait.
- A room or team with messages under a legal hold can no longer be deleted.
- A flagged message stays hidden in quotes, notifications and summaries too.
- A room's own retention period still counts after a licence ends.
- Warnings in the server log no longer contain text of messages.

**Upgrade notes**

- **Has your licence ended, and does a room have its own retention period?** It counts again: older messages there are
  deleted for good within an hour. To keep them, follow [these steps](upgrade-guide.md#retention-periods-since-034)
  before you upgrade.

## 0.3.3

1 January 2027

**Security update: upgrade soon.** It closes the faults below, which are in earlier versions too, and brings nothing
new.

**Security**

- The link that Relay shows when you invite an email address no longer proves whose address it is. Only the link in the
  mail does.
- A new password by mail no longer confirms an email address while a passkey, an authenticator app or an outside
  sign-in from before is on the account.
- A new token for a bot takes the bot out of rooms that whoever makes the token cannot read. Direct messages and customer
  conversations stay.
- A sign-in provider with plain OAuth 2.0 can no longer send Relay on to another server.
- Link previews, and everything else Relay fetches from other servers, end after a fixed time.
- One faulty event from a connected workspace can no longer stop Relay.

**Fixed**

- Behind a Cloudflare Tunnel, signing out, adding a passkey, joining a channel and deleting a message failed. They work
  there now, without a setting in your proxy.
- When you go from one call to another, the new one no longer ends now and then.

**Upgrade notes**

- Open invitations keep working. Who uses one from before may have to confirm their email address.
- Type the final token and user info URLs of a provider with plain OAuth 2.0.
- Let somebody who is in the rooms of a bot make its new token, or add the bot to them again. Where an access policy
  applies, put it under **Always let in** first.
- Somebody with an unconfirmed email address who chooses a new password by mail turns notifications in the browser on
  again.

More about [these changes](upgrade-guide.md#accounts-and-bots-since-033) in the upgrade guide.

## 0.3.2

1 January 2027

**Security update: upgrade soon, above all when Relay can be reached from the internet.** It closes the faults below
and brings nothing else.

**Security**

- A cache or CDN in front of Relay no longer keeps exports of contacts, conversations and reports. It could give them
  to people who are not signed in.
- People without an account can no longer stop Relay with large requests, or with live connections that use up its
  memory.
- Messages, mails, pictures and SAML answers that are made to be slow no longer keep Relay busy.
- Limits on tries, such as at signing in, also hold for people who change their IPv6 address each time.
- The announcement of the workspace can only be read after signing in.

**Upgrade notes**

- Empty the cache of a CDN such as Cloudflare for the address of Relay after you upgrade.
- Scripts that send more than 128 KB without an account are refused.
- Photos above 52 million pixels keep their size and get no small version.

More about [these limits](upgrade-guide.md#limits-since-032) in the upgrade guide.

## 0.3.1

28 December 2026

Only the people of a private room can now let others in, and SAML is easier to set up.

**New**

- Ready settings for [SAML](identity.md#saml-20) with Microsoft Entra ID, Okta, Google Workspace, Keycloak and AD FS,
  made from their documentation.
- A [passkey](user-guide.md#passkeys) that was only a second step can now replace your password.
- Rooms show who made somebody an owner or moderator.

**Improved**

- Only owners, and moderators chosen by an owner, can add people to a [private room](admin-guide.md#private-rooms).
  Administrators and access policies no longer can.
- Only an owner or moderator of a private room can set up a webhook there, or let in an AI agent or extension.
- When you make a channel private, Relay first shows who its other owners and moderators are.
- The last owner of a room chooses a new one before leaving.
- For SAML, the **Try it** button also shows what your provider does not send, such as an email address or groups.

**Fixed**

- SAML sign-in works when the provider signs only the response or only the assertion, and in two tabs at once.
- People in too many groups for Entra ID to send no longer lose their groups, roles and rooms.
- SCIM group names can have up to 256 characters.

**Security**

- A SAML sign-in counts only in the browser that started it.
- When you move people to a provider that sends an email address as username, it must be the address of their account.
- A new token for a bot takes it out of private rooms you are not in.

**Upgrade notes**

- Give private rooms without an owner a new one under **Administration → Rooms**.
- Links and guest invitations to a private room stop working if the person who made them may not add people there. Ask
  an owner for new ones.
- Scripts that use the bot token of a webhook, an AI agent or an extension stop working. Make a separate bot for them.
  Incoming webhooks keep working.
- An outgoing webhook of a private room stops when the person who made it has left. An owner or moderator can make a new
  one.
- SAML providers that send a new NameID at every sign-in can no longer create accounts.
- Set up a mail server if people sign in only with Google. They can be asked for a code by email.

More about [private rooms](upgrade-guide.md#private-rooms-since-031) and
[signing in](upgrade-guide.md#signing-in-since-031) in the upgrade guide.

## 0.3.0

27 December 2026

**Security update: if you run 0.2.0, upgrade today.** Strangers could sign in to accounts that have no password in
Relay, such as those of bots and of people who use a sign-in provider. After the upgrade,
[check whether somebody did](upgrade-guide.md#check-for-strangers-after-the-upgrade).

This version also brings passkeys, access policies, phone calls, themes and many new tools for customer service.

**Signing in**

- **[Passkeys](user-guide.md#passkeys):** sign in with your fingerprint, face, PIN or a security key.
- **[Ready settings](identity.md#ready-settings)** for twelve sign-in providers, such as Microsoft Entra ID, Google
  Workspace and Okta. You can try them before you turn them on.
- **SAML and CAS:** set up SAML from your provider's metadata, or connect a CAS server.
- **Password rules** and a lock after wrong passwords. Both are off until you turn them on.
- **[Sign-in without passwords](identity.md#sign-in-without-passwords):** move people to a provider, then turn passwords
  off.
- **[Confirmation](user-guide.md#confirm-that-it-is-you):** Relay asks you to confirm that it is you before an important
  change.

**Rooms and access**

- **[Access policies](admin-guide.md#access-policies)** (Enterprise): decide who can open a room by group, profile
  field, network, device or app.
- **[Closed teams](admin-guide.md#closed-teams):** only members find and read the rooms of the team.
- **[File rules](admin-guide.md#file-rules):** choose which kinds of files people can send and open.
- **[Four administrator roles](admin-guide.md#roles):** for users, for rooms, for integrations, and one that can only
  view.

**Calls and meetings**

- **[Phone calls](telephony.md)** (Enterprise): connect your telephone exchange or SIP provider, with hold, transfer and
  a phone book.
- **Meetings** can repeat and send invitations by email.
- **[Recordings](calls.md#recording)** (Enterprise) ask everyone in the call first.
- **[BigBlueButton and Jitsi Meet](calls.md#calls-in-another-meeting-service)** can host your calls.
- **[Connection test](calls.md#test-a-connection)** under **Settings → Devices**, for when a call does not work.

**Customer conversations**

- **More channels:** several email inboxes, channels from extensions, and Messenger and Instagram (Enterprise).
- **[Chat widget](livechat.md):** your own texts, logo and style, questions before a chat, and greetings.
- **Calls** with customers on your website.
- **Working together:** bring in a colleague, transfer to another department, and pass on chats that nobody answers.
- **Contacts:** import, export, block and delete them.
- **Enterprise:** campaigns, translated answers, response targets, units with supervisors and more reports.

**Look**

- **[Themes](user-guide.md#theme-and-display):** light, dark, high contrast or your own.
- **[Your brand](operate.md#own-brand):** a sign-in picture and links of your own, and with Enterprise your own name and
  home page.

**Fixed**

- Imported users can now choose a password and sign in.
- Customer messages with `@all` or `@here` are no longer refused.
- A recording that is stopped right after it started no longer keeps running.
- Calls work on a network without internet.

**Security**

- Whoever manages users can no longer take over the account of an owner.
- Threads in a customer conversation are no longer sent to the customer.
- People without access to a room can no longer read its discussions.
- Files of deleted messages can no longer be opened.
- Extensions in the Relay image can no longer connect to servers they were not given access to.
- The mail server setting can no longer be used to start a program on the server.
- Starting a sign-in again no longer gives extra tries at a two-factor code.
- Logs no longer hold sign-in codes or tokens.

**Known limits**

- Passkeys, the ready settings, the new SAML settings, CAS, Messenger and Instagram were tested with simulated devices
  and services, not yet with the real ones.

**Upgrade notes**

- Upgrade at a quiet moment: a call can be cut off and a message refused. With more than one server, upgrade them all
  before you use new features.
- If you use your own proxy, it must pass on the host name. Otherwise new messages do not appear by themselves.
- Everybody has to confirm once that it is them. Scripts that change Administration need a personal access token.
- With Docker Compose, take the new `docker-compose.yml`, and open port 3478 (UDP) for calls.
- Ask for a new licence to use phone calls or the Enterprise part of your own brand. Older licences do not include them.
- Rooms that required attributes now have an access policy that asks the same. Check these policies, and which of your
  own roles can manage them.
- Some API answers and settings changed. See [your own scripts](upgrade-guide.md#your-own-scripts-since-030).

All steps are in the upgrade guide: [signing in and access](upgrade-guide.md#signing-in-and-access-since-030),
[calls](upgrade-guide.md#calls-since-030) and
[customer conversations](upgrade-guide.md#customer-conversations-since-030).

## 0.2.0

25 November 2026

The first public release, with a free Community edition.

**New**

- **Messaging:** channels, private rooms, direct messages, threads, teams, files, voice and video messages, and
  end-to-end encrypted rooms.
- **Calls and meetings** with screen sharing, host controls and links for guests.
- **Customer conversations:** a chat for your website, email, departments, contacts and reports.
- **Signing in:** single sign-on (OIDC, OAuth 2.0, SAML and LDAP) and two-factor sign-in.
- **Administration:** roles, guests, the audit log, data export, and import from CSV, Slack and Mattermost.
- **Integrations:** a REST API, bots, webhooks, slash commands and extensions.
- **Enterprise:** more features with a licence key ([Editions](editions.md)).
- **Hosting:** Docker Compose, a Helm chart, backups and monitoring.
- **Languages and apps:** English, Dutch, German, French and Spanish, and Relay Desktop for Windows.

## 0.1.0

23 November 2026

The first version, for early installations: messaging, notifications, search, roles and administration.
