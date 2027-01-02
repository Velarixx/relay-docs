# Installing Lockroom

[Documentation](README.md) › Install

Lockroom runs as one container image next to Postgres 18 and Valkey 8 (a Redis-compatible store). Uploaded files go to
S3-compatible storage or a local volume. Voice and video use a LiveKit server. You can run Lockroom on one machine with
Docker Compose, or on your Kubernetes cluster.

## What you need

| For                 | One machine (Docker Compose)                                                                                            | Kubernetes (Helm)                                    |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Software            | Docker Engine with Compose 2.24 or newer                                                                                | a current Kubernetes and Helm 3                      |
| Database and store  | included                                                                                                                | your own Postgres 18 and Valkey 8 (or Redis 7)       |
| Files               | a Docker volume, or S3-compatible storage                                                                               | S3-compatible storage (any number of replicas)       |
| Network             | a DNS name, ports 80 and 443 open                                                                                       | an ingress controller and a TLS certificate          |
| Machine (up to 500) | 2 cores, 4 GB memory, disk for your files                                                                               | see [Sizing](sizing.md)                              |
| Calls (optional)    | a second DNS name, ports 7881/tcp, 7882/udp and 3478/udp open; [send them on](calls.md#behind-a-router) behind a router | a LiveKit server; see [Calls and meetings](calls.md) |
| Mail                | an SMTP server for invitations and password resets                                                                      | the same                                             |

## One machine with Docker Compose

1. Get the `deploy` folder (see [getting Lockroom](README.md#get-lockroom-running-in-two-minutes)). It has the Compose file,
   the Helm chart and the Grafana dashboard. Docker downloads Lockroom itself as an image, `ghcr.io/velarixx/lockroom`.
2. In `deploy/compose`, copy `.env.example` to `.env` and fill in every value marked
   "change me". Generate each secret with `openssl rand -hex 32`.
3. Set `RELAY_DOMAIN` to the name people will use, with a DNS record pointing at the machine
   and ports 80 and 443 open. Caddy gets and renews the TLS certificate by itself.
4. Set `SMTP_URL` and `MAIL_FROM`, so invitations and password resets reach people.
5. Run `docker compose up -d` in `deploy/compose`, open `https://<RELAY_DOMAIN>`, and follow
   the setup wizard to create the workspace and its first owner. It first asks how you want to sign in:
   [with Microsoft, GitHub or another provider](identity.md#from-the-first-set-up), or with a password. The wizard runs
   only once.

`RELAY_IMAGE` in `.env` sets the version that runs. To [upgrade](upgrade-guide.md), change its tag. With calls, start
the stack with `docker compose --profile calls up -d` instead (see [Calls and
meetings](calls.md#calls-with-docker-compose)).

The Lockroom container runs as a non-root user with a read-only filesystem. It applies database
migrations by itself when it starts, and several instances can start at once safely.

### Settings the Compose file does not list

`docker-compose.yml` passes the common settings from `.env`. Put every other setting from the table below in a file
`relay.env` next to it, one `NAME=value` per line. For example, to keep files in S3 storage:

```sh
STORAGE_DRIVER=s3
S3_ENDPOINT=https://s3.eu-central-1.amazonaws.com
S3_REGION=eu-central-1
S3_BUCKET=relay-files
S3_ACCESS_KEY=AKIA...
S3_SECRET_KEY=...
```

Restart with `docker compose up -d` after changing it. `.env`, `relay.env` and `backups` are
listed in the folder's `.gitignore`, so they are not committed by accident.

### Behind a reverse proxy you already run

If another proxy already uses ports 80 and 443, set `HTTP_PORT` and `HTTPS_PORT` in `.env` to free ports and send the
traffic for Lockroom there. You can also remove the `caddy` service and send the traffic to port 3000 of the `relay`
container yourself. The proxy must pass WebSocket upgrades on `/ws`, allow uploads as large as your file limit, and set
`X-Forwarded-Proto: https`.

- **Pass on every path** if you can, because a new version can bring new pages. If your proxy lets through only certain
  paths, allow `/api`, `/ws`, `/widget`, `/scim` and `/oauth` as well as the pages of the app. `/oauth` is for
  applications that [sign in with Lockroom](sign-in-with-lockroom.md). The pages include `/consent`, where users allow such an
  application, and `/embed`, for [Lockroom in your own portal](sign-in-with-lockroom.md#lockroom-in-your-own-portal).
- **Do not buffer `/api/v1/push/stream`.** The Android app gets its notifications over it, as one response that stays
  open, with a sign of life every 25 seconds. Lockroom tells nginx not to buffer it. Set this yourself in any other proxy,
  and let it wait at least 60 seconds for the next piece.
- **Pass on `Accept-Encoding` and `Vary`.** Lockroom sends the files of the app compressed, with Brotli or gzip, so the
  proxy no longer has to. The proxy must not replace a 404 under `/assets/` with a page.
- **Leave `Content-Security-Policy` and `X-Frame-Options` as Lockroom sends them.** They say which websites may show Lockroom in a
  frame.
- **Tell Lockroom which proxy is yours** before you set anything that depends on IP addresses: network rules, access
  policies with a network, or a limit under [API access](admin-guide.md#api-access). Lockroom reads the IP address of a
  user from `X-Forwarded-For`, and by default trusts any proxy on the same machine or on a private network. With the
  Caddy from the Compose file you do not have to do anything. With your own proxy:
  - If it has a public IP address, set `TRUST_PROXY` to that IP address. Otherwise all users seem to come from the
    proxy, and a limit per IP address blocks all of them at once.
  - If others on your private network can reach Lockroom without it, set `TRUST_PROXY` to exactly the IP address of the
    proxy. Otherwise they can pretend to have another IP address.
  - Let it replace `X-Forwarded-For`, not add to it.

### Sign in with a certificate or smart card

With Enterprise, the proxy can ask the browser for a certificate. You need a second DNS name for this, such as
`card.chat.example.com`, that points at the same machine. Caddy gets a TLS certificate for that name by itself. You also
need the certificates of the authority that issues the cards. Start with [Client
certificates](identity.md#client-certificates-enterprise), which also says [what to change in the Compose
file](identity.md#caddy-in-the-docker-compose-files).

### When the mobile app checks the key of your server

With Enterprise you can [pin the keys of your server](device-policy.md#keys-of-the-server). The mobile app then refuses
every other key, so make sure that the person who renews the TLS certificate knows about it. Every proxy in front of
your Lockroom must show a key from the list.

The Caddy from the Compose file makes a new key at each renewal, and then no phone can connect any more. Before you pin
the key of your server, set Caddy to keep it. In `docker-compose.yml`, put these lines inside `{$$RELAY_DOMAIN} {`, and
run `docker compose up -d`:

```
tls {
  reuse_private_keys
}
```

The makers of Caddy advise against this setting unless you have a reason for it, and may remove it in a later version.
So check that it still exists before you upgrade Caddy. We did not test it with the Compose file. You can also use your
own proxy and certificate, and keep the same key there.

## Kubernetes

The Helm chart in `deploy/helm/relay` runs Lockroom with your own Postgres, Valkey and S3
storage. A minimal `my-values.yaml`:

```yaml
image:
  tag: '0.4.0'
publicUrl: https://chat.example.com
replicaCount: 2
existingSecret: relay-secrets # SECRET_KEY, DATABASE_URL, VALKEY_URL, SMTP_URL, S3_ACCESS_KEY, S3_SECRET_KEY
env:
  MAIL_FROM: Lockroom <lockroom@example.com>
  STORAGE_DRIVER: s3
  S3_ENDPOINT: https://s3.eu-central-1.amazonaws.com
  S3_REGION: eu-central-1
  S3_BUCKET: relay-files
ingress:
  enabled: true
  className: nginx
  host: chat.example.com
  tls:
    enabled: true
    secretName: relay-tls
```

```sh
kubectl create secret generic relay-secrets \
  --from-literal=SECRET_KEY="$(openssl rand -hex 32)" \
  --from-literal=DATABASE_URL=postgres://relay:...@postgres:5432/relay \
  --from-literal=VALKEY_URL=redis://valkey:6379
helm install relay deploy/helm/relay -f my-values.yaml
```

Run at least two replicas. The chart adds a disruption budget, so updates replace them one at a time. Any setting from
the table below can go under `env` (plain) or in the secret (sensitive). For more than one replica, files must be in S3
storage. See [High availability](high-availability.md) for a layout without single points of failure.

## Settings from the environment

| Variable                                                                                                                                                                                                                                                                       | Meaning                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PUBLIC_URL`                                                                                                                                                                                                                                                                   | The server address people use, e.g. `https://chat.example.com`. Links in emails use it. Passkeys need `https://` and a name here, and belong to that name.                                                                                                                                                                                                                                                                |
| `SECRET_KEY`                                                                                                                                                                                                                                                                   | At least 32 characters. Encrypts secrets stored in the database (SMTP passwords, sign-in provider secrets, two-factor seeds). Keep it with your backups: without it those cannot be read.                                                                                                                                                                                                                                 |
| `DATABASE_URL`, `DATABASE_POOL_MAX`                                                                                                                                                                                                                                            | Postgres connection, and connections per instance (default 10).                                                                                                                                                                                                                                                                                                                                                           |
| `DATABASE_REPLICA_URL`                                                                                                                                                                                                                                                         | A streaming read replica of the database. History and search read from it; each person reads from the primary until the replica has caught up with their own latest change, and from the primary alone while the replica is unreachable.                                                                                                                                                                                  |
| `OPENSEARCH_URL`, `OPENSEARCH_INDEX`, `OPENSEARCH_USERNAME`, `OPENSEARCH_PASSWORD`                                                                                                                                                                                             | OpenSearch as the search provider (Enterprise); see [Search](operate.md#search).                                                                                                                                                                                                                                                                                                                                          |
| `VALKEY_URL`, `VALKEY_PREFIX`                                                                                                                                                                                                                                                  | Valkey connection, and a key prefix if several Lockrooms share one Valkey.                                                                                                                                                                                                                                                                                                                                                |
| `STORAGE_DRIVER`                                                                                                                                                                                                                                                               | `s3` (with `S3_ENDPOINT`, `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY`, `S3_SECRET_KEY`) or `local` (with `STORAGE_DIR`; one instance only).                                                                                                                                                                                                                                                                                 |
| `SMTP_URL`, `MAIL_FROM`                                                                                                                                                                                                                                                        | Outgoing mail, e.g. `smtp://user:pass@smtp.example.com:587`. For a mailbox at Microsoft 365, `microsoft365:relay@example.com` once it is [connected](microsoft-365.md). Can also be set in the admin console.                                                                                                                                                                                                             |
| `MICROSOFT_LOGIN_URL`, `MICROSOFT_IMAP_URL`, `MICROSOFT_SMTP_URL`                                                                                                                                                                                                              | Only for a national cloud of Microsoft: where the first owner signs in during the set-up and where Lockroom gets its tokens, and where mailboxes are read and send. Default `https://login.microsoftonline.com`, `imaps://outlook.office365.com` and `smtp://smtp.office365.com`.                                                                                                                                         |
| `GITHUB_URL`                                                                                                                                                                                                                                                                   | Only for a GitHub Enterprise Server of your own: where the first owner signs in with GitHub during the set-up. Default `https://github.com`.                                                                                                                                                                                                                                                                              |
| `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`                                                                                                                                                                                                                         | Voice and video through your LiveKit server. Without them, calls are off.                                                                                                                                                                                                                                                                                                                                                 |
| `LIVEKIT_API_URL`                                                                                                                                                                                                                                                              | How Lockroom itself reaches LiveKit's API, when that differs from `LIVEKIT_URL` (for example `http://livekit:7880` inside Docker).                                                                                                                                                                                                                                                                                        |
| `LIVEKIT_RECORDING_S3_ENDPOINT`                                                                                                                                                                                                                                                | Where LiveKit Egress reaches your bucket, when that differs from `S3_ENDPOINT` (for example inside Docker).                                                                                                                                                                                                                                                                                                               |
| `FILE_TEXT_MAX_MB`, `FILE_TEXT_SECONDS`                                                                                                                                                                                                                                        | Text in PDF, office and plain-text files is searchable up to this size (25) and read within this time (20).                                                                                                                                                                                                                                                                                                               |
| `METRICS_TOKEN`                                                                                                                                                                                                                                                                | Keeps `/metrics` private; Prometheus sends it as a bearer token.                                                                                                                                                                                                                                                                                                                                                          |
| `WS_MAX_BACKLOG_KB`                                                                                                                                                                                                                                                            | A live connection whose unsent events pass this size (1024 KB) is dropped; the browser reconnects and catches up.                                                                                                                                                                                                                                                                                                         |
| `TRUST_PROXY`                                                                                                                                                                                                                                                                  | Which proxies may say where a request came from. Private networks by default (`loopback,linklocal,uniquelocal`); a comma-separated list of IP addresses and ranges, or `false` when nothing sits in front of Lockroom. When to change it is under [Behind a reverse proxy](#behind-a-reverse-proxy-you-already-run).                                                                                                      |
| `LOG_LEVEL`                                                                                                                                                                                                                                                                    | `info` by default. Logs are JSON on standard output, with cookies, tokens and secrets in URLs removed.                                                                                                                                                                                                                                                                                                                    |
| `PUSH_GATEWAY_URL`                                                                                                                                                                                                                                                             | The vendor's push gateway, for notifications in closed mobile apps. Without it there are none; see [Apps](apps.md).                                                                                                                                                                                                                                                                                                       |
| `EXTENSIONS_DIR`                                                                                                                                                                                                                                                               | A folder of extensions of your own, each in its own folder. See [Extensions](operate.md#extensions).                                                                                                                                                                                                                                                                                                                      |
| `EXTENSIONS_CACHE_DIR`                                                                                                                                                                                                                                                         | Where each instance unpacks the extensions installed from the catalogue; `/data/extensions` in the image.                                                                                                                                                                                                                                                                                                                 |
| `NETWORK_RULES_RESET`                                                                                                                                                                                                                                                          | `true` clears every network rule at start, for an owner locked out by them; remove it afterwards.                                                                                                                                                                                                                                                                                                                         |
| `PASSWORD_SIGN_IN_RESET`                                                                                                                                                                                                                                                       | `true` lets everyone sign in with a password again at start, for when passwords were turned off and nobody gets in; remove it afterwards.                                                                                                                                                                                                                                                                                 |
| `RATE_LIMIT_LOGIN_PER_IP`, `RATE_LIMIT_LOGIN_PER_ACCOUNT`, `RATE_LIMIT_REGISTER_PER_IP`, `RATE_LIMIT_GUESTS_PER_IP`, `RATE_LIMIT_CHATS_PER_IP`, `RATE_LIMIT_RESET_PER_IP`, `RATE_LIMIT_RESET_PER_EMAIL`, `RATE_LIMIT_TWO_FACTOR_ATTEMPTS`, `RATE_LIMIT_TWO_FACTOR_PER_ACCOUNT` | How many attempts to sign in, register, join a meeting as a guest (in ten minutes), begin a chat on your website (in an hour), reset a password or enter a two-factor code are allowed per IP address, account or email before Lockroom asks people to wait (30, 10, 20, 30, 20, 10, 3 and 5), and how many wrong two-factor codes one person may enter in fifteen minutes (10). Per account, only failed sign-ins count. |

Lockroom refuses to start with a readable list of any setting that is missing or wrong.

Next: work through the [production checklist](production-checklist.md) before people rely on it.
