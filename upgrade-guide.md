# Relay upgrade guide

[Documentation](README.md) › Upgrade guide

Relay upgrades itself: a new version applies its database migrations when it starts. You only
replace the image and restart.

## Before you upgrade

1. Read the [release notes](release-notes.md) for anything marked **Action needed**.
2. Take a backup: `docker compose run --rm backup` (see [Backups](operate.md#backups); on Kubernetes, [High availability](high-availability.md#backups-on-kubernetes)).
   Keep it until you are sure the new version is working.
3. Note your current image tag, so you can go back to it.

## Docker Compose

In `deploy/compose/.env`, set the tag of `RELAY_IMAGE` to the new version, then:

```sh
docker compose pull
docker compose up -d
```

Compose replaces the Relay container with the new image. Migrations run before the new
version starts answering; during that time `/readyz` reports not ready, and Caddy waits.

## Kubernetes (Helm)

```sh
helm upgrade relay deploy/helm/relay -f my-values.yaml --set image.tag=<new version>
```

With two or more replicas, Kubernetes replaces them one at a time and nobody is
disconnected for long: open apps reconnect by themselves and fetch anything they missed. The
release checks prove that a rolling restart loses no messages. A call can be cut off while two
versions run side by side; the release notes say so when that is to be expected, and people can
start it again at once.

## What carries over

Everything: accounts, rooms, messages and their edit history, reactions, files, custom emoji,
settings, integrations and the licence. Each release is checked by upgrading a workspace
saved by version 0.1.0 and confirming all of that is still there.

One thing can give way: when a new version brings a slash command with the name of one of your own,
Relay's is the one that runs. Yours stays under **Administration → Integrations**, where you
can add it again under another name. This happens with `/call` in the next version.

## Calls in the next version

LiveKit's own relay is on in the new Compose file, so that browsers in a call no longer ask public
STUN servers for their IP address. When you run LiveKit with `--profile calls`:

- Open port 3478 (UDP) in the firewall, beside 7881 and 7882. Calls also work without it.
- When another program has that port, choose another with `LIVEKIT_TURN_PORT` in `.env`.
- On a network without internet, set `LIVEKIT_NODE_IP` in `.env`
  ([Without internet](calls.md#without-internet)).

A LiveKit of your own keeps its own configuration; switch the relay on there as well
([Call quality, firewalls and TURN](calls.md#call-quality-firewalls-and-turn)).

## Customer conversations in the next version

Nothing has to be done for the chat, the support mailbox and the channels you have: they go on, and your support mailbox
is now an inbox under **Customer conversations → Set-up → Channels**. After the upgrade, look at these:

1. **Check now** on that inbox, to see that it still reads your mail.
2. The roles of your own, when agents have one: some new rights went only to the roles that Relay brings.
3. **Calls to customers**, under **Administration → Conversation settings**: it is on. Turn it off when agents should not
   call visitors.
4. **Customers can delete their data**, under **Set-up → Customers and their data**: it is on as well.
5. What your privacy statement says about pages visited and figures about agents.

A lot of chats and contacts makes the migration take longer, because their figures are counted once from what is there.
Everything that is new and what changed is in the [release notes](release-notes.md#customer-conversations).

## If something goes wrong

- If the new version does not become ready, its log says why (bad settings are listed by
  name). Fix the setting and start it again.
- To go back, restore the backup taken before the upgrade and start the previous image with the
  same `SECRET_KEY`. With Docker Compose, `docker compose run --rm restore <folder name>` empties the
  database first ([Backups](operate.md#backups)); on Kubernetes, follow
  [Restoring on Kubernetes](high-availability.md#restoring-on-kubernetes). Migrations only move
  forward, so an older version cannot run on a database that a newer one has already
  migrated; that is what the backup is for.

## Versions

Relay follows semantic versioning. Patch and minor releases upgrade in place. A major release
may need an action described in its release notes. You never have to step through the
versions in between: you can always go straight from any older version to the newest. See
[Support](support.md#versions) for which versions receive fixes.
