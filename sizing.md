# Sizing

[Documentation](README.md) › Sizing

Each Lockroom instance is one Node.js process that uses Postgres and Valkey. Instances only share those two, so you can add
instances to get more capacity. This page says how much each part needs for the number of people you have, and shows the
measurements behind it.

## Layouts

| People      | Lockroom                                                        | Postgres                                  | Valkey           |
| ----------- | --------------------------------------------------------------- | ----------------------------------------- | ---------------- |
| Up to 500   | 1 instance, on the same machine as the rest                     | same machine; 2 cores and 4 GB in all     | same machine     |
| Up to 2,000 | 2 instances, 1 core and 1 GB each                               | 2 cores, 4 GB                             | 0.5 core, 256 MB |
| Up to 5,000 | 3 instances, 1 to 2 cores and 1 GB each                         | 4 cores, 8 GB                             | 1 core, 512 MB   |
| 10,000      | 3 or more instances, 2 cores and 2 GB each, plus a read replica | 4 to 8 cores, 16 GB; the replica the same | 1 core, 512 MB   |

- **Up to about 500 people,** one machine with 2 cores and 4 GB runs the whole Compose stack
  (Lockroom, Postgres, Valkey and Caddy) comfortably.
- **From about 500,** run two instances even if one is enough, so that restarts and upgrades never interrupt anyone. We
  test every release with a rolling restart, and no messages may be lost.
- **Towards 10,000,** first add Lockroom instances, because they share the load evenly. Postgres is the next limit. Give it
  more cores and memory, and point `DATABASE_REPLICA_URL` to a streaming replica, so that history and search are read
  there. Measure on your own hardware before you start using it (see [Measurements](#measurements)).
- **Very large workspaces** can move search to OpenSearch (Enterprise; see
  [Search](operate.md#search)).

## Connection pooling

Each instance keeps up to `DATABASE_POOL_MAX` connections (default 10) to Postgres, as many to the replica, and about
three more for background jobs. Keep the total, instances × (pool + 3), well below Postgres's `max_connections` (100 by
default). With many instances, put PgBouncer in session mode in front of Postgres, and do not raise `max_connections`
far above a few hundred.

## Storage

The database grows with messages (about 1 KB each with their search index) and the file text kept for search (up to
300,000 characters per file). The files are in S3-compatible storage or on a local volume. Plan space for your uploads,
call recordings and exports, which are usually much larger than the database. Back up both (see
[Backups](operate.md#backups)).

## Large rooms

A room can have 10,000 members or more. These are the times of one instance with a room of 10,001 members:

| What                                             | Time                                                 |
| ------------------------------------------------ | ---------------------------------------------------- |
| Member list                                      | 100 per page, under 64 KB, 20 ms; a name search 7 ms |
| Finding out who gets a notification of a message | 33 ms (only people who can get one)                  |
| Opening the room, posting, searching             | 4, 11 and 14 ms                                      |
| People shown typing at once                      | at most 5, across all instances                      |

Lockroom sends online status to everyone in batches every half second, whatever the room size. The member list only asks
for the status of the people it shows.

## Voice and video

Calls use LiveKit, which is sized separately (see LiveKit's own guidance, and [Calls and
meetings](calls.md#call-quality-firewalls-and-turn) for the network). Each phone call uses one UDP port; see
[Telephony](telephony.md#sizing).

We measured this with 100 people in calls at the same time, 70 with a camera and 30 with audio only, on the machine
described under [Measurements](#measurements). The callers were simulated on the same machine, so this does not say
anything about your internet connection. The figures are only for the call server.

| The 70 with a camera    | Processor | Memory | Sends      | Receives   |
| ----------------------- | --------- | ------ | ---------- | ---------- |
| 35 calls of two people  | 1.3 cores | 0.6 GB | 110 Mbit/s | 143 Mbit/s |
| 14 calls of five people | 1.7 cores | 0.7 GB | 240 Mbit/s | 78 Mbit/s  |
| One meeting of 70       | 3.0 cores | 1.4 GB | 435 Mbit/s | 25 Mbit/s  |

In the meeting of 70 everybody received up to 25 cameras at once. The connection is usually the first limit, not the
processor. For calls like these, plan a server with 1 Gbit/s, and twice as many cores if they are shared. Screen sharing
and recording need more on top of this.

## Measurements

These figures come from one machine and synthetic traffic: an AMD Ryzen 7 9800X3D (8 cores), Docker Desktop with a 2 GB
memory limit, Lockroom, Postgres 18, Valkey 8 and the k6 load generator all as containers. Each person has a live
connection in a room of 20, and every message is delivered live to the other 19. We measured the rows below before the
load generator also loaded room lists and marked messages as read. Real use has more reads, searches and file uploads,
so keep extra capacity and watch the dashboards in `deploy/grafana`.

| People | Lockroom instances | Messages a second | Failed | Send time (median / 99th percentile) | Peak use                                                       |
| ------ | ------------------ | ----------------- | ------ | ------------------------------------ | -------------------------------------------------------------- |
| 2,000  | 2                  | 51                | none   | 12 ms / 27 ms                        | each instance under half a core; Postgres 0.7 cores            |
| 3,000  | 3                  | 45                | none   | 16 ms / 88 ms                        | Postgres one core                                              |
| 5,000  | 3                  | 73                | none   | 50 ms / 938 ms                       | each instance about one core, under 240 MB; Postgres 1.9 cores |

As the load grows, Postgres is the first limit. Its CPU use doubles from 3,000 to 5,000 people, while each Lockroom
instance stays well below its limit. At 7,500 and 10,000 people the load generator itself ran out of memory on that
machine before Lockroom did. We have therefore not measured 10,000 yet, and the layout above for it is an estimate. We also
test every release with 200 people. That test only passes with zero errors and zero lost messages.

