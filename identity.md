# Identity: single sign-on, LDAP and SCIM

[Documentation](README.md) › Identity

People can sign in to Lockroom with a password or a passkey, or through your organisation's identity provider with OpenID
Connect, OAuth 2.0, SAML 2.0, CAS or an LDAP directory. With Enterprise, they can use a client certificate or a smart
card, your identity provider can also create, update and deactivate accounts through SCIM, and its groups can decide
who is in which room.

| What                                                                                 | Edition    |
| ------------------------------------------------------------------------------------ | ---------- |
| Sign-in with OIDC, OAuth 2.0, SAML 2.0, CAS and LDAP, with role mapping and pictures | Community  |
| LDAP directory sync (accounts, roles, deactivation)                                  | Community  |
| Passkeys, rules for passwords, locks after wrong attempts                            | Community  |
| Profile fields filled at sign-in; two-factor per role; session limits                | Community  |
| [Client certificates and smart cards](#client-certificates-enterprise)               | Enterprise |
| SCIM 2.0 provisioning                                                                | Enterprise |
| Directory groups, and rooms and teams that follow them                               | Enterprise |
| [Access policies](admin-guide.md#access-policies)                                    | Enterprise |

To let users sign in to other applications with their Lockroom account, see [Sign in with Lockroom](sign-in-with-lockroom.md).

## From the first set-up

A new server first asks how you want to sign in: with Microsoft, Google, GitHub, another provider, or a username and
password. Your choice comes first on the sign-in page. You can [change that](#what-comes-first) and add other ways
later.

With a provider, the person who sets up Lockroom registers it there, signs in once, and becomes the owner. They do not have
to choose a password.

The server needs its final `https://` URL first, because the provider only sends people back to that URL. Use a browser
on a computer: the mobile apps offer only a password for the first set-up.

Lockroom tests your settings with that sign-in. If something is wrong, Lockroom shows the provider's answer, and no account
has been made yet. If you do not finish within an hour, you have to start again. The owner is connected to the account
that signed in, never to another one with the same email address.

**The recovery password.** Lockroom makes up a password for the owner and shows it once, to copy or to download. Keep it
somewhere you can reach without Lockroom. You need it if the provider does not let you in, for example because the client
secret has expired. If you lose it, get a new one by mail with **Forgot password?**, or ask another owner. Also give a
second person the role of owner.

### Microsoft

You need the right to register applications in your Microsoft tenant:

1. In the Microsoft Entra admin centre, open **Entra ID → App registrations → New registration**. Choose **Single tenant
   only**, or **Multiple Entra ID tenants** if people from [several organisations](#several-organisations-at-microsoft)
   will use this server.
2. Under **Authentication**, add a redirect URI for the platform **Web**. Lockroom shows the one to use:
   `https://<your Lockroom>/api/v1/auth/sso/callback`.
3. Under **Certificates & secrets**, make a client secret and copy its **Value**. Microsoft shows it once.
4. Fill in the secret in Lockroom, with the **Directory (tenant) ID** and the **Application (client) ID** from the
   **Overview** page, and choose **Continue to Microsoft**.

**Client secrets expire**, after 24 months at most. Note the date. Before that date, make a new secret at Microsoft and
fill it in under **Administration → Single sign-on**, with **Edit** at the provider. If it has already expired, sign in
with the recovery password and do the same.

**Who can sign in.** Everybody in your Microsoft tenant gets an account as a member at their first sign-in. To change
that, turn **Create an account at the first sign-in** off for this provider, or turn on **Assignment required** for the
application at Microsoft.

### GitHub

1. At GitHub, open your settings and choose **Developer settings → OAuth Apps → New OAuth App**. For an organisation, start
   from the settings of the organisation.
2. Fill in the redirect URL that Lockroom shows as **Authorization callback URL**.
3. Choose **Generate a new client secret**, and fill in the client ID and the secret in Lockroom.

**Who can sign in.** Anybody can make an account at GitHub, so signing in there does not give people an account in
Lockroom. Invite them instead. They can accept the invitation with their own GitHub account. The same applies to
GitLab.com.

### Google and other providers

For Google, fill in the main domain of your organisation, followed by the other domains of your email addresses,
separated by commas. People with an email address in those domains get an account at their first sign-in. For Okta,
Keycloak and the others, Lockroom asks for the details it needs, and everybody who can sign in at that provider gets an
account.

**Another one with OpenID Connect** works for every provider that publishes its settings under
`/.well-known/openid-configuration`. Lockroom does not know who can have an account there, so other people need an
invitation. To change that, turn **Create an account at the first sign-in** on for this provider.

## The sign-in page

People see the providers first, with **Sign in with a password** below them.

### What comes first

Under **Administration → Registration and sessions**, you can put another provider or the password at the top with
**What comes first**. The other ways stay on the page, below it. If you do not choose, the first provider that you added
comes first.

### What the page tells

Everybody on the internet can open the sign-in page. That is why the button of a provider at Microsoft, Google, GitHub
or GitLab.com shows the name of that company, and not your own label, which often names an organisation. Other providers
show their button label, so choose one that anybody may read.

### Several organisations at Microsoft

People from several Microsoft tenants can use one server, with one button. Microsoft's signed answer tells Lockroom which
tenant somebody comes from. Lockroom only lets people in if their tenant is in your list.

1. Set **Supported account types** of the registration to **Multiple Entra ID tenants**. Give the application a name
   that does not reveal the organisations, such as Lockroom, because everybody sees it at Microsoft.
2. Under **Administration → Single sign-on**, add a Microsoft provider for each tenant, with the same client ID and
   client secret, but its own tenant ID.
3. An administrator of each other tenant must approve the application once. They open
   `https://login.microsoftonline.com/<their tenant ID>/v2.0/adminconsent?client_id=<client ID>&scope=openid%20email%20profile&redirect_uri=<the redirect URI>`.
   Lockroom then says that signing in did not work. That is correct, because they only approved the application.

When you renew the client secret, fill it in for each of these providers.

With this button, Lockroom only asks Microsoft for the name and the email address. You therefore only get groups, and roles
based on them, if they are in the token.

**Guests** in one of these tenants choose **Sign-in options** at Microsoft, then **Sign in to an organization**, and
type the domain of that organisation. Otherwise they sign in with their own organisation, which is not in your list.

Providers with different registrations at Microsoft cannot share a button. Each then keeps its own label on the page.

## Adding a sign-in provider

Under **Administration → Single sign-on**, choose **Add provider** and pick its type. Every provider
has:

- **Identifier**: lower-case letters, digits and dashes, starting with a letter (2 to 32
  characters). It is part of the provider's URLs and cannot be changed later.
- **Button label**: what the sign-in page shows, such as "Sign in with Contoso". Microsoft, Google, GitHub and GitLab.com
  have [their own name](#what-the-page-tells) there.
- **Show on the sign-in page**: if this is off, the button is hidden and nobody can sign in through the provider. Lockroom
  tells you how many people have no other way to sign in.
- **Only these email domains**: who can sign in through this provider, such as `example.com`. Each domain counts exactly
  as you write it, without its subdomains. Separate them with commas. If you leave this empty, everyone the provider
  lets in can sign in.
- **Create an account at the first sign-in**: see
  [how people are matched to accounts](#how-people-are-matched-to-accounts).

The URLs to give your identity provider are shown on the same page:

| Type               | Give the identity provider                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| OIDC and OAuth 2.0 | Redirect URI: `https://<your Lockroom>/api/v1/auth/sso/callback`                                              |
| SAML 2.0           | Assertion Consumer Service: `https://<your Lockroom>/api/v1/auth/saml/acs` (HTTP-POST)                        |
| SAML 2.0           | Service provider metadata: `https://<your Lockroom>/api/v1/auth/saml/<identifier>/metadata`                   |
| CAS                | Service URL to allow: `https://<your Lockroom>/api/v1/auth/cas/<identifier>`, which `?state=` and more follow |

**Try it**, in the list of providers, opens the provider's sign-in page and shows what it sends: the name, the
email address, the groups, and which account the person would get. It does not create an account or give a role. It works in a
browser and waits ten minutes for you. For a directory, see [LDAP](#ldap).

### Ready settings

For OpenID Connect and OAuth 2.0, **Ready settings** fills in the known settings of a provider. You add your own
details, and the client ID and secret from the application that you register there. These settings come from the
providers' documentation. We did not test them with an account at each provider, so press **Try it** before you tell
people.

| Provider           | What you fill in       | What to know                                                                                                                                                             |
| ------------------ | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Microsoft Entra ID | Tenant ID, not a name  | It does not say whether an email address was checked: see **This provider vouches for email addresses** below. Groups come as IDs, once you add them to the token there. |
| Google Workspace   | Your main domain       | Add the other domains of your email addresses under **Show all settings**. Personal Google accounts cannot sign in. It has no groups.                                    |
| Okta               | Domain                 | Groups need a groups claim there.                                                                                                                                        |
| Auth0              | Domain                 |                                                                                                                                                                          |
| Keycloak           | Provider URL and realm | Groups need a mapper there.                                                                                                                                              |
| GitLab             | Provider URL           | For gitlab.com, fill in email domains, or anybody with an account there can join.                                                                                        |
| GitHub             | Nothing                | It uses OAuth 2.0: no groups, and nobody is linked by email address. Anybody with an account there can join.                                                             |
| authentik          | Provider URL           | Change its scope mapping for email, so that it says that an email address is confirmed.                                                                                  |
| Zitadel            | Provider URL           | It sends roles but no groups.                                                                                                                                            |
| OneLogin           | Provider URL           | Choose there that the client secret is sent by POST.                                                                                                                     |
| JumpCloud          | Provider URL           | Choose there that the client secret is sent by POST.                                                                                                                     |
| Amazon Cognito     | Provider URL           |                                                                                                                                                                          |

If anybody can make an account at the provider, Lockroom asks you to fill in email domains or tick **Anyone with a …
account may join**.

### OpenID Connect

| Field                         | Default                                         | Meaning                                                           |
| ----------------------------- | ----------------------------------------------- | ----------------------------------------------------------------- |
| Issuer URL                    | (required)                                      | The provider's issuer URL; Lockroom reads its discovery document. |
| Client ID, client secret      | (ID required)                                   | From the application you registered at the provider.              |
| Scopes                        | `openid email profile`                          | Add the scope that returns groups if you map roles from them.     |
| Unique ID claim               | `sub`                                           | Identifies somebody, and never changes for them.                  |
| Username, email, name, groups | `preferred_username`, `email`, `name`, `groups` | The claims Lockroom reads; dotted paths reach nested claims.      |
| Picture claim                 | (empty)                                         | See [Pictures](#pictures).                                        |

Lockroom uses the authorization code flow with PKCE, a `state` and a `nonce`. Outside development,
only `https://` endpoints are accepted.

**This provider vouches for email addresses** is for a provider that does not say whether an email address was checked.
If it is on, somebody who signs in there gets the account with the same email address. Only turn it on if your
organisation gives out these email addresses. An email address that the provider itself marks as unconfirmed still does
not count.

### OAuth 2.0

For providers without OpenID Connect: the **authorization**, **token** and **userinfo** URLs, the client ID and secret,
and the scopes (none by default). Claims are read from the userinfo answer, with the same claim settings as OIDC. Fill
in the final token and userinfo URLs, because Lockroom does not follow redirects to another server, port or protocol.

### SAML 2.0

Choose under **Set up** where the settings come from: **Metadata URL**, **Paste metadata** or **By hand**. **Read
metadata** fills in the fields, but nothing is saved until you save. If the provider is on your own network, first add
it to **Internal hosts integrations may call**, under **Administration → General**.

**Ready settings** fill in the names that these providers use for a person's details. They are based on the makers'
documentation. **Try it** shows what your provider really sends, before anybody uses it.

- **Microsoft Entra ID**: nothing to add for names and email addresses. Add the group claim, with
  **Groups assigned to the application**.
- **Okta** and **Google Workspace**: send the attributes `email`, `firstName`, `lastName` and `groups`. Lockroom recognises
  people by their name or email address there. If those can change, choose an attribute that stays the same as **Unique
  ID attribute**. Otherwise somebody can get a second account.
- **Keycloak**: add the mappers for email, given name and surname, and a group list with `groups` as **Group attribute
  name** and **Full group path** off. Turn **Client signature required** off, or turn **Sign our requests** on in Lockroom.
  Keycloak sends an email address whether or not it was checked, so only turn **This provider vouches for
  email addresses** on if **Verify email** is on there.
- **AD FS**: add claim rules for Name ID, UPN, email address, given name, surname and groups.

| Field                                    | Default                                      | Meaning                                                                |
| ---------------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------- |
| Identity provider sign-in URL            | (required)                                   | Where Lockroom sends people to sign in (the SSO URL).                  |
| Identity provider signing certificate    | (required)                                   | One or more, below each other; answers must be signed by one.          |
| Identity provider entity ID              | (optional)                                   | Checked against the assertion's issuer when given.                     |
| Lockroom entity ID                       | the URL of its metadata                      | The audience your identity provider must use.                          |
| Unique ID attribute                      | (the NameID)                                 | Which attribute identifies the person. If empty, Lockroom uses NameID. |
| Username, email, name, groups attributes | `username`, `email`, `displayName`, `groups` | The attributes Lockroom reads.                                         |

The provider must sign the assertion or the whole answer. Lockroom only reads what is signed. An answer can be used once,
and only in the browser that asked for it. People who start at the provider's app page are sent through an ordinary
sign-in there. Providers from before 0.3.1 keep their entity ID.

- **Too many groups:** Entra does not send groups when somebody has more than 150 (200 with OpenID Connect). Lockroom then
  leaves their groups, roles, rooms and profile fields as they are, and says so at the provider. Set Entra to send only
  the groups assigned to the application.
- **A NameID that changes at every sign-in** (transient) does not create a new account. Let the provider send one that
  stays the same, or fill in a **Unique ID attribute**.
- **This provider vouches for email addresses**, on by default, decides whether an email address from there gives access
  to the account with that email address ([How people are matched](#how-people-are-matched-to-accounts)).

Once saved, the provider's metadata URL is shown under it in **Administration → Single sign-on**;
give that URL, or the file it serves, to your identity provider.

- **Keep following this URL**: Lockroom reads the metadata every day, and again when a signature is not right. It only
  takes over the certificates. If it cannot read the metadata, the current certificates stay in use, and administrators
  get an email on the second day.
- **Sign our requests**: give the provider Lockroom's metadata again after turning this on.
- **Accept only encrypted answers**: only turn this on once the provider encrypts its answers. Old kinds of encryption
  (RSA 1.5 and Triple DES) are refused.
- **Sign-out URL**: signing out of Lockroom then also signs people out at the provider. It needs signed requests. A
  provider can also end the session in Lockroom, at `https://<your Lockroom>/api/v1/auth/saml/<identifier>/logout`, with a
  signed message that has that URL as its destination and is at most five minutes old.
- **Lockroom's certificate** signs the requests and decrypts encrypted answers. To replace it, choose **New certificate**,
  give the provider Lockroom's metadata again, choose **Use the new certificate**, and some days later **Remove the old
  certificate**.

### CAS

For a CAS server that speaks version 2 or 3. Fill in the **URL of the CAS server**, including its path, such as
`https://login.example.com/cas`. In CAS, allow the service URL above. Version 2 often only sends a username.

- **The same username is the same user**: if this is on, CAS gives access to the account with that username, provided
  that its email address was never confirmed or is the one CAS sends. Only turn it on if the same administrators give
  out the usernames in Lockroom and in CAS. Everybody else, and owners always, must connect CAS under **Settings →
  Security**. If CAS does not send an email address, this includes people whose account was made by an administrator or
  existed before 0.3.0, because their email address counts as confirmed.
- **Also sign out of CAS**: signing out of Lockroom ends the session at CAS too.
- **This provider vouches for email addresses** works as for [OpenID Connect](#openid-connect).

### LDAP

LDAP providers use the ordinary username and password form. Lockroom looks up the person with a service account, and then
checks their password by binding as them.

| Field                                               | Default                                | Meaning                                                                                                             |
| --------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Directory URL                                       | (required)                             | `ldaps://dc.example.com` (TLS) or `ldap://` on a trusted network.                                                   |
| Bind DN and bind password                           | (anonymous)                            | The service account that searches the directory.                                                                    |
| Search base                                         | (required)                             | Where Lockroom searches for people, including everything below it.                                                  |
| User filter                                         | `(\|(uid={login})(mail={login}))`      | `{login}` is what the person typed, escaped.                                                                        |
| Unique ID, username, email, name, groups attributes | `uid`, `uid`, `mail`, `cn`, `memberOf` | For Active Directory, typically `objectGUID`, `sAMAccountName`, `mail`, `displayName`, `memberOf`.                  |
| Picture attribute                                   | (empty)                                | Such as `thumbnailPhoto`; see [Pictures](#pictures).                                                                |
| Attribute for the extension number                  | (empty)                                | For telephony (Enterprise), such as `ipPhone`; see [Telephony](telephony.md#extension-numbers-from-your-directory). |
| Minutes between syncs                               | 60                                     | 0 turns sync off; at most a week.                                                                                   |

**Try these settings**, in the same window, reads the directory without saving or changing anything. It shows the first
users it finds and who a sync would deactivate. With **Username to look up** it shows which person a username finds. It
looks at no more than 5,000 entries. If there are more, it cannot say who would be deactivated. Each test is in the
audit log.

**Directory sync** runs at that interval (and with **Sync now**). It creates accounts for new people in the search base,
updates names, email addresses, roles and profile fields, and **deactivates and signs out** linked people the directory
no longer returns. A sync never deactivates owners, and a search that returns nobody does not change anything.

If the directory cannot be reached, the sign-in page says so. Those attempts do not count as wrong passwords.

### When many are missing

If a sync would deactivate more than 20 users and more than half of those connected, it does not deactivate anybody and
waits. The provider then shows how many are missing, and who. Check the search base and the user filter first. If the
people have really left, choose **Deactivate them**. In the meantime, new people and changes are processed as usual. If
20 or fewer are still missing at a later sync, the wait ends and that sync deactivates them.

### Pictures

If you fill in a picture attribute or claim, each person's picture comes from there at sign-in and sync, and replaces
the one they chose. They cannot change it in Lockroom. PNG, JPEG, WebP and GIF work, up to 5 MB. If you leave it empty,
people choose their own.

## How people are matched to accounts

At each sign-in through a provider:

1. Someone who signed in through this provider before gets the same account.
2. Otherwise, an existing account with the same email address is linked, if the provider vouches for the email address.
   That is always the case for LDAP, never for OAuth 2.0, and for SAML unless you turned it off. For OIDC the
   `email_verified` claim must be true. If there is no such claim, **This provider vouches for email addresses** must be
   on. For CAS, that setting must be on too. An owner is never linked this way.
3. Otherwise a new account is made, with the role `member`, if **Create an account at the first sign-in** is on (the
   default). New accounts join the default channels.

If there is no match and account creation is off, the person sees that they have no account. If the email address
belongs to an account that is not linked, Lockroom tells them to sign in to that account first and connect the provider
under **Settings → Security**. Deactivated accounts cannot sign in this way either. A person's own two-factor sign-in
still applies after the identity provider.

Somebody whose account is waiting for approval is let in when they sign in through the directory, or through a provider
that vouches for their email address and creates accounts.

### Guests through a provider

In the settings of a provider, **New accounts are** decides what new people become: a member, a guest, or a guest if an
attribute has a certain value. Microsoft Entra ID documents the claim `acct`, which is `1` for its guests. If the
provider's answer is incomplete, Lockroom does not let the person in, so nobody gets the wrong kind of account.

- New guests start in the **Rooms for new guests**. You can only choose open rooms. If a room becomes private, closed or
  archived later, new guests are no longer added to it.
- Guests do not get default channels or roles from groups. Existing accounts stay what they are.
- If you filled in **Email domains for guests**, the provider must confirm the email address. For OpenID Connect and CAS
  providers that do not do this, turn on **This provider vouches for email addresses**. OAuth 2.0 never confirms an
  email address.

Somebody with an invitation can also choose **Continue with** and the name of the provider. The account becomes what the
invitation says, even if the provider does not create accounts. An invitation for one email address only works with that
same email address, confirmed by the provider. These guests do not get groups from the provider.

### Accounts nobody confirmed

Somebody can sign up with a colleague's email address and never follow the link that Lockroom sends there. When a provider,
the directory or SCIM later says whose email address it is, only that person gets the account. The existing password,
two-factor authentication, passkeys, sessions, access tokens and notifications stop working. So do connections with
providers that do not vouch for email addresses, or that said this one was not confirmed. The person gets an email about
it.

With SCIM, a connection stays if only one provider is in use and the person is connected to it. If that person never had
a password either, they stay signed in and do not get an email. If you use more than one provider, turn on **This
provider vouches for email addresses** for your own provider before you start SCIM. Otherwise, people who signed in
through that provider lose the connection when SCIM finds them. They get it back at their next sign-in once the setting
is on. **Administration → Single sign-on** warns when this can happen.

An account counts as confirmed, and keeps everything, if an administrator made it or if its owner followed a link that
Lockroom sent. The same applies to accounts from before version 0.3.0, except for people who signed up without an
invitation and never followed a link.

- **An invitation:** the link in the mail confirms the email address. The link that Lockroom shows to the person who
  invites opens the same invitation, but does not confirm the email address.
- **Forgot password?** confirms the email address, unless the account has a passkey or an authenticator app. Remove
  those first, and add them again afterwards. After the new password, such a passkey is only a second step until its
  owner has signed in with both. Providers that do not vouch for email addresses are disconnected.
- **Change email address** under **Profile**, with the same email address, always confirms it.

## Roles from groups

**Group to role mapping** has one `group = role` pair per line, for example `engineering = developer`. At every sign-in
and sync, mapped roles are added or removed to match the person's groups. Roles given by hand do not change, and
everyone keeps at least `member`. You cannot give the roles owner, guest and bot this way. An LDAP group matches by its
full DN or by its first value (`cn=engineers,ou=groups,dc=example,dc=com` or `engineers`).

## Profile fields from sign-in

Under **Administration → Profile fields**, **Fill from sign-in attribute** sets which claim, SAML attribute or LDAP
attribute fills a field, such as `department`. Lockroom updates the field at every sign-in and sync, and people cannot
change it themselves. You can also lock a field that you fill in by hand ([Profile
fields](admin-guide.md#profile-fields)).

## Passwords and locks

Under **Administration → Registration and sessions**:

| Setting                     | Default | Meaning                                                                                                    |
| --------------------------- | ------- | ---------------------------------------------------------------------------------------------------------- |
| Minimum password length     | 10      | From 8 to 128.                                                                                             |
| Kinds of character          | 0       | How many of these a password must have, from 0 to 4: small letters, capitals, digits and other characters. |
| Earlier passwords refused   | 0       | How many of the last ones cannot be used again, up to 24.                                                  |
| Days until a password ends  | 0       | Up to 1095; 0 means never.                                                                                 |
| Wrong attempts until locked | 0       | 0 never locks; otherwise from 3 to 100.                                                                    |
| Minutes that a lock lasts   | 15      | Up to 1440; 0 locks until an administrator unlocks.                                                        |

- **The rules** apply to passwords that are chosen from then on. For older passwords, the days count from the day you
  set this rule, so nobody is locked out at once. A long password that does not expire is safer than a short one that
  does.
- **A lock** counts wrong passwords and codes that follow each other within 15 minutes. Lockroom counts attempts in
  browsers that the person used before separately, so a stranger who guesses does not lock them out there. People who
  are signed in stay signed in, and a passkey or a provider still works. The person gets one email per lock.
- **An owner** is never locked for more than an hour.
- **To help somebody**, find them under **Administration → Users**, with the filter **Locked** if there are many:
  **Unlock** ends the lock. **Set a password…** gives them another one, made by Lockroom or typed by you. They are signed
  out everywhere, their access tokens stop, and they choose their own password at the next sign-in unless you decide
  otherwise. You have to give them the password yourself, because the email about it does not contain it. If the account
  comes from a provider or SCIM, change the password there.

## Sign in without passwords

If everybody signs in through a provider, a directory or a passkey, an owner can turn passwords off, under
**Administration → Registration and sessions**, **Who signs in with a password**:

- **Everyone** is the default.
- **Only guests** is for guests who are not known at your provider.
- **Only one emergency account** keeps one owner who can sign in with a password when the provider is
  down. Every owner gets an email when that happens.

Before this takes effect, Lockroom makes sure that you do not lock yourselves out:

1. Sign out, and sign in with the provider or passkey that you will keep using. You cannot turn passwords off if you
   signed in with a password.
2. Choose the **Emergency account** and type its password once. That owner needs a
   confirmed email address; **Change email address** under **Profile**, with the same email address,
   confirms it.
3. Check the people who only have a password. **Show them** opens the list, where you can move them first.

Nobody is signed out. The sign-in page then shows the providers, with **Emergency sign-in** or **Sign in as a guest**
below them. All servers must run the new version first. Otherwise Lockroom refuses the change.

**When nobody can sign in any more**, start Lockroom once with `PASSWORD_SIGN_IN_RESET=true`: everyone can then use a
password again. Remove the setting afterwards. With Docker Compose, put it in `relay.env`. The Helm chart has a value
for it.

### Move people to another way of signing in

Select people under **Administration → Users** and choose **Change how they sign in**. To move everybody at once, choose
**Move people here** at a provider.

- **Nothing changes until they sign in the new way.** That moves them. From then on it is their only way to sign in, so
  they can no longer use a password, another provider or a passkey. Until then you can cancel.
- **Lockroom counts first** who can move, who is not known at the provider yet, and who has no email address. The provider
  list shows how many have moved, and **Remind them** sends an email.
- **How the provider recognises them:** by their email address, or by their username. Only choose the username if the
  same username is the same person on both sides.
- **Owners** are never moved by somebody else. They choose for themselves.

If you delete or turn off a provider that people must use, Lockroom first refuses. If you continue, they get an email that
explains how to sign in now.

## Passkeys

With a passkey, people sign in with their fingerprint, face or PIN, or with a security key. They add and remove passkeys
themselves under **Settings → Security** ([Passkeys](user-guide.md#passkeys)). A passkey that checks who the person is
counts as both steps. One that only asks for a touch counts as the second step. Some passkeys only start to check this
later. People can then upgrade theirs themselves ([Passkeys](user-guide.md#passkeys)), which is `auth.passkey_raised` in
the audit log.

- **What it needs.** `PUBLIC_URL` with `https://` and a name. Passkeys do not work with an IP address. They belong to
  that name. If you change it, everybody has to make new ones, so first make sure that people have a password or a
  provider. At start, the log says how many passkeys were made for another name.
- **A passkey alone is enough to sign in**, under **Administration → Registration and sessions**, is on by default. An
  owner can turn it off. A passkey is then only a second step after the password. Lockroom tells you how many people sign
  in with only a passkey. They then need **Forgot password?**.
- **In the desktop and mobile apps** passkeys do not work. People can make [a
  code](user-guide.md#sign-in-the-app-with-a-code) in a browser instead.

## Two-factor sign-in and sessions

- **Administration → Roles → Require two-factor authentication for _role_**: people with that role
  must set up an authenticator app, email codes or a passkey before they can continue. Only an owner
  can change this for the owner role.
- **Reset two-factor authentication**, in the menu of a person under **Administration → Users**, removes the
  authenticator app, email codes, recovery codes and passkeys. If somebody only had a passkey, set a password
  afterwards.
- **Administration → Registration and sessions**: sign people out after a number of idle minutes, or after a number of
  days even if they are active (both off by default).

### Before important changes

People who change something important in Administration, or in their own account such as a new token, have to confirm
who they are. They can do this with their password (also that of a linked directory), a passkey, a code from their
authenticator app, a code by email if they use that, or by signing in at their provider again. Lockroom does not ask again
for the number of **Minutes until asked who you are again** under **Administration → Registration and sessions**: 15 by
default, and 480 at most. With 0, Administration never asks. Changes to somebody's own account then still ask after 15
minutes. Personal access tokens are never asked. The audit log has `auth.confirmed` and `auth.confirm_failed`, and shows
which way was used.

Lockroom tells the provider to ask people to sign in again. If a provider says that this was longer than five minutes ago,
it does not count. Google must tell Lockroom that it asked within the last five minutes, also at an ordinary sign-in.
Otherwise people confirm with their password, a passkey, their authenticator app or a code by email, so set up a mail
server if people only have Google. If no code can be sent, they have to sign out and in again. If a provider ignores the
request and does not say so, Lockroom accepts the sign-in. The same applies to a plain OAuth 2.0 provider such as GitHub.
If that is not enough, [require two-factor authentication](#two-factor-sign-in-and-sessions) for the roles that manage
Lockroom.

## Client certificates (Enterprise)

Users can sign in with a certificate in their browser or on a smart card. The proxy in front of Lockroom asks the browser
for it and checks that the browser holds the key. Lockroom then checks the certificate itself: who issued it, whether it is
valid today and whether it is meant for signing in. You need a proxy that you can configure, and the certificates of the
authority that issues the cards.

The mobile apps do not have a button for this, because the browser inside them cannot offer a certificate.

### Set it up

1. **Give Lockroom a second name for this**, such as `card.chat.example.com`, with its own DNS name and TLS certificate,
   and point it at the same proxy. The proxy only asks for a certificate there. It also works without a second name, but
   the browser may then ask everybody who opens Lockroom for a card.
2. Under **Administration → Single sign-on**, choose **Add provider** and the type **Client certificate**.
3. **Certificates of the issuers**: paste the certificate of the authority that issues the cards, not only the root
   above it. You can paste one to ten, in PEM format.
4. **Separate URL**: the second name, such as `https://card.chat.example.com`, without a page after it.
5. **Recognise users by**: the **Email address in the certificate**, the **User principal name** (usual on cards from
   Active Directory) or the **Common name**. Pick a value that is different for every user and stays the same on a
   renewed card. Names often do not meet this. You cannot change this once a user is connected. For another choice, add
   a second provider.
6. **This counts as two factors**: only turn this on if people always need a card and a PIN. Lockroom then does not ask for
   a second step. A certificate that is stored in a browser is one factor.
7. Save, choose **Set up the proxy** at the provider, and then **New secret**. Lockroom recognises the proxy by this secret
   and shows it once. Below it are the lines for your proxy, with the secret filled in.
8. Put the lines in the proxy, as described below, and reload its settings.
9. Choose **Try it** at the provider. It shows what Lockroom reads from your card and which account that is.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/card-proxy-dark.png" />
  <img src="images/card-proxy-light.png" alt="The window with the proxy for a staff card: the secret that is shown once, nginx chosen from Caddy, nginx and Kubernetes, and the first lines for it with the separate name filled in" width="860" />
</picture>

</div>

Lockroom matches users to accounts as it does for [other providers](#how-people-are-matched-to-accounts). A new provider
does not create accounts. If your organisation puts the email addresses on the cards, turn on **This provider vouches
for email addresses**, so that users can sign in right away. Otherwise each user has to connect the card once under
**Settings → Security**. Owners always have to do this.

### The proxy

The lines have two parts. The first asks for the certificate and passes it on to Lockroom with the secret. **Put the second
part at every other route to Lockroom, including the name your users open.** It removes the headers `Client-Cert` and
`Relay-Proxy-Secret` that a browser could send itself.

These are the lines for `https://chat.example.com` with the separate URL `https://card.chat.example.com`. Copy them from
Lockroom, where your own names and the secret are filled in, and change the file names to yours.

The file `card-issuers.pem` contains the certificates that you pasted at the provider.

#### Caddy

A site for the second name:

```
card.chat.example.com {
  tls {
    client_auth {
      mode request
      trust_pool file /etc/caddy/card-issuers.pem
    }
  }
  handle /api/v1/auth/certificate/* {
    reverse_proxy relay:3000 {
      header_up Client-Cert ":{http.request.tls.client.certificate_der_base64}:"
      header_up Relay-Proxy-Secret "the secret that Lockroom showed"
    }
  }
  handle {
    respond 404
  }
}
```

And inside the `reverse_proxy` of `chat.example.com`:

```
header_up -Client-Cert
header_up -Relay-Proxy-Secret
```

#### Caddy in the Docker Compose files

`deploy/compose/docker-compose.yml` has these lines since 0.4.0, as comments. If your file is older,
[take the new one](upgrade-guide.md#before-the-upgrade-to-040) first.

1. In the site `{$$RELAY_DOMAIN}`, replace `reverse_proxy relay:3000` with these four lines:

   ```
   reverse_proxy relay:3000 {
     header_up -Client-Cert
     header_up -Relay-Proxy-Secret
   }
   ```

2. Remove the `# ` from the site for cards: from the line `{$$CARD_DOMAIN} {` down to the `}` that closes it. Lines with
   `##` are only explanations and stay as they are.
3. Remove the `# ` from the lines `CARD_DOMAIN` and `CARD_PROXY_SECRET` under `environment`, and from the line with
   `card-issuers.pem` under `volumes`.
4. In `.env`, set `CARD_DOMAIN` to the second name, without `https://`, and `CARD_PROXY_SECRET` to the secret that Lockroom
   showed. Put `card-issuers.pem` in the same folder.
5. Run `docker compose up -d`.

#### nginx

```nginx
server {
  listen 443 ssl;
  server_name card.chat.example.com;
  ssl_certificate /etc/nginx/card.chat.example.com.pem;
  ssl_certificate_key /etc/nginx/card.chat.example.com.key;
  ssl_client_certificate /etc/nginx/card-issuers.pem;
  # ssl_crl /etc/nginx/card-withdrawn.pem;
  ssl_verify_client optional_no_ca;
  error_page 495 = @judged_by_lockroom;
  location @judged_by_lockroom {
    rewrite ^ $uri last;
  }
  location /api/v1/auth/certificate/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    set $card $ssl_client_escaped_cert;
    if ($ssl_client_verify ~ "revoked|CRL") {
      set $card "";
    }
    proxy_set_header Client-Cert $card;
    proxy_set_header Relay-Proxy-Secret "the secret that Lockroom showed";
  }
  location / {
    return 404;
  }
}
```

Add these lines to every other `location` that passes something to Lockroom, next to the `proxy_set_header` lines that are
already there. A `location` with its own `proxy_set_header` does not inherit these lines from the `server` around it:

```nginx
proxy_set_header Client-Cert "";
proxy_set_header Relay-Proxy-Secret "";
```

#### Kubernetes

These lines are for ingress-nginx. They contain the same parts as the lines for nginx, which we did test. We did not
test these in a cluster. The controller must allow them. In its ConfigMap, set `allow-snippet-annotations` to `"true"`,
with the quotes, and `annotations-risk-level` to `Critical`. Both let everybody who can make an Ingress write nginx
settings, so first ask the people who manage the cluster.

The secret and the Ingress belong in the namespace where Lockroom runs, called `NAMESPACE` here. First put the issuers in a
secret:

```sh
kubectl -n NAMESPACE create secret generic card-issuers --from-file=ca.crt=card-issuers.pem
```

Then make an Ingress for the second name. In the lines that you copy from Lockroom, check two names:

- **The namespace**, under `metadata` and before `/card-issuers`. ingress-nginx refuses a secret from another namespace
  unless its ConfigMap allows that.
- **The service**, under `service`. The Helm chart names it after the release, followed by `-relay`: `relay-relay` after
  `helm install relay`. `kubectl -n NAMESPACE get service` lists it.

The secret `relay-card-tls` contains the TLS certificate of the second name.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: relay-card
  namespace: NAMESPACE
  annotations:
    nginx.ingress.kubernetes.io/auth-tls-secret: NAMESPACE/card-issuers
    nginx.ingress.kubernetes.io/auth-tls-verify-client: optional_no_ca
    nginx.ingress.kubernetes.io/server-snippet: |
      error_page 495 = @judged_by_lockroom;
      location @judged_by_lockroom {
        rewrite ^ $uri last;
      }
    nginx.ingress.kubernetes.io/configuration-snippet: |
      set $card $ssl_client_escaped_cert;
      if ($ssl_client_verify ~ "revoked|CRL") {
        set $card "";
      }
      proxy_set_header Client-Cert $card;
      proxy_set_header Relay-Proxy-Secret "the secret that Lockroom showed";
spec:
  ingressClassName: nginx
  tls:
    - hosts: ['card.chat.example.com']
      secretName: relay-card-tls
  rules:
    - host: 'card.chat.example.com'
      http:
        paths:
          - path: /api/v1/auth/certificate/
            pathType: Prefix
            backend:
              service:
                name: relay-relay
                port:
                  name: http
```

And in the values of the Helm chart, for the name your users open:

```yaml
ingress:
  annotations:
    nginx.ingress.kubernetes.io/configuration-snippet: |
      proxy_set_header Client-Cert "";
      proxy_set_header Relay-Proxy-Secret "";
```

### Withdrawn cards

**Lockroom cannot see whether a card was withdrawn (revoked).** If somebody loses a card, deactivate the account, or let
the proxy refuse the card:

- **nginx:** remove the `#` before `ssl_crl`. The file `card-withdrawn.pem` contains the current list of withdrawn cards
  (CRL) of each authority up to the root. `card-issuers.pem` then needs all of those authorities as well.
- **Kubernetes:** put the same in the secret `card-issuers`, as `ca.crl` and `ca.crt`.
- **Caddy** cannot check this by itself, so deactivate the account.

If one list is missing or has expired, **no card works any more**. So download new lists on a schedule and let nginx
reload them. Somebody with a withdrawn card sees "No certificate was offered".

Refusing a card only stops new sign-ins. Users who are signed in stay signed in until you choose **Sign out everywhere**
for them or deactivate the account.

### When a card does not work

| What the user sees                       | What to check                                                                                                                                            |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "No certificate was offered."            | The card is not in the reader, it was withdrawn, or the browser remembers an earlier "no": close it completely                                           |
| "This certificate is not accepted here." | Another authority issued it, it is not meant for signing in, or it lacks the value users are recognised by, or has two. **Try it** and the log say which |
| "This certificate has expired."          | The user needs a new card. If it has the same value, it opens the same account                                                                           |
| That signing in did not work             | The proxy sent no secret or an old one. A **New secret** stops the previous one at once                                                                  |

**Without a licence**, users who are already connected can still sign in with their card. New users cannot be connected,
and you can only turn the provider off or delete it.

## SCIM 2.0 provisioning (Enterprise)

Your identity provider (such as Microsoft Entra ID, Okta or JumpCloud) can manage Lockroom
accounts and groups through SCIM 2.0:

1. Under **Administration → Provisioning**, name a token after the identity provider, choose **Create token**, and copy
   it (`scim_…`). Lockroom shows it once. To create one, you need all the rights of the people it can change, so usually an
   owner does this.
2. In the identity provider's provisioning settings, set the tenant URL to
   `https://<your Lockroom>/scim/v2` and the secret token to that token.

| SCIM                                                                        | In Lockroom                                                                                           |
| --------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `userName`                                                                  | Username (required)                                                                                   |
| `displayName`, or `name.formatted`, or `name.givenName` + `name.familyName` | Display name                                                                                          |
| `emails`                                                                    | Email: the primary one, else the work one, else the first                                             |
| `active`                                                                    | Active; `false` deactivates the account and signs it out everywhere                                   |
| `externalId`                                                                | Saved to match the person later                                                                       |
| `phoneNumbers`                                                              | The extension number for [telephony](telephony.md#extension-numbers-from-your-directory) (Enterprise) |
| Groups (`displayName`, `members`)                                           | A directory group (see below)                                                                         |

- **DELETE** on a user deactivates the account rather than removing it, so their messages keep
  their author.
- If SCIM creates a user with an email address that already has an account, that user gets the existing account, except
  if it belongs to an owner ([Accounts nobody confirmed](#accounts-nobody-confirmed)).
- SCIM cannot deactivate an owner or change an owner's email address.
- Group names can have at most 256 characters. A longer name is refused with `400 invalidValue`. Before 0.3.1 they were
  cut at 80. Such a group gets its full name when the provider sends it again.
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

Groups that arrive through SCIM, or in the groups claim or attribute of an OIDC, OAuth 2.0, SAML, CAS or LDAP sign-in,
become user groups in Lockroom. Lockroom updates them at each sign-in, sync or SCIM change. You can mention them like any
group (`@engineers`), but you cannot edit or remove them in Lockroom.

A room or team can **follow directory groups**: its owner picks them under **Room settings → Groups**. Everyone in those
groups is then a member, and everyone else is removed, except the room's owners. You can only change the members of such
a room through the groups. If you try to add or remove people by hand, Lockroom refuses and explains why. In a private
room, only an owner can choose the groups. If somebody else makes a channel private, it no longer follows its groups.
