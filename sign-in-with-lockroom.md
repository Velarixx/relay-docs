# Sign in with Lockroom

[Documentation](README.md) › Sign in with Lockroom

Your users have an account in Lockroom. Other applications, such as a wiki or a planning tool, can let them sign in with
that account instead of a separate password. You can also show Lockroom inside your portal or intranet, where the portal
signs users in. Both are part of every edition.

This page has three parts:

- [Sign-in for another application](#sign-in-for-another-application), for the administrator
- [For developers](#for-developers), for the people who build or connect the application
- [Lockroom in your own portal](#lockroom-in-your-own-portal), for the people who run the portal

For the other direction, signing in to Lockroom with your identity provider, see [Identity](identity.md).

## Sign-in for another application

The application must support OpenID Connect or OAuth 2.0, with the authorization code flow and PKCE (`S256`). You can
find this in its documentation, often under "single sign-on" or "generic OAuth". Lockroom does not offer SAML to other
applications.

If your reverse proxy only passes some paths on to Lockroom, first add `/oauth` and the new pages ([Behind a reverse
proxy](install.md#behind-a-reverse-proxy-you-already-run)).

### Add the application

First look up the URL to which the application wants Lockroom to send users back. It may call this the redirect URL or
callback URL. Then open **Administration → Applications** and choose **Add application**:

1. **Name**: users see it when they sign in, for example "Planning". The **Website** is optional.
2. **Where it runs**: an application **On a server** gets a secret. Choose **On a device or in the browser** for an app
   on a phone or computer, or for one that only runs in the browser. It does not get a secret, because it could not keep
   one safe there. You cannot change this later.
3. **URLs to return to**: one per line, exactly as the application gives them. Lockroom compares every letter, so an extra
   slash at the end makes it a different URL. See [which URLs are accepted](#urls-to-return-to).
4. **URLs after signing out**: where users go when they sign out in the application, if it asks for this.
5. **What it may see**: it always sees the name, username, language and time zone. Only tick **Email address**, **User
   groups** and **Access while the user is away** if the application needs them.
6. **Who may use it**: **Everyone except guests**, or **Only certain groups**. Guests can only use it if you tick
   **Guests may use it too**. If you chose groups, this only applies to guests in those groups. Bots can never use it.

Save it. Lockroom then shows what to fill in in the application:

| In Lockroom       | Often called                           | Example                                           |
| ----------------- | -------------------------------------- | ------------------------------------------------- |
| **Issuer URL**    | Provider URL, discovery URL, authority | `https://chat.example.com/oauth`                  |
| **Client ID**     | Application ID                         | Lockroom makes it                                 |
| **Client secret** | Application secret                     | Lockroom makes it, for an application on a server |

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/app-added-dark.png" />
  <img src="images/app-added-light.png" alt="Planning is added under Applications: its issuer URL, client ID and client secret, each with a button that copies it, and a warning that the secret is not shown again" width="860" />
</picture>

</div>

Copy the secret before you choose **Done**. Lockroom does not show it again. If the application asks for each URL
separately, you can find them [below](#urls-and-discovery).

Before you tell people, sign in to the application once as an ordinary user.

### What users see

In the application, a user chooses to sign in with Lockroom. If they are not signed in to Lockroom yet, they first sign in as
usual. Lockroom then asks, for example, "Planning wants to use your Lockroom account". It lists what the application will see
and says where the user goes afterwards. After **Allow** they are signed in. Lockroom does not ask again until the
application wants to see more.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/app-consent-dark.png" />
  <img src="images/app-consent-light.png" alt="The question to a user: Planning wants to use your Lockroom account, with what it will see, where the user goes after this, and the buttons Allow and Cancel" width="860" />
</picture>

</div>

If an application on a phone or computer returns to a URL without `https://`, Lockroom asks every time, because another
program on that device could pretend to be the application.

With **Do not ask users for permission**, Lockroom does not ask, and users do not see what the application can see. Only
use this for applications of your own organisation. If you turn the question on again, users who never agreed
themselves are asked at their next sign-in.

An application never gets a password and cannot read rooms, messages or files. If you [hide full
names](admin-guide.md#direct-messages-and-privacy), it gets the username as the name.

### Take the access back

Users can see the applications and what each one sees under **Settings → Security**, in **Applications with your
account**. **Remove** ends the access. The application keeps the data it already has, and has to ask for permission
again. If you turned the question off, it is connected again as soon as the user signs in there.

As an administrator, you can use these actions for an application:

- **Turn off** stops the application for everybody at once. It does not get anything from Lockroom until you turn it on
  again.
- **New secret** replaces the secret. **Keep the old one for one day** gives you time to fill in the new one. Turn that
  off if somebody else may know the old secret. Nobody can then sign in until you fill in the new one.
- **Delete** cannot be undone. If users want to keep using the application, they have to be connected to a new one.
- If you remove a URL from **URLs to return to**, this works at once, even for somebody who is signing in at that
  moment.

### What ends the access

| What happens                                                                 | What it does                                                                                                                     |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| The user removes the application                                             | Ends its access to this user                                                                                                     |
| The user changes the password, or an administrator signs them out everywhere | Ends the access of every application, but Lockroom remembers that the user agreed. Replacing an expired password does not end it |
| The account is deactivated, or the time of a guest is over                   | The same                                                                                                                         |
| The user is no longer in a group that may use it                             | The application does not get anything until they are in such a group again                                                       |
| The application is turned off or deleted                                     | Ends it for everybody                                                                                                            |
| The user signs out of Lockroom in one browser                                | Nothing. The application keeps its access                                                                                        |

**The application has its own session, which Lockroom cannot end.** Lockroom does not tell the application that access has
ended. The application only notices this the next time it asks Lockroom something. That may be an hour later, or never if
the application does not ask. When somebody leaves, also check how long the application itself keeps users signed in.

When you change applications, you have to [confirm that it is you](identity.md#before-important-changes). The audit log
records these changes as `oauth_app.created`, `oauth_app.updated`, `oauth_app.deleted` and `oauth_app.secret_renewed`,
and records `oauth.allowed` and `oauth.removed` for each user. It does not list every sign-in at an application.

## For developers

Use a library for OpenID Connect instead of writing this yourself. Most only need the issuer URL, the client ID and the
secret. We tested this with `openid-client` for Node.js, and not with other libraries.

### URLs and discovery

The issuer is `PUBLIC_URL` followed by `/oauth`. Discovery is at:

```sh
curl https://chat.example.com/oauth/.well-known/openid-configuration
```

| What               | URL                | Notes                                                                      |
| ------------------ | ------------------ | -------------------------------------------------------------------------- |
| Authorization      | `/oauth/authorize` | GET, or POST with a form                                                   |
| Token              | `/oauth/token`     | POST with a form                                                           |
| User info          | `/oauth/userinfo`  | GET or POST with the access token as `Bearer`                              |
| Revocation         | `/oauth/revoke`    | If you revoke a refresh token, everything from the same sign-in is revoked |
| Signing out        | `/oauth/logout`    | See [signing out](#signing-out)                                            |
| Keys for ID tokens | `/oauth/jwks`      | RS256. A new key once a year, shown two days before it is used             |

An application registered as **On a device or in the browser** can call the token, user info and revocation URLs from
its own page. The page must have the same origin as one of its URLs to return to: an `https://` one, or
`http://localhost` or `http://127.0.0.1` on the user's own device.

### URLs to return to

- A complete `https://` URL, without `#` or `*`.
- `http://` only on the user's own device: `127.0.0.1`, `[::1]` or `localhost`. With `127.0.0.1` and `[::1]` the port may
  differ from the registered one. With `localhost` it may not.
- An app's own scheme, with a dot in it: `com.example.app:/callback`.

### The flow

Lockroom only supports the authorization code flow (`response_type=code`). It always needs `code_challenge` with
`code_challenge_method=S256`, even for an application with a secret. A code works once, for 60 seconds.

The application sends its secret with `client_secret_basic` or `client_secret_post`. An application without a secret
only sends its `client_id`.

| Parameter                | What Lockroom does with it                                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `state`, `nonce`         | Lockroom returns them unchanged. Together with `id_token_hint` they can have at most 4,096 characters                      |
| `prompt=none`            | Lockroom does not show a page. If one is needed, it returns an error                                                       |
| `prompt=login`           | The user has to confirm again who they are                                                                                 |
| `prompt=consent`         | Asks again, even if the user allowed it before. `select_account` does the same, and the page offers to use another account |
| `max_age`                | The user has to confirm again who they are if the last time was longer ago than this number of seconds                     |
| `id_token_hint`          | Only this user can continue, and Lockroom does not offer another account                                                   |
| `request`, `request_uri` | Not supported. Send the parameters separately                                                                              |

Signing in may also happen in a popup window of the application.

### Scopes and claims

| Scope            | What the application gets                                                                                            |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| `openid`         | An ID token with `sub`, which never changes for a user. Without this scope it is plain OAuth 2.0 without an ID token |
| `profile`        | `name`, `preferred_username`, `locale`, `zoneinfo`, `updated_at`. Always given                                       |
| `email`          | `email` and `email_verified`                                                                                         |
| `groups`         | `groups`, a list with the names that people use to mention the user groups, such as `engineers`                      |
| `offline_access` | A refresh token                                                                                                      |

- **The ID token says who signed in and when, but not their name or email address.** Read those from the user info URL.
- `amr` is `["mfa"]` if the user signed in to Lockroom with two factors. Otherwise it is not included.
- Use `sub` to recognise a user. Usernames and email addresses can change.
- `email_verified` is only true if the user proved that the email address is theirs. Always check it before you open an
  existing account based on an email address.
- If the administrator did not tick a scope, Lockroom leaves it out without an error. `scope` in the answer to the token
  request says what you got.

### How long things last

| What          | How long                                                                  |
| ------------- | ------------------------------------------------------------------------- |
| Access token  | 1 hour                                                                    |
| Refresh token | 30 days after it was given, and at most 180 days after the user signed in |
| ID token      | 1 hour                                                                    |

Each time you use a refresh token, you get a new one. The old one works for another 30 seconds, in case an answer got
lost. If it is used after that, Lockroom treats it as stolen and ends everything from that sign-in.

These tokens only work for the user info URL. Lockroom's own API does not accept them. It has its own [access
tokens](api-guide.md#authentication).

### Errors

If the client ID is unknown, the application is off or the URL to return to is not registered, Lockroom shows its own page
and does not send the user back. For other errors, the authorization URL returns to the application with `error`,
`error_description`, `state` and `iss`:

| Error                                                                                                | When                                                                                    |
| ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `access_denied`                                                                                      | The user refused or, with `prompt=none`, may not use the application                    |
| `login_required`                                                                                     | `prompt=none`, and nobody is signed in, it was too long ago, or it is somebody else     |
| `consent_required`                                                                                   | `prompt=none`, and the user first has to agree                                          |
| `interaction_required`                                                                               | `prompt=none`, and the user first has to do something else, such as accepting the terms |
| `invalid_request`, `unsupported_response_type`, `request_not_supported`, `request_uri_not_supported` | The request is wrong; `error_description` says what                                     |

The token and revocation URLs answer with JSON: `invalid_client` (401) for an unknown application or a wrong secret,
`invalid_grant` (400) for a code or refresh token that is used, too old or no longer allowed, `invalid_scope`,
`invalid_request` and `unsupported_grant_type`. After many wrong secrets in a minute they answer 429 with
`temporarily_unavailable` and `Retry-After`. The user info URL answers 401 with `invalid_token`.

### Signing out

Send the browser to `/oauth/logout` with `id_token_hint`, and with `post_logout_redirect_uri` if that is one of the
**URLs after signing out**. You can use an expired ID token here. Lockroom then signs the user out in this browser and
sends them to that URL. Without `id_token_hint`, or if somebody else is signed in, Lockroom first asks the user whether to
sign out of Lockroom too. Signing out does not revoke tokens, so also revoke the refresh token.

## Lockroom in your own portal

A portal or intranet can show Lockroom in a frame, with the user already signed in. The portal's server asks Lockroom for a
ticket, puts the frame in the page, and Lockroom opens as that user.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/portal-frame-dark.png" />
  <img src="images/portal-frame-light.png" alt="The portal of a company with its own bar at the top, and Lockroom open in a frame below it as the user who is signed in to the portal" width="860" />
</picture>

</div>

### What the secret can do

**Anyone who has the application's secret can sign in to Lockroom as any user the application is for, read their rooms and
write in their name.** They do not need a password, and Lockroom does not ask the user. If you do not tick **It has already
checked two factors**, users who set up two-factor sign-in still have to do the second step.

This does not work for administrators, and for users who may read what others wrote, such as people who manage
customer service.

Users do not get an email about a new device when they sign in through the portal. The audit log records each of these
sign-ins as `auth.login`, with the `application` in its details.

So only turn this on for your own server. Make a separate application for the portal, and limit it with **Only certain
groups** if not everybody needs it. Keep the secret with the portal's other passwords, and never in a page or an app.
If it may have leaked, choose **New secret** and turn **Keep the old one for one day** off. That also ends every
session the portal began.

### What it needs

- **One domain.** The portal and Lockroom are both on `https://` and share a domain, such as `portal.example.com` and
  `chat.example.com`. If they are on different domains, browsers do not keep the user signed in inside the frame.
- **The portal in the list of websites.** Under **Administration → API access**, add `https://portal.example.com` to
  **Websites that may show Lockroom**. See [API access](admin-guide.md#api-access).
- **An application with this setting on.** Under **Administration → Applications**, add one that runs **On a server**
  and tick **May sign users in to an embedded Lockroom**. You also have to fill in a URL to return to. If the portal does
  not use sign-in with Lockroom, fill in the URL of the portal.
- **All servers on version 0.4.0 or later** before you turn this setting on.

If the portal sends a content security policy, add Lockroom to its `frame-src`. A proxy in front of Lockroom must not add
its own `X-Frame-Options`.

### Ask for a ticket

The portal's server asks for a ticket at every page load, and only for the user who is signed in to the portal. Never do
this in the browser:

```sh
curl https://chat.example.com/oauth/embed-ticket \
  -u "$CLIENT_ID:$CLIENT_SECRET" \
  -H 'Content-Type: application/json' \
  -d '{"user": {"email": "emma@example.com"}, "mfa": false}'
```

```json
{ "ticket": "k3V0…", "expires_in": 60 }
```

A ticket works once, within 60 seconds.

- **`user`** identifies the user by `id` or by `email`. The `id` is safest, because it never changes. If users sign in
  to the portal with Lockroom, it is the same as `sub`. An email address only works if it is confirmed in Lockroom. Users who
  have not confirmed theirs can choose **Change email address** under **Profile** and type the same email address again.
- **`mfa`** says that the portal itself asked this user for two factors. Only send `true` if it did. Lockroom only accepts
  this if **It has already checked two factors** is ticked for the application.

| Answer                 | What it means                                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 401 `invalid_client`   | The client ID or the secret is wrong, or the application is off                                                     |
| 403 `not_allowed`      | The setting is off, the account cannot be used now, or this user is an administrator or may not use the application |
| 404 `person_not_found` | Nobody has this ID or this confirmed email address                                                                  |

### Show the frame

Put the ticket after the `#`, so that it does not end up in a log:

```html
<iframe
  title="Lockroom"
  src="https://chat.example.com/embed?app=CLIENT_ID#ticket=TICKET&amp;to=%2F"
  allow="camera; microphone; display-capture; clipboard-write; fullscreen; publickey-credentials-get"
></iframe>
```

`to` is the page of Lockroom to open, encoded for a URL. `%2F` is the start page, and the path of a room opens that room.
Calls need the first three words of `allow`.

The same in Node.js, without extra packages:

```js
const RELAY = 'https://chat.example.com';
const { CLIENT_ID, CLIENT_SECRET } = process.env;

// `email` is that of the user who is signed in to the portal, not something the browser sent.
async function relayFrame(email) {
  const login = Buffer.from(`${CLIENT_ID}:${CLIENT_SECRET}`).toString('base64');
  const res = await fetch(`${RELAY}/oauth/embed-ticket`, {
    method: 'POST',
    headers: { authorization: `Basic ${login}`, 'content-type': 'application/json' },
    body: JSON.stringify({ user: { email }, mfa: false }),
  });
  // An administrator, or nobody that Lockroom knows: they open Lockroom themselves.
  if (res.status === 403 || res.status === 404)
    return `<a href="${RELAY}" target="_blank" rel="noopener">Open Lockroom</a>`;
  if (!res.ok) throw new Error(`Lockroom gave no ticket: ${res.status} ${await res.text()}`);
  const { ticket } = await res.json();
  const allow =
    'camera; microphone; display-capture; clipboard-write; fullscreen; publickey-credentials-get';
  return `<iframe title="Lockroom" allow="${allow}"
    src='${RELAY}/embed?app=${CLIENT_ID}#ticket=${ticket}&amp;to=%2F'></iframe>`;
}
```

Send the page around it with `Cache-Control: no-store`. Otherwise a browser can show an old page with a used ticket.

If the user is already signed in to Lockroom in that browser, they keep that session. If somebody else is signed in
there, Lockroom first asks: "Continue as Emma?"

### What works differently in the portal

A session that the portal began ends after at most 12 hours, even if the user is active. Reload the page with a new
ticket. The session applies to the whole browser, so Lockroom in another tab uses the same session.

In this session, users can read, write, call and search as usual. For the following, they have to sign in separately,
and Lockroom offers to open its own window:

- Administration. If somebody gets administrative rights later, those do not work in this session either. As long as the
  session lasts, they also do not work for that user in calls, AI agents and workflows, wherever they are.
- Inviting guests, and invitations to a team.
- The password, email address, two-factor sign-in, passkeys, devices, access tokens and connected applications.
- Turning on browser notifications.
- Rooms with [end-to-end encryption](user-guide.md#end-to-end-encryption), unless this browser already has the key.

Your other rules also apply here: network rules, access policies, terms of use and device policy. With **Email
confirmation for new devices**, users confirm their browser once by email. If a user's role requires two-factor
sign-in and they have not set it up yet, they first have to do that in Lockroom itself, unless the portal says that it
checked two factors.

In every frame, even for users who signed in themselves, these pages only open in a separate window: signing in,
registering, a forgotten password, invitations, the permission question of an application, and Administration. The
same applies to everything that asks for a password, such as confirming who you are or joining a channel that has a
password. The reason is that the website around Lockroom could put something over these pages.

### When a session in the portal ends

It ends after 12 hours, when the user is signed out everywhere, and when the account is deactivated. It ends for
everybody if you:

- turn off or delete the application, or turn off **May sign users in to an embedded Lockroom**
- make a **New secret** without keeping the old one
- turn off **It has already checked two factors** (only for users who signed in with it)

Signing out of the portal does **not** end it. On a shared computer, the next person could open Lockroom as the previous
user. If users sign in to the portal with Lockroom, send them to [the sign-out URL](#signing-out) with their
`id_token_hint`. That also ends the session in Lockroom. If you remove somebody from a group, they do not get new
tickets, but a current session continues until its 12 hours are over.

### Not tried

We did not test calls, screen sharing and passkeys inside a frame with the portal and Lockroom each on an `https://` name of
one domain. Try them in the browsers that your users have before you rely on them.

If the frame stays empty or the portal gets no ticket, see
[Troubleshooting](troubleshooting.md#lockroom-does-not-show-in-your-portal).
