# Calls and meetings

[Documentation](README.md) › Calls and meetings

Voice and video calls, screen sharing and planned meetings run on a LiveKit server next to
Relay. Sound and picture go between people's browsers and LiveKit; Relay only decides who may
join and keeps the record of each call.

## What people get

Whoever starts a call is its host. The host and the room's moderators can mute everyone or one
person, stop someone's sharing, lower a hand, make someone else host, remove people and end the
call for everyone. The host keeps the role after leaving; when nobody left in the call may do
this, it goes to the member who joined first. A host who is removed from the call or its room loses
the role: it goes to a moderator who is in the call, or else to the member who joined first. Anyone can raise a hand or send a reaction. Meetings planned in a room get a card, a
reminder ten minutes before, and an iCalendar file; a meeting can have a guest link for people
without an account, who wait until a member lets them in. Guests get the same call as members:
they can mute themselves, turn their camera on, share their screen, see shared screens and who is
there, and raise a hand. Withdrawing the link takes its guests out of the call at once. Calls in encrypted rooms are encrypted
end to end with keys made from the room's own key, so neither Relay nor LiveKit can decode them;
they cannot have guests, recordings or captions.

A call in a direct or group message rings for everyone in it, on every device they are signed in
on: with a sound, in one tab only, and with a notification that stays when Relay is not on the
screen. Each user chooses that sound, or none, under **Settings → Notifications**, apart from the
sound of messages. A browser plays sound only once the page has been clicked or typed in. Whoever
paused notifications, is set to busy or is in another call sees a quiet strip with **Join**.
Declining is for oneself alone; the call ends when nobody is left who could answer. **Calls** in
the room list shows what is going on, and each user's own calls and missed calls.

Whoever is in a call is shown with "In a call" beside their status. It does not say which call or
which room, and is not shown for someone who appears offline.

## Background blur and noise suppression

Both run in the browser of the person who uses them; no picture or sound goes to another service.
The files, about 10 MB for blur, come from your own Relay server and load only when someone turns
it on. Relay's content security policy therefore allows `wasm-unsafe-eval`: a proxy that sets a
policy of its own has to allow it too. A user who chose blur is never sent unblurred: when it
fails, the camera goes off.

## Rules for calls

**Administration → Call settings** says where users can call and how:

- Calls can be off altogether, off in direct messages, and in rooms everywhere, only where a
  moderator turns them on, or nowhere. The room's own switch is under **Room settings**.
- A maximum number of participants, users and guests together, and a maximum length. Everyone in
  a call is warned five minutes before it ends.
- Who can share a screen: everyone, users but not guests, or only the host and moderators.
- From how many participants people join with the microphone off, and whether meetings can have
  guest links.

Turning calls off does not cut anyone off: calls that are going on can finish.

## Calls with Docker Compose

The Compose file runs LiveKit too when started with the `calls` profile. Browsers reach it
under a name of its own, which Caddy gives a certificate, and send sound and picture to two
ports directly.

1. Point a second DNS name at the machine, for example `rtc.example.com`.
2. Open port 7881 (TCP) and port 7882 (UDP) in the machine's firewall.
3. In `.env`:

   ```sh
   LIVEKIT_DOMAIN=rtc.example.com
   LIVEKIT_URL=wss://rtc.example.com
   LIVEKIT_API_URL=http://livekit:7880
   LIVEKIT_API_KEY=relay
   LIVEKIT_API_SECRET=<openssl rand -hex 32>
   ```

4. `docker compose --profile calls up -d`.

LiveKit finds the machine's public IP address by itself. Start a call from outside your network
and check **Administration → Calls** (see below). `LIVEKIT_TCP_PORT` and `LIVEKIT_UDP_PORT` in
`.env` change the two media ports when 7881 and 7882 are taken.

## Calls with your own LiveKit

On Kubernetes, or with a LiveKit server you already run (LiveKit's own Helm chart, or LiveKit
Cloud), set `LIVEKIT_URL` to its `wss://` URL and `LIVEKIT_API_KEY` and
`LIVEKIT_API_SECRET` to a key pair from its configuration. Without them, calls are off.

## Recording

**Recording** (Enterprise, the `call.record` permission) uses LiveKit Egress, which writes an MP4
straight into Relay's bucket, so it needs the S3 storage driver. With Docker Compose, add its
profile: `docker compose --profile calls --profile recording up -d`; the recorder takes about 2 GB
of memory and two processor cores while it records. With a LiveKit server of your own, run Egress
next to it and give both the same Valkey (LiveKit's `redis` setting). When Egress reaches the bucket at another
URL than Relay does, set `LIVEKIT_RECORDING_S3_ENDPOINT`. Everyone in the call, including
people who join later, sees that it is being recorded. When it stops, the file is posted in the
room, so it follows the room's access and retention.

## Captions and transcripts

**Captions and transcripts** (Enterprise) need a speech-to-text service that speaks the
OpenAI-compatible `/audio/transcriptions` API, set under **Settings → AI assistant and
translation** (URL up to and including `/v1`, model, key). It can be one you host
yourself. Anyone in a call can turn captions on; everyone in it then sees "Captions on", and
each person's browser sends a few seconds of their own microphone at a time to Relay, which
passes it to that service. What was said is kept with the call: its record in the room has a
**Transcript** button for whoever may read the room. With the assistant switched on, a summary
of the call is posted in the room when it ends.

## Call quality, firewalls and TURN

**Administration → Calls** lists recent calls with how many people took part, how many tried
and failed to connect, and the packet loss, bitrate and round-trip time their browsers measured
(each browser reports every fifteen seconds). Failed joins and high packet loss are nearly
always the network between people and LiveKit, not Relay.

Browsers reach LiveKit directly, so its ports must be open from wherever people are:

| Port                          | What it carries                                              |
| ----------------------------- | ------------------------------------------------------------ |
| 443 (TCP)                     | LiveKit's signalling, as `wss://` through your reverse proxy |
| 7882 (UDP), or a UDP range    | The media itself; the best path when it is open              |
| 7881 (TCP)                    | Media over TCP when UDP is blocked; slower, but works        |
| 3478 (UDP) and 5349/443 (TLS) | LiveKit's built-in TURN server, for the strictest networks   |

LiveKit must also announce an IP address people can reach: `rtc.use_external_ip: true` (the
Compose file sets it) finds its public IP address itself, or set `rtc.node_ip` to the public IP when
it sits behind NAT.

Some office and hotel networks allow nothing but HTTPS on port 443. For those, switch on
LiveKit's TURN server with TLS on its own domain, in LiveKit's configuration:

```yaml
turn:
  enabled: true
  domain: turn.example.com # a name that points at LiveKit
  tls_port: 5349 # or 443 when LiveKit has a public IP of its own
  udp_port: 3478
  cert_file: /certs/turn.crt
  key_file: /certs/turn.key
```

LiveKit then offers TURN to browsers by itself; Relay needs no setting for it. After changing
the network, start a test call from outside your network and check **Administration → Calls**:
failed joins should be zero and packet loss a few percent at most.

LiveKit is sized separately from Relay; see LiveKit's own guidance.
