# Release notes

[Documentation](README.md) › Release notes

What is new in each version of Lockroom, newest first. Before you [upgrade](upgrade-guide.md), read the **Upgrade notes**
of the new version and of every version in between.

## 0.4.0

2 January 2027

A new look, Lockroom as sign-in for your other applications, and more control over access, devices and guests.

**Relay is now called Lockroom.** It is the same product, and your data, settings and licence stay as they
are. The [upgrade guide](upgrade-guide.md#the-new-name-since-040) lists what you need to change.

**The app**

- **A new look** in the browser, the apps and the chat widget. The theme and accent colour you chose stay.
- **[Privacy](user-guide.md#privacy):** choose who may start a direct message with you, what others see of you, and from
  whom you hide your status.
- **[Recent sign-ins](user-guide.md#recent-sign-ins)** to your account, and an email when it is used on a new device.
- You can change your own email address.
- **[Lockroom Desktop for macOS](apps.md#on-a-mac)**, as a test version.
- **[Notifications without internet on Android](closed-networks.md#android-phones), as a preview:** the app connects to
  your server directly. It is not in an app store yet.
- **Voice call and Video call** are two buttons at the top of every conversation, on profiles, under **People** and in
  search.

**Guests**

- **[Guests from a room](user-guide.md#invite-a-guest):** owners and moderators can invite a guest by email or with a link.
- **[Easier sign-in for guests](admin-guide.md#guests):** with a link by email, or with the account of their own
  organisation. You choose which email domains guests may use.

**Administration**

- **[Choose how you sign in](identity.md#from-the-first-set-up)** when you set up a new server: with Microsoft, Google,
  GitHub, another provider or a password.
- **[One Microsoft button](identity.md#several-organisations-at-microsoft)** for people from several organisations. The
  sign-in page does not show which ones.
- **[Mail through Microsoft 365](microsoft-365.md)** without a password, for the mail of Lockroom and for customer inboxes.
- **[Direct messages and privacy](admin-guide.md#direct-messages-and-privacy):** decide who may message whom, and who
  sees full names, email addresses and "last here".
- **[Names and email addresses](admin-guide.md#names-and-email-addresses):** refuse usernames and email domains, and lock
  or change the name, username, email address and picture of users.
- **[Virus scanner](admin-guide.md#virus-scanner):** let your own scanner, such as ClamAV, check every new file.
- **[Access tokens](admin-guide.md#access-tokens):** see every token of users and bots, revoke some or all, and set how
  long a token may last. Users get an email a week before a token ends.
- **[API access](admin-guide.md#api-access):** limit the requests of a token, a user or an IP address, and choose which
  websites may call the API or show Lockroom in a frame.

**Other applications**

- **[Sign in with Lockroom](sign-in-with-lockroom.md):** let users sign in to your other applications with their Lockroom account,
  through OpenID Connect or OAuth 2.0.
- **[Lockroom in your portal](sign-in-with-lockroom.md#lockroom-in-your-own-portal):** show Lockroom inside your own portal or
  intranet, with users signed in automatically.

**Enterprise**

- **[All devices](device-policy.md#every-device):** see every device that is signed in, and sign out, wipe or approve a
  single one. An access policy can ask for an approved device.
- **[Outside policy service](admin-guide.md#outside-policy-service):** connect your own service through OpenID AuthZEN 1.0
  to help decide who may enter a room.
- **[Permission schemes](admin-guide.md#permission-schemes):** one set of rules for posting, replying and adding people,
  shared by many teams and rooms.
- **[Workspace marking](admin-guide.md#workspace-marking):** a line such as "Restricted" above every page, and in exports
  and email to users.
- **[Client certificates](identity.md#client-certificates-enterprise):** sign in with a certificate or a smart card.
- **[Mobile app rules](device-policy.md#rules-for-the-mobile-app):** block copying and pasting, and let the app connect
  only to a server with a key you pinned.

**Improved**

- Lockroom downloads a quarter of the data when it opens, because it loads only your language and the pages you visit.
- Rooms open faster, especially on phones and older computers.
- Searching messages is much faster in large workspaces.
- New messages take the server far less work in rooms with many people online.
- A server that nobody is using takes less processor time, and finished background jobs are removed from the database.
- **Notification content** now also decides what emails about unread messages say.
- Your phone is also notified when Lockroom is open on a computer that nobody is using.
- If notifications do not work because your browser does not trust the server's certificate, Lockroom says so and tells
  you what to do.
- If you cannot start a direct message with someone, Lockroom tells you why. It also shows who could not be added to a room.
- Screen readers now say which row a button belongs to.
- Administration shows when Lockroom cannot send or receive mail, and what you can do about it.
- Lockroom asks for confirmation before you delete something for good, such as a draft, a scheduled message or a shared link.
- When something is refused or does not load, Lockroom says why and keeps what you typed.
- Secrets, tokens, recovery codes and links now have a copy button.
- If you send too much in a short time, the app shows how long you have to wait and then sends the rest by itself.
- Signing out a device remotely also stops its notifications. A wipe also empties the mobile and desktop apps.
- You can accept an invitation with a sign-in provider, also in the mobile app.
- You can accept an invitation in a browser where someone else is signed in. Lockroom offers to sign them out first.
- Where new devices are confirmed by email (Enterprise), people without an email address who sign in through a provider
  can use their first device.
- The Android app saves files in the Downloads folder.
- With the app lock on, the mobile app hides conversations in the list of recent apps.

**Fixed**

- The server stopped responding when many people signed up at the same moment.
- Lockroom Desktop was treated as a web browser in device rules and access policies. It is now the desktop app.
- Data-loss rules missed forwarded messages, file names and text with hidden characters.
- Scheduled exports could leave messages out after a failure. They now catch up, and you can download all files of one.
- Very large rooms could not be exported, and the file of the audit log stopped at 10,000 entries.
- A flagged message could be edited while it was hidden, and flagged again right after a reviewer restored it.
- Reviewers could no longer decide about hidden messages after a licence ended.
- Earlier versions, previews and notifications of a deleted message are now deleted too.
- Read receipts counted people who joined the room after the message was sent.
- The overview in Administration always showed nobody as online.
- Mail programs that check links could unsubscribe people from emails. The link now opens a page with a button.
- Imports refused files over 100 MB, even if your workspace allows larger ones, and left files behind when they failed.
- The audit log could show a failed sign-in under the name of another user of the same browser.
- Choosing to stay on a page with unsaved changes ended your call.
- The profile card did not fit on the screen of a phone.
- The newest message of a room moved out of view when you opened a thread.
- The chat on a website could open too small.
- The last day of an out-of-office message moved back a day, and the lines between days in a room did not follow
  your time zone.
- Editing one workflow template could overwrite another.

**Known limits**

- The rules for the mobile app were tested in the iOS simulator and only partly on Android, not on real phones.
- The Android app is a preview. We tested it on an emulated phone with Android 16, not on real phones, and it has no
  download yet.
- Lockroom Desktop for macOS is a test version that Apple has not checked. We tested it on macOS 27 with Apple silicon,
  not on older versions or on a Mac with an Intel processor.
- An iPhone or iPad without internet gets no notifications while Lockroom is closed.
- Client certificates were tested with nginx and Caddy. Their configuration for Kubernetes was not tested in a cluster.
- The outside policy service was tested with a stand-in that follows OpenID AuthZEN 1.0, not with a real product.

**Upgrade notes**

- If your firewall only allows certain hosts, allow `lockroom.nl` before you upgrade
  ([the new name](upgrade-guide.md#the-new-name-since-040)).
- Upgrade every server before you use the new features. A server on an older version does not apply the new rules.
- Emails about new devices are on after the upgrade. Tell your users, or turn them off under **Administration →
  Registration and sessions**.
- If you allow only some kinds of device, or have access policies with **App is one of**, tick the desktop app
  [before you upgrade](upgrade-guide.md#before-the-upgrade-to-040). Otherwise Lockroom Desktop cannot sign in.
- People can now change their own email address. If you match people to a sign-in provider by email address, lock that field under
  **Administration → Registration and sessions**.
- If only administrators should invite guests, turn off **Rooms can invite guests** under **Administration →
  Registration and sessions**.
- The [chat widget](upgrade-guide.md#the-chat-widget-since-040) has new colours. Check that your logo and style sheet
  still fit.
- The sign-in page now shows your provider first, with the password behind **Sign in with a password**. You can
  [change that](identity.md#what-comes-first).
- If Lockroom sends mail through `smtp.office365.com` with a password, connect [Microsoft 365](microsoft-365.md) after the
  upgrade. Microsoft starts turning these passwords off at the end of January 2027.
- If you never chose an accent colour, buttons and links become almost black. To keep the old colour, set **Accent colour**
  under **Administration → General** to `#4f46e5`.
- If your reverse proxy passes only certain paths on to Lockroom, add `/oauth` and
  [the new pages](upgrade-guide.md#before-the-upgrade-to-040).

The [upgrade guide](upgrade-guide.md) has the steps, and what changed in the API.

## 0.3.4

2 January 2027

This release fixes the security faults below, which are in earlier versions too. The
[upgrade guide](upgrade-guide.md#accounts-since-034) says which accounts to look at afterwards.

**Security**

- If somebody chooses a new password by mail and the email address was never confirmed, only that password is enough to
  sign in. An email says what else changed on the account.
- When Relay gives an account to the real owner of its email address, its access tokens now end together with its
  sessions.
- If an account once had a password, directory sync no longer keeps what somebody else left on it.
- If somebody still has to choose another password, set up a second step or accept the terms, notifications and emails
  only say that there are new messages.
- A room or team with messages under a legal hold can no longer be deleted.
- A flagged message is now also hidden in quotes, notifications and summaries.
- A room's own retention period still applies after a licence ends.
- Warnings in the server log no longer contain the text of messages.

**Upgrade notes**

- **Has your licence ended, and does a room have its own retention period?** It applies again: older messages
  there are deleted for good within an hour. To keep them, follow [these steps](upgrade-guide.md#retention-periods-since-034) before you upgrade.

## 0.3.3

1 January 2027

This release fixes the security faults below, which are in earlier versions too, and brings nothing new.

**Security**

- When you invite somebody by email, the link that Relay shows you no longer confirms their email address. Only the link
  in the email does.
- Choosing a new password by mail no longer confirms the email address if the account already has a passkey, an
  authenticator app or an outside sign-in.
- If you make a new token for a bot, the bot leaves the rooms that you cannot read. It keeps its direct messages and
  customer conversations.
- A sign-in provider with plain OAuth 2.0 can no longer redirect Relay to another server.
- Link previews and other requests to other servers now stop after a fixed time.
- One faulty event from a connected workspace can no longer stop Relay.

**Fixed**

- Signing out, adding a passkey, joining a channel and deleting a message now work behind a Cloudflare Tunnel. You do
  not have to change your proxy.
- When you go from one call to another, the new call sometimes ended. This no longer happens.

**Upgrade notes**

- Open invitations keep working. People who use an older one may have to confirm their email address.
- For a provider with plain OAuth 2.0, fill in the final token and user info URLs, not ones that redirect.
- Let somebody who is in the bot's rooms make its new token, or add the bot to those rooms again. If a room has an
  access policy, first add the bot under **Always let in**.
- People with an unconfirmed email address who choose a new password by mail have to turn on notifications in the
  browser again.

More about [these changes](upgrade-guide.md#accounts-and-bots-since-033) in the upgrade guide.

## 0.3.2

1 January 2027

This release fixes the security faults below, and brings nothing else.

**Security**

- A cache or CDN in front of Relay no longer keeps exports of contacts, conversations and reports. It could give them
  to people who are not signed in.
- People without an account can no longer stop Relay with large requests or with live connections that use all its
  memory.
- Messages, emails, pictures and SAML answers that somebody made to slow Relay down no longer keep it busy.
- Limits on attempts, such as for signing in, now also apply to people who change their IPv6 address each time.
- People can only read the announcement of the workspace after they sign in.

**Upgrade notes**

- If you use a CDN such as Cloudflare, empty its cache for Relay's URL after you upgrade.
- Relay refuses scripts that send more than 128 KB without an account.
- Photos above 52 million pixels keep their size and do not get a small version.

More about [these limits](upgrade-guide.md#limits-since-032) in the upgrade guide.

## 0.3.1

28 December 2026

Only people in a private room can now let others in, and SAML is easier to set up.

**New**

- Ready settings for [SAML](identity.md#saml-20) with Microsoft Entra ID, Okta, Google Workspace, Keycloak and AD FS,
  based on their documentation.
- A [passkey](user-guide.md#passkeys) that was only a second step can now replace your password.
- Rooms now show who made somebody an owner or moderator.

**Improved**

- Only owners, and moderators chosen by an owner, can add people to a [private room](admin-guide.md#private-rooms).
  Administrators and access policies no longer can.
- Only an owner or moderator of a private room can set up a webhook there, or let in an AI agent or extension.
- When you make a channel private, Relay first shows who its other owners and moderators are.
- The last owner of a room has to choose a new owner before they leave.
- For SAML, the **Try it** button also shows what your provider does not send, such as an email address or groups.

**Fixed**

- SAML sign-in now works if the provider only signs the response or only the assertion, and in two tabs at once.
- People who are in more groups than Entra ID can send no longer lose their groups, roles and rooms.
- SCIM group names can now have up to 256 characters.

**Security**

- A SAML sign-in now only works in the browser that started it.
- If you move people to a provider that sends an email address as the username, it must be the email address of their
  account.
- If you make a new token for a bot, the bot leaves the private rooms you are not in.

**Upgrade notes**

- If a private room has no owner, choose one under **Administration → Rooms**.
- Links and guest invitations to a private room stop working if the person who made them may not add people to it. Ask
  an owner for new ones.
- Scripts that use the bot token of a webhook, an AI agent or an extension stop working. Make a separate bot for them.
  Incoming webhooks keep working.
- An outgoing webhook of a private room stops working if the person who made it has left the room. An owner or moderator
  can make a new one.
- SAML providers that send a new NameID at every sign-in can no longer create accounts.
- If people only sign in with Google, set up a mail server. Relay may ask them for a code by email.

More about [private rooms](upgrade-guide.md#private-rooms-since-031) and
[signing in](upgrade-guide.md#signing-in-since-031) in the upgrade guide.

## 0.3.0

27 December 2026

**Security, fixed in this release:** strangers could sign in to accounts that have no password in Relay, such as those
of bots and of people who use a sign-in provider. After the upgrade,
[check whether somebody did](upgrade-guide.md#check-for-strangers-after-the-upgrade).

This version also adds passkeys, access policies, phone calls, themes and many new tools for customer service.

**Signing in**

- **[Passkeys](user-guide.md#passkeys):** sign in with your fingerprint, face, PIN or a security key.
- **[Ready settings](identity.md#ready-settings)** for twelve sign-in providers, such as Microsoft Entra ID, Google
  Workspace and Okta. You can try them before you turn them on.
- **SAML and CAS:** set up SAML from your provider's metadata, or connect a CAS server.
- **Password rules** and a lock after too many wrong passwords. Both are off until you turn them on.
- **[Sign-in without passwords](identity.md#sign-in-without-passwords):** move people to a provider, then turn passwords
  off.
- **[Confirmation](user-guide.md#confirm-that-it-is-you):** Relay asks you to confirm that it is you before an important
  change.

**Rooms and access**

- **[Access policies](admin-guide.md#access-policies)** (Enterprise): decide who can open a room by group, profile
  field, network, device or app.
- **[Closed teams](admin-guide.md#closed-teams):** only members can find and read the rooms of the team.
- **[File rules](admin-guide.md#file-rules):** choose which kinds of files people can send and open.
- **[Four administrator roles](admin-guide.md#roles):** for users, for rooms, for integrations, and one that can only
  view.

**Calls and meetings**

- **[Phone calls](telephony.md)** (Enterprise): connect your telephone exchange or SIP provider, with hold, transfer and
  a phone book.
- **Meetings** can repeat and send invitations by email.
- **[Recordings](calls.md#recording)** (Enterprise) ask everyone in the call first.
- **[BigBlueButton and Jitsi Meet](calls.md#calls-in-another-meeting-service)** can host your calls.
- **[Connection test](calls.md#test-a-connection)** under **Settings → Devices**, if a call does not work.

**Customer conversations**

- **More channels:** several email inboxes, channels from extensions, and Messenger and Instagram (Enterprise).
- **[Chat widget](livechat.md):** your own texts, logo and style, questions before a chat, and greetings.
- **Calls** with customers on your website.
- **Working together:** bring in a colleague, transfer to another department, and pass on chats that nobody answers.
- **Contacts:** import, export, block and delete them.
- **Enterprise:** campaigns, translated answers, response targets, units with supervisors and more reports.

**Look**

- **[Themes](user-guide.md#theme-and-display):** light, dark, high contrast or your own.
- **[Your brand](operate.md#own-brand):** your own sign-in picture and links, and with Enterprise also your own name and
  home page.

**Fixed**

- Imported users can now choose a password and sign in.
- Relay no longer refuses customer messages with `@all` or `@here`.
- If you stop a recording right after it started, it no longer keeps running.
- Calls now work on a network without internet.

**Security**

- People who manage users can no longer take over the account of an owner.
- Relay no longer sends threads in a customer conversation to the customer.
- People without access to a room can no longer read its discussions.
- Nobody can open the files of deleted messages any more.
- Extensions in the Relay image can no longer connect to servers that you did not allow.
- Nobody can use the mail server setting any more to start a program on the server.
- People no longer get extra attempts for a two-factor code when they start signing in again.
- Logs no longer contain sign-in codes or tokens.

**Known limits**

- We tested passkeys, the ready settings, the new SAML settings, CAS, Messenger and Instagram with simulated devices and
  services, and not yet with real ones.

**Upgrade notes**

- Upgrade at a quiet moment, because a call can be cut off and a message can be refused. If you have more than one
  server, upgrade them all before you use new features.
- If you use your own proxy, it must pass on the host name. Otherwise new messages do not appear automatically.
- Everybody has to confirm once who they are. Scripts that change things in Administration need a personal access token.
- With Docker Compose, use the new `docker-compose.yml` and open port 3478 (UDP) for calls.
- To use phone calls or the Enterprise part of your own brand, ask for a new licence. Older licences do not include
  them.
- Rooms that required attributes now have an access policy with the same requirements. Check these policies, and which
  of your own roles can manage them.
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
