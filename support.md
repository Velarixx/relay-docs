# Support and version policy

[Documentation](README.md) › Support

What help you can get, how versions are numbered and supported, and what Lockroom runs on.

## Getting help

| Edition    | Where to ask                                                                                                                                                                    |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Community  | These guides, and the [issues of the documentation repository](https://github.com/Velarixx/lockroom-docs/issues) for anything unclear or broken. We cannot guarantee an answer. |
| Enterprise | Email to the email address on [lockroom.nl](https://lockroom.nl), while your subscription is active. We answer on working days (Central European Time).                         |

To get help quickly, include:

- the Lockroom version (**Administration → Overview**) and how it runs (Docker Compose or Kubernetes);
- what you did, what you expected and what happened instead;
- the matching lines from the logs, with names and email or IP addresses removed if you prefer.

Never send `SECRET_KEY`, passwords, tokens or backups.

## Security problems

Report a security problem privately to the email address on the site's [security
page](https://lockroom.nl/security), not as a public issue. We confirm a report within three working days and tell
you within ten what we are doing about it. Fixes go into the newest release and are listed in the [release
notes](release-notes.md).

## Versions

Lockroom uses semantic versioning: `major.minor.patch`.

- **Patch** releases fix problems and **minor** releases add features. You can upgrade to both in place.
- What you have to do for a release is under **Upgrade notes** in its [release notes](release-notes.md).
- You can always upgrade directly from any older version to the newest. You do not have to install the versions in
  between.
- Fixes, including security fixes, only go into the newest release. Stay on the newest version to get them.
- To go back to an older version, restore a backup made by that version ([upgrade
  guide](upgrade-guide.md#if-something-goes-wrong)).

## What Lockroom runs on

| Part                | Supported                                                                                                        |
| ------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Database            | PostgreSQL 18                                                                                                    |
| Store               | Valkey 8 or 9                                                                                                    |
| File storage        | A local volume (one instance), or S3-compatible storage (Amazon S3, MinIO, SeaweedFS, Cloudflare R2, and others) |
| Calls               | LiveKit server 1.14                                                                                              |
| Search (Enterprise) | Built in (PostgreSQL), or OpenSearch 2.18 or newer 2.x                                                           |
| Running it          | Docker Compose 2.24 or newer; Kubernetes with Helm 3                                                             |
| Browsers            | The current and previous version of Chrome, Edge, Firefox and Safari                                             |
| Apps                | Lockroom Desktop on Windows 10 and 11; see [Apps](apps.md)                                                       |

Every release is tested with PostgreSQL 18, Valkey 9, LiveKit 1.14, OpenSearch 2.18 and Chromium,
and the deploy files in `deploy` pin the versions it was released with.
