# High availability and disaster recovery

[Documentation](README.md) › High availability

How to keep Lockroom running if one machine stops, and how to restore it if you lose everything.

## What Lockroom keeps where

| Part                          | Holds                                                                                                                                 | Needs a backup  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Postgres                      | Everything people and admins made: accounts, rooms, messages, settings, sessions, the job queue                                       | yes             |
| File storage (S3 or a volume) | Uploaded files, avatars, call recordings, exports                                                                                     | yes             |
| `SECRET_KEY`                  | Decrypts the secrets stored in Postgres (mail password, sign-in provider secrets, two-factor seeds)                                   | yes, kept apart |
| Valkey                        | Short-lived state only: who is online, live connections, rate-limit counters, sign-ins in progress, the message bus between instances | no              |
| Lockroom instances            | Nothing                                                                                                                               | no              |

If you lose Valkey, nobody is signed out and no messages are lost. People who are in the middle of a single sign-on, or
of signing in to another application with Lockroom, have to start again. Online status is correct again within a minute.

## A layout without single points of failure

High availability needs Kubernetes (or several machines with a load balancer). One machine with Docker Compose is always
a single point of failure, and you restore it from backups.

- **Lockroom:** two or more replicas (`replicaCount: 2` or more). The Helm chart adds a disruption budget, so updates and
  node maintenance replace them one at a time. Any instance can serve anyone. Live connections automatically reconnect
  to another instance and get what they missed.
- **Files:** S3-compatible storage (`STORAGE_DRIVER=s3`). A local volume only works for one instance. Use a provider or
  setup that replicates across zones.
- **Postgres:** a managed database with automatic failover, or a cluster operator such as CloudNativePG or Patroni with
  at least one synchronous standby. Give Lockroom the URL that always points to the current primary. A separate read
  replica (`DATABASE_REPLICA_URL`) takes over part of the reading. If Lockroom cannot reach it, it reads from the primary.
- **Valkey:** a managed Valkey or Redis with automatic failover, behind one URL. Lockroom cannot work without it. While it
  is down, `/readyz` reports not ready ([When something Lockroom uses is
  away](operate.md#when-something-lockroom-uses-is-away)).
- **An outside policy service or a virus scanner** can also be a point of failure. Without it, rooms close after a
  while, or files wait. Run two of them behind one name.
- **LiveKit:** you size it and make it redundant separately. If a LiveKit node stops, its calls end and people have to
  join again.

We test every release with a rolling restart of several instances under load, and no messages may be lost.

## Backups with Docker Compose

`docker compose run --rm backup` writes the database and the files to one folder. See [Backups](operate.md#backups) for
how to schedule and restore backups.

## Backups on Kubernetes

Back up Postgres and the bucket with the tools you already use for them, and make both backups close together in time:

- **Postgres:** your provider's snapshots or point-in-time recovery, or a nightly logical dump:

  ```sh
  pg_dump --format=custom --no-owner --no-privileges --file=relay.dump "$DATABASE_URL"
  ```

- **Files:** bucket versioning with a retention rule, or replication to a bucket in another
  region or account.
- **`SECRET_KEY`:** in your password manager or secret store, not with the backups.

## Restoring on Kubernetes

1. Stop Lockroom, so that it does not write anything while you restore: `kubectl scale deployment/relay-relay --replicas=0`.
   The name is that of your Helm release followed by `-relay`.
2. Restore the database into an empty database. With a logical dump:

   ```sh
   psql "$ADMIN_URL" -c 'DROP DATABASE IF EXISTS relay WITH (FORCE)' -c 'CREATE DATABASE relay OWNER relay'
   pg_restore --no-owner --no-privileges --exit-on-error --dbname="$DATABASE_URL" relay.dump
   ```

   (`$ADMIN_URL` connects to the `postgres` database as a user allowed to create databases.)
   With snapshots or point-in-time recovery, restore those instead.

3. Restore the files to the same moment (restore the bucket's versions, or copy from the replica bucket).
4. Make sure the deployment uses **the same `SECRET_KEY`** as when the backup was made, then
   start Lockroom again: `kubectl scale deployment/relay-relay --replicas=2`. It applies any migrations
   and becomes ready.

Because you restore into an empty database, everything that a newer version added is gone. You can therefore use the
same steps to go back to an earlier version (see [going back](upgrade-guide.md#if-something-goes-wrong)).

## Recovery point and time

How much you can lose (the recovery point) depends on the time since your last backup. With a nightly backup you can
lose up to a day, and with point-in-time recovery of Postgres a few minutes. Most of the time it takes (the recovery
time) goes into restoring the database and the files. Plan for minutes for a small workspace and about an hour per
hundred gigabytes of files, and test it once a quarter on a separate machine. Lockroom itself starts in seconds.
