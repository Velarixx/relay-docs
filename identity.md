# Identity: single sign-on, LDAP and SCIM

[Documentation](README.md) › Identity

People can sign in to Relay with a password or a passkey, or through your organisation's identity
provider with OpenID Connect, OAuth 2.0, SAML 2.0, CAS or an LDAP directory. With Enterprise, your
identity provider can also create, update and deactivate accounts through SCIM, and its groups can
decide who is in which room.

| What                                                                                 | Edition    |
| ------------------------------------------------------------------------------------ | ---------- |
| Sign-in with OIDC, OAuth 2.0, SAML 2.0, CAS and LDAP, with role mapping and pictures | Community  |
| LDAP directory sync (accounts, roles, deactivation)                                  | Community  |
| Passkeys, rules for passwords, locks after wrong attempts                            | Community  |
| Profile fields filled at sign-in; two-factor per role; session limits                | Community  |
| SCIM 2.0 provisioning                                                                | Enterprise |
| Directory groups, and rooms and teams that follow them                               | Enterprise |
| [Access policies](admin-guide.md#access-policies)                                    | Enterprise |

## Adding a sign-in provider

Under **Administration → Single sign-on**, choose **Add provider** and pick its type. Every provider
has:

- **Identifier**: lower-case letters, digits and dashes, starting with a letter (2 to 32
  characters). It is part of the provider's URLs and cannot be changed later.
- **Button label**: what the sign-in page shows, such as "Sign in with Contoso".
- **Show on the sign-in page**: off hides the button, and nobody can sign in through the provider.
  Relay says how many people have no other way to sign in.
- **Only these email domains**: who may come in through this provider, such as `example.com`. Each
  domain is taken exactly as it is written, without the ones below it. Separate them with commas;
  empty accepts everyone the provider lets in.
- **Create an account at the first sign-in**: see
  [how people are matched to accounts](#how-people-are-matched-to-accounts).

The URLs to give your identity provider are shown on the same page:

| Type               | Give the identity provider                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------------------------------- |
| OIDC and OAuth 2.0 | Redirect URI: `https://<your Relay>/api/v1/auth/sso/callback`                                              |
| SAML 2.0           | Assertion Consumer Service: `https://<your Relay>/api/v1/auth/saml/acs` (HTTP-POST)                        |
| SAML 2.0           | Service provider metadata: `https://<your Relay>/api/v1/auth/saml/<identifier>/metadata`                   |
| CAS                | Service URL to allow: `https://<your Relay>/api/v1/auth/cas/<identifier>`, which `?state=` and more follow |

**Try it**, in the list of providers, opens the provider's sign-in page and shows what it sends: the
name, the email address, the groups, and which account the person would get. Nobody gets an
account or a role by it. It works in a browser and waits ten minutes for you. For a directory, see
[LDAP](#ldap).

### Ready settings

For OpenID Connect and OAuth 2.0, **Ready settings** fills in what is known of a provider. You add
what only you have, and the client ID and secret from the application that you register there.
These settings come from the documentation of the providers; they were not tried with an account at
each of them, so press **Try it** before you tell people.

| Provider           | What you fill in       | What to know                                                                                                                                                             |
| ------------------ | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Microsoft Entra ID | Tenant ID, not a name  | It does not say whether an email address was checked: see **This provider vouches for email addresses** below. Groups come as IDs, once you add them to the token there. |
| Google Workspace   | Your main domain       | Add the other domains of your email addresses under **Show all settings**. Personal Google accounts stay out. It has no groups.                                          |
| Okta               | Domain                 | Groups need a groups claim there.                                                                                                                                        |
| Auth0              | Domain                 |                                                                                                                                                                          |
| Keycloak           | Provider URL and realm | Groups need a mapper there.                                                                                                                                              |
| GitLab             | Provider URL           | For gitlab.com, fill in email domains, or anybody with an account there can join.                                                                                        |
| GitHub             | Nothing                | It uses OAuth 2.0: no groups, and nobody is linked by email address. Anybody with an account there can join.                                                             |
| authentik          | Provider URL           | Change its scope mapping for email, so that it says that an email address is confirmed.                                                                                  |
| Zitadel            | Provider URL           | It sends roles and no groups.                                                                                                                                            |
| OneLogin           | Provider URL           | Choose there that the client secret is sent by POST.                                                                                                                     |
| JumpCloud          | Provider URL           | Choose there that the client secret is sent by POST.                                                                                                                     |
| Amazon Cognito     | Provider URL           |                                                                                                                                                                          |

Where anybody can make an account at the provider, Relay asks for email domains, or for a tick at
**Anyone with a … account may join**.

### OpenID Connect

| Field                         | Default                                         | Meaning                                                        |
| ----------------------------- | ----------------------------------------------- | -------------------------------------------------------------- |
| Issuer URL                    | (required)                                      | The provider's issuer URL; Relay reads its discovery document. |
| Client ID, client secret      | (ID required)                                   | From the application you registered at the provider.           |
| Scopes                        | `openid email profile`                          | Add the scope that returns groups if you map roles from them.  |
| Unique ID claim               | `sub`                                           | What says who somebody is, and never changes for them.         |
| Username, email, name, groups | `preferred_username`, `email`, `name`, `groups` | The claims Relay reads; dotted paths reach nested claims.      |
| Picture claim                 | (empty)                                         | See [Pictures](#pictures).                                     |

Relay uses the authorization code flow with PKCE, a `state` and a `nonce`. Outside development,
only `https://` endpoints are accepted.

**This provider vouches for email addresses** is for a provider that does not say whether an
email address was checked. With it on, somebody who comes from there gets the account with the same
email address. Turn it on only when your organisation gives these email addresses out. One that the
provider itself calls unconfirmed still does not count.

### OAuth 2.0

For providers without OpenID Connect: the **authorization**, **token** and **userinfo** URLs,
the client ID and secret, and the scopes (none by default). Claims are read from the userinfo
answer, with the same claim settings as OIDC.

### SAML 2.0

Choose under **Set up** where the settings come from: **Metadata URL**, **Paste metadata** or **By
hand**. After **Read metadata** the fields are filled in, and nothing is saved until you save. A
provider on your own network has to be among the **Internal hosts integrations may call** first,
under **Administration → General**.

**Ready settings** fill in the names under which these providers send who somebody is. They follow what
the makers document. **Try it** shows what your provider really sends, before anybody uses it.

- **Microsoft Entra ID**: nothing to add for names and email addresses. Add the group claim, with
  **Groups assigned to the application**.
- **Okta** and **Google Workspace**: send the attributes `email`, `firstName`, `lastName` and `groups`.
  Relay recognises people by their name or email address there. Where those can change, choose an
  attribute that stays the same as **Unique ID attribute**, or somebody gets a second account.
- **Keycloak**: add the mappers for email, given name and surname, and a group list with `groups` as
  **Group attribute name** and **Full group path** off. Turn **Client signature required** off, or
  turn **Sign our requests** on in Relay. Keycloak sends an email address whether or not somebody
  checked it, so turn **This provider vouches for email addresses** on only when **Verify email** is on
  there.
- **AD FS**: add claim rules for Name ID, UPN, email address, given name, surname and groups.

| Field                                    | Default                                      | Meaning                                                       |
| ---------------------------------------- | -------------------------------------------- | ------------------------------------------------------------- |
| Identity provider sign-in URL            | (required)                                   | Where Relay sends people to sign in (the SSO URL).            |
| Identity provider signing certificate    | (required)                                   | One or more, below each other; answers must be signed by one. |
| Identity provider entity ID              | (optional)                                   | Checked against the assertion's issuer when given.            |
| Relay entity ID                          | the URL of its metadata                      | The audience your identity provider must use.                 |
| Unique ID attribute                      | (the NameID)                                 | Which attribute identifies the person; empty uses NameID.     |
| Username, email, name, groups attributes | `username`, `email`, `displayName`, `groups` | The attributes Relay reads.                                   |

The provider has to sign the assertion or the whole answer; Relay reads only what is signed. An answer
counts once, and only in the browser that asked for it. Whoever starts at the app page of the provider
is sent through an ordinary sign-in there. Providers from before 0.3.1 keep the entity ID they have.

- **Too many groups:** Entra leaves the groups out when somebody has more than 150 (200 with OpenID
  Connect). Relay then leaves their groups, roles, rooms and profile fields as they are, and says so at
  the provider. Let Entra send only the groups assigned to the application.
- **A NameID that changes at every sign-in** (transient) opens no new account. Let the provider send a
  lasting one, or fill in a **Unique ID attribute**.
- **This provider vouches for email addresses**, on by default, decides whether an email address from
  there opens the account that has it ([How people are matched](#how-people-are-matched-to-accounts)).

Once saved, the provider's metadata URL is shown under it in **Administration → Single sign-on**;
give that URL, or the file it serves, to your identity provider.

- **Keep following this URL**: Relay reads the metadata every day, and once more when a signature
  is not right, and takes over the certificates in it and nothing else. When it cannot be
  read, the certificates that are there stay in use; administrators get an email on the second day.
- **Sign our requests**: give the provider Relay's metadata again after turning this on.
- **Accept only encrypted answers**: turn this on after the provider encrypts, and not before.
  Old kinds of encryption (RSA 1.5 and Triple DES) are refused.
- **Sign-out URL**: signing out of Relay then also signs people out at the provider. It needs signed
  requests. A provider can end the session in Relay as well, at
  `https://<your Relay>/api/v1/auth/saml/<identifier>/logout`, with a message that is signed, names
  that URL as its destination and is at most five minutes old.
- **Relay's certificate** signs the requests and opens encrypted answers. To replace it, choose
  **New certificate**, give the provider Relay's metadata again, choose **Use the new certificate**,
  and some days later **Remove the old certificate**.

### CAS

For a CAS server that speaks version 2 or 3. Fill in the **URL of the CAS server** with the path it
runs under, such as `https://login.example.com/cas`, and allow the service URL above there. Version
2 often sends only a username.

- **The same username is the same user**: on, CAS opens the account with that username when the
  email address of that account was never confirmed, or is the one CAS sends. Turn it on only when
  the same administrators give out the usernames in Relay and in CAS. Everybody else, and an owner
  always, connects CAS under **Settings → Security**. That includes people whose account an
  administrator made or that was there before 0.3.0, when CAS sends no email address: their
  email address counts as confirmed.
- **Also sign out of CAS**: signing out of Relay ends the session at CAS too.
- **This provider vouches for email addresses** works as for [OpenID Connect](#openid-connect).

### LDAP

LDAP providers use the ordinary username and password form. Relay looks the person up with a
service account, then checks their password by binding as them.

| Field                                               | Default                                | Meaning                                                                                                             |
| --------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Directory URL                                       | (required)                             | `ldaps://dc.example.com` (TLS) or `ldap://` on a trusted network.                                                   |
| Bind DN and bind password                           | (anonymous)                            | The service account that searches the directory.                                                                    |
| Search base                                         | (required)                             | Where people are searched for, with everything below it.                                                            |
| User filter                                         | `(\|(uid={login})(mail={login}))`      | `{login}` is what the person typed, escaped.                                                                        |
| Unique ID, username, email, name, groups attributes | `uid`, `uid`, `mail`, `cn`, `memberOf` | For Active Directory, typically `objectGUID`, `sAMAccountName`, `mail`, `displayName`, `memberOf`.                  |
| Picture attribute                                   | (empty)                                | Such as `thumbnailPhoto`; see [Pictures](#pictures).                                                                |
| Attribute for the extension number                  | (empty)                                | For telephony (Enterprise), such as `ipPhone`; see [Telephony](telephony.md#extension-numbers-from-your-directory). |
| Minutes between syncs                               | 60                                     | 0 turns sync off; at most a week.                                                                                   |

**Try these settings**, in the same window, reads the directory without saving or changing anything.
It shows the first users it finds, whom a sync would deactivate, and with **Username to look up**
whom a username finds. It looks at 5,000 entries at most; with more it cannot say who would be
deactivated. Each trial is in the audit log.

**Directory sync** runs at that interval (and with **Sync now**). It creates accounts for new
people in the search base, updates names, email addresses, roles and profile fields, and
**deactivates and signs out** linked people the directory no longer returns. Owners are never
deactivated by a sync, and a search that returns nobody changes nothing.

When the directory cannot be reached, the sign-in page says so. Those attempts do not count as wrong
passwords.

### When many are missing

When a sync would deactivate more than 20 users and more than half of those connected, it
deactivates nobody and waits. The provider then says how many are missing, and who. Check the search
base and the user filter first. If the people have really left, choose **Deactivate them**. New
people and changes go on as usual meanwhile. When 20 or fewer are still missing at a later sync, the
wait ends and that sync deactivates them.

### Pictures

With a picture attribute or claim filled in, the picture of each person comes from there at sign-in
and sync, and takes the place of one they chose. They cannot change it in Relay. PNG, JPEG, WebP and
GIF work, up to 5 MB. Without it, people choose their own.

## How people are matched to accounts

At each sign-in through a provider:

1. Someone who signed in through this provider before gets the same account.
2. Otherwise, an existing account with the same email address is linked, when the provider vouches
   for the email address: always for LDAP, never for OAuth 2.0, and for SAML unless you turned that
   off. For OIDC the
   `email_verified` claim has to be true, or **This provider vouches for email addresses** on when
   there is no such claim; for CAS that switch has to be on. An owner is never linked this way.
3. Otherwise a new account is made, with the role `member`, when **Create an account at the first
   sign-in** is on (the default). New accounts join the default channels.

Without a match and with account creation off, the person sees that they have no account. When the
email address belongs to an account that is not linked, they are told to sign in to that account
first and connect the provider under **Settings → Security**. Deactivated accounts cannot sign in
this way either. A person's own two-factor sign-in still applies after the identity provider.

Somebody whose account waits for approval is let in when a provider that vouches for their
email address and creates accounts, or the directory, brings them.

### Accounts nobody confirmed

Somebody can sign up with the email address of a colleague and never follow the link that Relay
sends there. When a provider, the directory or SCIM later says whose email address it is, the
account becomes that person's alone. The password, two-factor authentication, passkeys, sessions,
access tokens and notifications that were on it stop, and so do connections with providers that do
not vouch for email addresses. The person gets an email about it.

With SCIM, a connection stays when only one provider is in use and the person is connected to it.
When that person never had a password either, they stay signed in and get no email. With more than
one, turn on **This provider vouches for email addresses** for your own provider before you start SCIM.
Without it, somebody whom that provider brought loses the connection when SCIM finds them. It comes
back at their next sign-in once the switch is on. **Administration → Single sign-on** warns when
this can happen.

An account that an administrator made, or somebody who followed a link that Relay sent, counts as
confirmed and keeps everything. So does an account from before version 0.3.0, except of somebody who
signed up without an invitation and never followed a link.

- **An invitation:** the link in the mail confirms the email address. The one that Relay shows to whoever
  invites opens the same invitation and does not.
- **Forgot password?** confirms it, unless the account has a passkey or an authenticator app. Remove
  those first, and add them again afterwards. After the new password such a passkey is only a second
  step, until its owner has signed in with both. Providers that do not vouch for email addresses are
  disconnected.

## Roles from groups

**Group to role mapping** has one `group = role` pair per line, for example
`engineering = developer`. At every sign-in and sync, mapped roles are added or removed to match the
person's groups. Roles given by hand are left alone, everyone keeps at least `member`, and the roles
owner, guest and bot cannot be given this way. An LDAP group matches by its full DN or by its first
value (`cn=engineers,ou=groups,dc=example,dc=com` or `engineers`).

## Profile fields from sign-in

Under **Administration → Profile fields**, **Fill from sign-in attribute** names the claim, SAML
attribute or LDAP attribute that fills a field, such as `department`. It is refilled at every
sign-in and sync, and people cannot change it themselves. A field that you fill in by hand can be
locked for them as well ([Profile fields](admin-guide.md#profile-fields)).

## Passwords and locks

Under **Administration → Registration and sessions**:

| Setting                     | Default | Meaning                                                                                       |
| --------------------------- | ------- | --------------------------------------------------------------------------------------------- |
| Minimum password length     | 10      | From 8 to 128.                                                                                |
| Kinds of character          | 0       | How many of small letters, capitals, digits and other characters a password has, from 0 to 4. |
| Earlier passwords refused   | 0       | How many of the last ones cannot be used again, up to 24.                                     |
| Days until a password ends  | 0       | Up to 1095; 0 is never.                                                                       |
| Wrong attempts until locked | 0       | 0 never locks; otherwise from 3 to 100.                                                       |
| Minutes that a lock lasts   | 15      | Up to 1440; 0 locks until an administrator unlocks.                                           |

- **The rules** hold for passwords that are chosen from then on. The days of older passwords count
  from the day you set them, so nobody is shut out at once. A long password that does not end is
  safer than a short one that does.
- **A lock** counts wrong passwords and codes that follow each other within 15 minutes. Browsers the
  person signed in with before are counted apart, so a stranger who guesses does not lock them out
  there. Whoever is signed in stays signed in, and a passkey or a provider still works. The person
  gets one email per lock.
- **An owner** is never locked for more than an hour.
- **To help somebody**, find them under **Administration → Users**, with the filter **Locked** if
  there are many: **Unlock** ends the lock. **Set a password…** gives them another one, made up by
  Relay or typed by you. They are signed out everywhere, their access tokens stop, and they choose
  their own at the next sign-in unless you say otherwise. You give them the password yourself: the
  email about it does not have it. For somebody whose account comes from a provider or SCIM, change
  it there.

## Sign in without passwords

When everybody comes through a provider, a directory or a passkey, an owner can turn passwords off,
under **Administration → Registration and sessions**, **Who signs in with a password**:

- **Everyone** is the default.
- **Only guests** is for guests whom your provider does not know.
- **Only one emergency account** keeps one owner who can sign in with a password when the provider is
  down. Every owner gets an email when that happens.

Before it changes, Relay sees to it that you do not shut yourselves out:

1. Sign out, and sign in with the provider or passkey that stays. Whoever came in with a password
   cannot turn passwords off.
2. Choose the **Emergency account** and type its password once. That owner needs a
   confirmed email address; **Forgot password?** on the sign-in page
   [confirms it](#accounts-nobody-confirmed).
3. Look at the people who have nothing but a password. **Show them** opens the list, where you can
   move them first.

Nobody is signed out. The sign-in page then shows the providers, with **Emergency sign-in** or **Sign
in as a guest** below them. All servers must run the new version first; Relay refuses it otherwise.

**When nobody can sign in any more**, start Relay once with `PASSWORD_SIGN_IN_RESET=true`: everyone
may use a password again. Take the setting away afterwards. With Docker Compose it goes in
`relay.env`; the Helm chart has a value for it.

### Move people to another way of signing in

Select people under **Administration → Users** and choose **Change how they sign in**, or choose
**Move people here** at a provider for everybody at once.

- **Nothing changes until they sign in the new way.** That moves them, and from then on it is their
  only way to sign in: no password, no other provider and no passkey. Until then you can cancel.
- **Relay counts first** who can move, whom the provider does not know yet, and who has no
  email address. The provider list shows how many have moved, and **Remind them** sends an email.
- **How the provider recognises them:** by their email address, or by their username. Choose the
  username only when the same username is the same person on both sides.
- **Owners** are never moved by somebody else. They choose for themselves.

Deleting or switching off a provider that people must use is refused at first. When you go on, they
get an email that says how they sign in now.

## Passkeys

With a passkey, people sign in with their fingerprint, face or PIN, or with a security key. They add
and remove passkeys themselves under **Settings → Security** ([Passkeys](user-guide.md#passkeys)). A
passkey that checks the person counts as both steps; one that only asks for a touch counts as the
second step. Some passkeys start to check only later: people can then raise theirs themselves
([Passkeys](user-guide.md#passkeys)), which is `auth.passkey_raised` in the audit log.

- **What it needs.** `PUBLIC_URL` with `https://` and a name; an IP address has no passkeys. They
  belong to that name: after changing it, everybody makes new ones, so see to it first that people
  have a password or a provider. The log says at start how many passkeys were made for another name.
- **A passkey alone is enough to sign in**, under **Administration → Registration and sessions**, is
  on. An owner can turn it off; a passkey is then only a second step after the password. Relay says
  how many people sign in with only a passkey, who then need **Forgot password?**.
- **In the desktop and mobile apps** passkeys do not work. People make
  [a code](user-guide.md#sign-in-the-app-with-a-code) in a browser instead.

## Two-factor sign-in and sessions

- **Administration → Roles → Require two-factor authentication for _role_**: people with that role
  must set up an authenticator app, email codes or a passkey before they can continue. Only an owner
  can change this for the owner role.
- **Reset two-factor authentication**, in the menu of a person under **Administration → Users**,
  removes the authenticator app, email codes, recovery codes and passkeys. For somebody who had only
  a passkey, set a password afterwards.
- **Administration → Registration and sessions**: sign people out after a number of idle minutes, or
  after a number of days whatever they do (both off by default).

### Before important changes

Whoever changes something important in Administration, or in their own account such as a new token,
confirms that it is them: with their password (also that of a linked directory), a passkey, a code
from their authenticator app, a code by email if they use that, or by signing in at their provider
again. They are then not asked again for the **Minutes until asked who you are again** under
**Administration → Registration and sessions**: 15, and 480 at most. With 0, Administration never
asks; changes to somebody's own account then ask after 15 minutes. Personal access tokens are never
asked. The audit log has `auth.confirmed` and `auth.confirm_failed`, with the way that was used.

Relay tells the provider to ask for the sign-in anew. If a provider says that this was longer ago than
five minutes, it does not count. From Google, Relay wants to hear that it asked in the last five minutes, also at an
ordinary sign-in. Otherwise people confirm with their password, a passkey, their authenticator app or a code by email,
so set up a mail server when people have only Google. When no code can be sent, they sign out and in again. A provider that ignores the request and says
nothing is believed, and so is a plain OAuth 2.0 provider such as GitHub. Where that is not enough,
[require two-factor authentication](#two-factor-sign-in-and-sessions) for the roles that manage
Relay.

## SCIM 2.0 provisioning (Enterprise)

Your identity provider (such as Microsoft Entra ID, Okta or JumpCloud) can manage Relay
accounts and groups through SCIM 2.0:

1. Under **Administration → Provisioning**, name a token after the identity provider, choose
   **Create token**, and copy it (`scim_…`); it is shown once. Creating one takes all the rights
   that the people it can change have, so usually an owner does it.
2. In the identity provider's provisioning settings, set the tenant URL to
   `https://<your Relay>/scim/v2` and the secret token to that token.

| SCIM                                                                        | In Relay                                                                                              |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `userName`                                                                  | Username (required)                                                                                   |
| `displayName`, or `name.formatted`, or `name.givenName` + `name.familyName` | Display name                                                                                          |
| `emails`                                                                    | Email: the primary one, else the work one, else the first                                             |
| `active`                                                                    | Active; `false` deactivates the account and signs it out everywhere                                   |
| `externalId`                                                                | Kept to match the person later                                                                        |
| `phoneNumbers`                                                              | The extension number for [telephony](telephony.md#extension-numbers-from-your-directory) (Enterprise) |
| Groups (`displayName`, `members`)                                           | A directory group (see below)                                                                         |

- **DELETE** on a user deactivates the account rather than removing it, so their messages keep
  their author.
- A user created for an email address that already has an account takes that account over, except an
  owner's ([Accounts nobody confirmed](#accounts-nobody-confirmed)).
- An owner cannot be deactivated through SCIM, nor given another email address.
- Names of groups have at most 256 characters; a longer one is refused with `400 invalidValue`. Before
  0.3.1 they were cut at 80. Such a group gets its full name when the provider sends it again.
- `excludedAttributes=members` leaves the members out of the answer.
- Filters (`eq`, `ne`, `co`, `sw`, `ew`, `gt`, `ge`, `lt`, `le`, `pr`, `and`, `or`, `not`),
  paging (`startIndex`, `count` up to 200) and PATCH (`add`, `replace`, `remove`) work as the
  standard says. Bulk requests, sorting and ETags are not supported, as `/ServiceProviderConfig`
  tells clients.
- When every seat of the licence is taken, creating or reactivating a user is refused with
  `409 tooMany`.
- Everything a token does is in the audit log, as `scim.*` with the token's name. **Revoke** a
  token on the same page to stop it at once.

## Directory groups (Enterprise)

Groups that arrive through SCIM, or in the groups claim or attribute of an OIDC, OAuth 2.0,
SAML, CAS or LDAP sign-in, become user groups in Relay, kept in step at each sign-in, sync or SCIM
change. They can be mentioned like any group (`@engineers`) but not edited or removed in Relay.

A room or team can **follow directory groups**: its owner picks them under **Room settings →
Groups**. Everyone in those groups is then a member, and everyone else
is removed, except the room's owners. Members of such a room are changed only through the
groups; adding or removing people by hand is refused with an explanation.
In a private room only an owner chooses the groups. When somebody else makes a channel private, it
lets its groups go.
