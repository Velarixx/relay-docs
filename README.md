<div align="center">

<img src="images/logo.svg" width="64" height="64" alt="Lockroom logo" />

# Lockroom documentation

Everything you need to use, run and extend Lockroom.<br />
These pages are part of the product and are updated with every release.

</div>

## Start here

<table>
<tr>
<td width="33%" valign="top">

### 💬 Use Lockroom

**[User guide](user-guide.md)**

Rooms, messages, threads, calls, notifications, search and keyboard shortcuts. Also for
livechat agents.

</td>
<td width="33%" valign="top">

### 🛠️ Run Lockroom

**[Admin guide](admin-guide.md)**

Install with Docker Compose or Kubernetes, sign-in, roles, privacy, limits, security, backups,
sizing, high availability and troubleshooting.

</td>
<td width="33%" valign="top">

### 🔌 Build on Lockroom

**[API guide](api-guide.md)**

Access tokens, the REST API, bots, webhooks, slash commands and interactive cards.

</td>
</tr>
</table>

## Get Lockroom running in two minutes

You need Docker with Compose. Docker downloads Lockroom itself as an image. The `deploy` folder has the files to run it.

```sh
git clone https://github.com/Velarixx/lockroom-docs.git
cd lockroom-docs/deploy/compose
```

Copy `.env.example` to `.env`, set `RELAY_DOMAIN=localhost` for a trial, and fill in
`SECRET_KEY` and `POSTGRES_PASSWORD` with long random values. Then:

```sh
docker compose up -d
```

Open <https://localhost> and follow the setup wizard. Your browser warns you once about the certificate, because
`localhost` cannot get a public one. For a real installation with your own domain, continue with [Install](install.md).

## All guides

### Using Lockroom

| Page                                              | What you will find                                               |
| ------------------------------------------------- | ---------------------------------------------------------------- |
| [User guide](user-guide.md)                       | Everyday use, from your first message to calls and customers     |
| [Messages](user-guide.md#messages)                | Formatting, mentions, threads, files, scheduling and commands    |
| [Encryption](user-guide.md#end-to-end-encryption) | What end-to-end encrypted rooms protect, and what they cannot do |
| [Privacy](user-guide.md#privacy)                  | Who may write to you, and who sees your status                   |
| [Finding things](user-guide.md#finding-things)    | The search field, search with filters and keyboard shortcuts     |
| [Apps](apps.md)                                   | Lockroom Desktop, the mobile apps and notifications              |

### Running Lockroom

| Page                                              | What you will find                                                                     |
| ------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [Admin guide](admin-guide.md)                     | Roles, guests, access policies, privacy, access tokens and limits on the API           |
| [Install](install.md)                             | Requirements, Docker Compose with automatic HTTPS, Helm, and every setting             |
| [Operate](operate.md)                             | Health and monitoring, backups, new versions, Administration and extensions            |
| [Identity](identity.md)                           | Single sign-on, smart cards, LDAP and SCIM; passwords, passkeys and two-factor sign-in |
| [Sign in with Lockroom](sign-in-with-lockroom.md) | Lockroom as sign-in for your other applications, and Lockroom in your own portal       |
| [Mail through Microsoft 365](microsoft-365.md)    | Sending and reading mail at Microsoft 365 without a password                           |
| [Livechat](livechat.md)                           | The chat window on your website, and how to set everything up step by step             |
| [Livechat: routing](livechat-routing.md)          | Agents, departments, business hours, the queue, response targets, bots and units       |
| [Livechat: channels](livechat-channels.md)        | Email inboxes, WhatsApp, SMS and others, and which messages customers get              |
| [Livechat: contacts](livechat-customers.md)       | Contacts, importing, deleting, consent and campaigns                                   |
| [Livechat: reports](livechat-reports.md)          | The live board, the list of customer conversations, reports and scores                 |
| [Calls and meetings](calls.md)                    | LiveKit with Docker Compose or your own, recording and captions                        |
| [Networks without internet](closed-networks.md)   | What works on phones and computers without internet, certificates and managed devices  |
| [Security and data flows](security.md)            | Every outside connection and how to switch it off, running without internet            |
| [Sizing](sizing.md)                               | Layouts by number of people, measured capacity and storage                             |
| [High availability](high-availability.md)         | No single point of failure, and restoring after losing everything                      |
| [Production checklist](production-checklist.md)   | What to check before people rely on Lockroom                                           |
| [Troubleshooting](troubleshooting.md)             | The most common problems and their fixes                                               |
| [Upgrade guide](upgrade-guide.md)                 | Upgrading, rolling upgrades on Kubernetes, and going back                              |
| [Importing data](import-format.md)                | Bringing people and history in from CSV, Mattermost, Slack or the Lockroom format      |

### Enterprise

| Page                                            | What you will find                                                                    |
| ----------------------------------------------- | ------------------------------------------------------------------------------------- |
| [Editions](editions.md)                         | Community and Enterprise compared, and every Enterprise feature                       |
| [Licensing](licensing.md)                       | Subscriptions, activation keys, offline keys and what a licence covers                |
| [AI assistant](ai-assistant.md)                 | Summaries, answers, reply suggestions, translation and AI agents                      |
| [Connected workspaces](connected-workspaces.md) | Rooms shared with another organisation's Lockroom                                     |
| [Telephony](telephony.md)                       | Connecting your telephone exchange: ports, firewall, TLS and sizing                   |
| [Device policy](device-policy.md)               | Which devices may sign in, rules for the mobile app, pinned keys, and wiping a device |
| [Data-loss rules](data-loss-rules.md)           | Blocking or masking sensitive text in messages                                        |
| [Compliance export](compliance-export.md)       | Exporting messages and files for legal and audit requests                             |

### Building on Lockroom

| Page                                       | What you will find                                                  |
| ------------------------------------------ | ------------------------------------------------------------------- |
| [API guide](api-guide.md)                  | Tokens, the REST API, bots, webhooks and commands                   |
| API reference                              | Every route and field, served by your own Lockroom at `/api/docs`   |
| [Writing an extension](extension-guide.md) | Starting one, the manifest, permissions, hooks and a worked example |

### Releases and support

| Page                                      | What you will find                                                 |
| ----------------------------------------- | ------------------------------------------------------------------ |
| [Release notes](release-notes.md)         | What changed in each version, and what to do about it              |
| [Support](support.md)                     | Where to ask, security reports, versions and what Lockroom runs on |
| [Licence agreement](licence-agreement.md) | The terms under which Lockroom may be used                         |

## A look at Lockroom

A channel in the middle of a working day, the roles and permissions an admin hands out, and
the page where an admin sees what each extension may do.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chat-dark.png" />
  <img src="images/chat-light.png" alt="A Lockroom channel with messages, reactions, a code block and a thread" width="860" />
</picture>

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/admin-roles-dark.png" />
  <img src="images/admin-roles.png" alt="The permission matrix under Roles in Administration" width="860" />
</picture>

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/admin-extensions-dark.png" />
  <img src="images/admin-extensions.png" alt="The extensions page, showing what each extension may do" width="860" />
</picture>

</div>

## Help

- Something unclear or missing in these pages?
  [Open an issue](https://github.com/Velarixx/lockroom-docs/issues).

- Questions about your subscription? Use the link in your activation email to manage it, or
  see [licensing](licensing.md).
