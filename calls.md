# Calls and meetings

[Documentation](README.md) › Calls and meetings

Voice and video calls, screen sharing and planned meetings run on a LiveKit server next to Lockroom. Audio and video go
directly between people's browsers and LiveKit. Lockroom only decides who may join and keeps the record of each call.

## What people get

The person who starts a call is its host. The host and the room's moderators can mute everyone or one person, stop
someone's sharing, lower a hand, make someone else host, remove people and end the call for everyone. The host keeps the
role after leaving. If nobody left in the call may do this, the role goes to the member who joined first. A host who is
removed from the call or its room loses the role. It then goes to a moderator who is in the call, or else to the member
who joined first. Anyone can raise a hand or send a reaction. Meetings planned in a room get a card, a reminder ten
minutes before, and an iCalendar file. A meeting can have a guest link for people without an account, who wait until a
member lets them in. A meeting can repeat every day, from Monday to Friday, every week or every month, with or without a
last day. The person who planned it and the room's moderators can change or cancel one date or all of them. A guest is
let in for one date, from half an hour before it until two hours after its end, and has to ask again for the next one.
Guests can do the same in a call as members. They can mute themselves, turn their camera on, share their screen, see
shared screens and who is there, and raise a hand. If you withdraw the link, its guests are removed from the call at
once. Calls in encrypted rooms are encrypted end to end with keys made from the room's own key, so neither Lockroom nor
LiveKit can decode them. These calls cannot have guests, recordings or captions.

You can invite all or some members to a meeting by email, at most 500 for one meeting. The mail is in the reader's
language and has the date and time in their own time zone, a link to join and a calendar file. If the meeting or one of
its dates changes or is cancelled, everyone who was invited gets another mail, and their calendar is updated. Only
members with a confirmed email address who have email notifications on get these mails, and they stop after somebody
leaves the room. If the mail server is unavailable, Lockroom retries for an hour or two. By planning, changing and
inviting to meetings, one user can send at most 2,000 emails in an hour, in at most 40 times. Cancelling a whole meeting
is always possible. People who may not post in the room, such as someone who was muted or banned, also cannot change a
meeting there or invite people to it. They can only cancel it. You cannot plan meetings in encrypted rooms in the app. A
meeting planned there through the API has its card, reminders and mails like any other, but the mail and the calendar
file do not contain the title and the name of the room.

You can also invite people who are not in the room: colleagues by name, and anyone else by email address. Each person
gets their own link in the mail and in the calendar file, and the link stays the same after later changes. It opens a
page outside the room, where they ask to join with the name in the invitation, or type one if it has none. They wait
there until a member lets them in, for one date at a time. Lockroom recognises a colleague who is signed in, but they do
not become a member of the room, and the mail never names the room. Members see both who uses an invitation and who it
was made for, so they notice when a link was passed on. If you take someone off the list, their link stops working at
once, even if they are waiting or in the call, and they get an email about it. For this:

- To invite others, you need the permission **Invite others to meetings by email**, under **Roles**, and you must be
  allowed to change the meeting. Users have this permission by default.
- It only works where meetings can have guest links, and never in an encrypted room. If you turn guest links off, the
  links of everyone who was invited this way also stop working. People who are in a call at that moment can finish it.
- You can invite at most 50 people from outside the room to one meeting, and each user can invite 100 a day. A user can
  change meetings that include such people 20 times an hour.
- The audit log records who invited whom, and who took someone off the list.
- Lockroom does not say whether an email address belongs to an account.

A call in a direct or group message rings for everyone in it, on every device they are signed in on. It plays a sound,
in one tab only, and shows a notification that stays if Lockroom is not on the screen. Users can choose this sound, or
none, under **Settings → Notifications**, separately from the sound of messages. A browser only plays sound after
somebody has clicked or typed in the page. People who paused notifications, are set to busy or are in another call see a
quiet strip with **Join**. If you decline, you only decline for yourself. The call ends when nobody is left who could
answer. **Calls** in the room list shows current calls, and each user's own calls and missed calls.

Anyone from the room can call others into a current call. People who may add members to the room can also call someone
who is not in it, unless that person is banned from the room or its rules keep them out. That person only gets into this
call. They see and hear the call and who is in it, but not the room's name, messages, thread or files. They are never
host, and cannot call others in themselves. They can leave and come back until the call ends, a host removes them or
they are banned from the room. Until they join, a host can withdraw the invitation under **Participants**. Calls in
encrypted rooms are only for members, because only members have the key. Members of a room can also copy a link to its
call. The link does not work for anyone who is not in the room.

Each call has one message in its room, which stays after the call. What people write during the call is in the thread
under that message. The thread follows the rules of the room: who can read it, how long it is kept, and encryption.
Guests of a meeting do not have access to the room, so they cannot see the thread either. In a room shared with another
Lockroom server a call has no thread, because calls stay within their own workspace.

People who are in a call have "In a call" next to their status. It does not say which call or which room, and it is not
shown for someone who appears offline.

## Background blur and noise suppression

Both run in the browser of the person who uses them, so no video or audio goes to another service. The files, about 10
MB for blur, come from your own Lockroom server and only load when someone turns it on. For this, Lockroom's content security
policy allows `wasm-unsafe-eval`. If your proxy sets its own policy, it must allow this too. Lockroom never sends unblurred
video of a user who chose blur. If the blur fails, the camera turns off.

## Rules for calls

Under **Administration → Call settings** you set where and how users can call:

- You can turn calls off completely, or only in direct messages. In rooms, you can allow them everywhere, only where a
  moderator turns them on, or nowhere. The setting of a room itself is under **Room settings**.
- A maximum number of participants, users and guests together, and a maximum length. Everyone in a call gets a warning
  five minutes before it ends.
- Who can share a screen: everyone, users but not guests, or only the host and moderators.
- From how many participants people join with the microphone off, and whether meetings can have guest links. Without
  guest links, you also cannot invite anybody from outside the room to a meeting.

If you turn calls off, current calls can still finish.

## Phone calls

If you connect a telephone exchange, phone calls also ring in Lockroom (Enterprise). See [Telephony](telephony.md).

## Calls in another meeting service

If you already have BigBlueButton or Jitsi Meet, you can use it for your calls. Lockroom then does not need its own media
server.

1. Turn on the extension under **Administration → Extensions** and fill in the URL of your server. For BigBlueButton,
   also fill in its shared secret. For Jitsi Meet, fill in the app ID and the secret if your server checks tokens.
   Without tokens, anyone who has the URL of a Jitsi room can enter it, and everyone has the same rights there.
2. Choose it as **Meeting service** under **Administration → Call settings** for all rooms, or under
   **Room settings** for one room. A room can also keep Lockroom's own calls while the others use the
   service.

Starting, ringing, joining, the message of the call and the history work as usual. The service opens in a separate
window, with the name of the person who joins. Guests of a meeting enter once they are let in. The host of the call and
moderators of the room are moderators there, if the service supports that. Recording, captions, raising hands, muting
others, layouts and the device check only work in Lockroom's own calls, so they are not shown. The window of the service
has the service's own functions.

- **Leave call** in Lockroom does not close the window of the service, and closing that window does not leave the call in
  Lockroom. Lockroom asks BigBlueButton every minute whether anyone is still there, and ends the call when everybody has left.
  Lockroom cannot ask this of Jitsi Meet. There, the call ends when everyone has left it in Lockroom, or after the maximum
  length, which is 12 hours if you did not set one.
- Lockroom does not pass on whether people join muted and who can share a screen, so set these in the service. The maximum
  number of participants applies to users who join in Lockroom, and not to guests.
- Encrypted rooms always use Lockroom's own calls.
- If the extension is turned off, calls in the rooms that use it cannot start, and Lockroom says why. If the service
  refuses or cannot be reached, you find the reason on the extension's card.

## Calls with Docker Compose

The Compose file also runs LiveKit if you start it with the `calls` profile. Browsers reach LiveKit under its own name,
for which Caddy gets a certificate. They send audio and video directly to three ports.

1. Point a second DNS name to the machine, for example `rtc.example.com`.
2. Open port 7881 (TCP) and ports 7882 and 3478 (UDP) in the machine's firewall. Behind a router, also [forward
   them](#behind-a-router) to the machine.
3. In `.env`:

   ```sh
   LIVEKIT_DOMAIN=rtc.example.com
   LIVEKIT_URL=wss://rtc.example.com
   LIVEKIT_API_URL=http://livekit:7880
   LIVEKIT_API_KEY=relay
   LIVEKIT_API_SECRET=<openssl rand -hex 32>
   ```

4. `docker compose --profile calls up -d`.

LiveKit finds the machine's public IP address automatically. Start a call from outside your network and check
**Administration → Calls** (see below). `LIVEKIT_TCP_PORT`, `LIVEKIT_UDP_PORT` and `LIVEKIT_TURN_PORT` in `.env` change
the ports if 7881, 7882 or 3478 is already in use.

To find that IP address, LiveKit asks a public STUN server each time it starts, and it does not start without an answer.
If you set the IP address yourself, LiveKit does not ask. See [Without internet](#without-internet), which also works on
a machine with internet.

### Behind a router

A machine at home or in an office usually shares one public IP address with everything else on its network, so the
router must forward calls to it:

1. Let the router always give the machine the same IP address, often called a DHCP reservation.
2. Under **Port forwarding** or **NAT**, forward 7881 (TCP), 7882 (UDP) and 3478 (UDP) to that IP address, each to the
   same port. Also forward 80 and 443 (TCP), which Lockroom and LiveKit's signalling need, unless those go [through a
   tunnel](#behind-a-tunnel).
3. Turn Wi-Fi off on a phone and [test the connection](#test-a-connection) over mobile data. Also test it once inside
   your own network.

Good to know:

- **The router's own IP address can be a shared one.** If its status page shows a different IP address than a "what is
  my IP" website does, there is something in between. That can be a second router, which then must also forward the
  ports to yours. It can also be your provider, which shares one public IP address between customers (CGNAT). Forwarding
  ports is then not enough. Ask for your own public IP address, or run LiveKit on a machine that has one.
- **LiveKit logs `could not validate external IP`** if it cannot reach itself at the public IP address. Either port 7882
  (UDP) is not forwarded yet, or your router does not let your own network reach its public IP address. LiveKit still
  announces that IP address, so calls from outside can work if the ports are open.
- **People on the same network as the machine** also use the public IP address, so their traffic goes out to the router
  and back in. Not every router can do that, and some lose part of the audio and video on the way. LiveKit's relay on
  port 3478 uses the same route, so it does not help there. If a router cannot do this, the relay does not work for
  people outside either.
- **When your public IP address changes**, LiveKit keeps announcing the old one, because it only looks it up when it
  starts. Run `docker compose --profile calls restart livekit`. If you set `LIVEKIT_NODE_IP`, change it in `.env` and
  run `docker compose --profile calls up -d` instead. Also change DNS names that point to the old IP address.
- **A VPN on the router or on the machine** can send LiveKit's traffic out through the VPN's IP address. Calls with
  people outside then fail, while chat [through a tunnel](#behind-a-tunnel) still works. Exclude the machine from the
  VPN, and restart LiveKit as above, because it may have looked up the VPN's IP address.
- Everyone in a call can find out the public IP address of your network.

### Behind a tunnel

A tunnel for websites, such as Cloudflare Tunnel, can carry LiveKit's signalling, which starts a call, but not the audio
and video.

1. Give the tunnel a second name for LiveKit, for example `rtc.example.com`, and send it to port 7880 of LiveKit. It
   must pass on WebSocket connections. The Compose file does not open that port on the machine. A tunnel that runs as a
   container in the same Docker network reaches it at `http://livekit:7880`.
2. Set `LIVEKIT_URL` to that name, such as `wss://rtc.example.com`, and leave `LIVEKIT_DOMAIN` empty.
   The other settings stay as above.
3. Ports 7881, 7882 and 3478 must still be open to the internet where LiveKit runs, even if you use the tunnel to avoid
   that. If you cannot open them, run LiveKit on a machine with a public IP address.

## Without internet

Calls also work on a network without internet access. Set up the Compose file as above, with three differences:

1. In `.env`, fill in the IP address (IPv4) at which people's computers reach this machine. It must stay the same, so
   give the machine a fixed one:

   ```sh
   LIVEKIT_NODE_IP=192.168.1.10
   ```

   Without it LiveKit does not start here, and `docker compose logs livekit` says
   `could not resolve external IP`.

2. Let your own DNS point `RELAY_DOMAIN` and `LIVEKIT_DOMAIN` to that IP address.
3. Browsers only allow the camera and microphone on HTTPS pages, and a public certificate authority cannot check a
   machine it cannot reach. Put Lockroom and LiveKit behind your own proxy with your own certificates, or use names that
   end in `.internal`, such as `chat.internal` and `rtc.internal`. Caddy then signs both with its own authority. Install
   that authority on every device, because browsers otherwise show a warning:

   ```sh
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt relay-root.crt
   ```

Browsers then only send audio and video to this machine. LiveKit's own relay is on in the Compose file. Because of this,
browsers do not ask a public STUN server for their IP address, whether or not the network has internet. Before each
release we test a call between two browsers with this Compose file on a network without internet, both directly and
through the relay. [Security and data flows](security.md#running-without-internet-access) says what else to turn off.

If you run your own LiveKit, set the same in its configuration:

```yaml
rtc:
  use_external_ip: false
  node_ip: 192.168.1.10
turn:
  enabled: true
  udp_port: 3478
  # The relay passes nothing on to private IP addresses unless they are listed: name LiveKit's own.
  allow_restricted_peer_cidrs: [192.168.1.10/32]
```

## Calls with your own LiveKit

On Kubernetes, or with a LiveKit server you already run (LiveKit's own Helm chart, or LiveKit
Cloud), set `LIVEKIT_URL` to its `wss://` URL and `LIVEKIT_API_KEY` and
`LIVEKIT_API_SECRET` to a key pair from its configuration. Without them, calls are off.

## Recording

**Recording** (Enterprise, the `call.record` permission) uses LiveKit Egress, which writes an MP4 directly to Lockroom's
bucket, so it needs the S3 storage driver. With Docker Compose, add its profile:
`docker compose --profile calls --profile recording up -d`. The recorder uses about 2 GB of memory and two processor
cores while it records. If you run your own LiveKit server, run Egress next to it and give both the same Valkey
(LiveKit's `redis` setting). If Egress reaches the bucket at a different URL than Lockroom does, set
`LIVEKIT_RECORDING_S3_ENDPOINT`. When a recording stops, Lockroom posts the file in the room, so the room's access and
retention apply to it.

Nobody is recorded unless they agree. When somebody asks for a recording, Lockroom asks everyone in the call, including
guests, to choose: **Agree**, **Listen only** or **Leave call**. The recording starts once everybody has answered, or
after 30 seconds. It does not start if others are in the call and nobody else agreed. People who have not agreed by then
can listen and watch, but the server does not let them send audio, camera or screen. They can still agree later. People
who join later are asked first. When the recording stops, everyone can speak again. People who call in by telephone
cannot answer the question. Everyone still hears them, but they are not in the recording until a host asks them aloud
and presses **They agreed**.

Under **Administration → Call settings** you set the quality of a recording (720p, 1080p, or audio only) and how long it
may last. After that time it stops and is kept, and the room gets a message about it.

## Captions and transcripts

**Captions and transcripts** (Enterprise) need a speech-to-text service that speaks the OpenAI-compatible
`/audio/transcriptions` API, set under **Settings → AI assistant and translation** (URL up to and including `/v1`,
model, key). You can host this service yourself. Anyone in a call can turn captions on. Everyone in the call then sees
"Captions on", and each person's browser sends a few seconds of their own microphone at a time to Lockroom, which passes it
to that service. Lockroom keeps the text with the call. The record of the call in the room has a **Transcript** button for
people who may read the room. If the assistant is on, Lockroom also posts a summary of the call in the room when it ends.

The service works better if it knows the language. Set it under **Administration → Call settings**, or leave it to the
service. The person who turns captions on can choose another language for that call with the button next to
**Captions**.

A recording also gets a transcript, even if captions were off or only on for a part of it. Lockroom reads the audio from
the finished recording in short pieces and sends those to the same service. The transcript then appears with the record
of the call. That text is marked **Recording** and does not show who spoke. If the service is unavailable, Lockroom retries
for about an hour, keeps what it has and then says in the room what is missing. Encrypted calls are never recorded or
transcribed.

## Call quality, firewalls and TURN

**Administration → Calls** shows current calls and past calls. For each past call you see who took part, including
guests, when it was and how long it lasted. You can search by room or name and filter by day. For a direct call you only
see the people. The page never shows what was said. Calls stay in the list as long as their room exists. People who can
see the workspace's statistics can open this page.

Below that is a list of recent calls. It shows how many people took part, how many tried and failed to connect, and the
packet loss, bitrate and round-trip time their browsers measured (each browser reports every fifteen seconds). Failed
joins and high packet loss are nearly always caused by the network between people and LiveKit, not by Lockroom.

Browsers reach LiveKit directly, so its ports must be open from wherever people are:

| Port                       | What it carries                                                  |
| -------------------------- | ---------------------------------------------------------------- |
| 443 (TCP)                  | LiveKit's signalling, as `wss://` through your reverse proxy     |
| 7882 (UDP), or a UDP range | The audio and video; the best route if it is open                |
| 7881 (TCP)                 | Audio and video over TCP if UDP is blocked; slower, but it works |
| 3478 (UDP)                 | LiveKit's own relay (TURN), which the Compose file turns on      |
| 5349 or 443 (TLS)          | The same relay over TLS, for the strictest networks              |

LiveKit must also announce an IP address people can reach: `rtc.use_external_ip: true` (the Compose file sets it) finds
its public IP address itself. If it is behind NAT, you can also set `rtc.node_ip` to the public IP (`LIVEKIT_NODE_IP` in
the Compose file).

If you run your own LiveKit, turn on its relay too. Without a relay over UDP or your own `stun_servers`, LiveKit sends
every browser in a call to public STUN servers. Calls also connect if port 3478 is closed. Only people who were let into
a call can use the relay. It does not pass anything on to private IP addresses, but it does to public ones, as every
TURN server does.

Some office and hotel networks only allow HTTPS on port 443. For those, let LiveKit's TURN server also answer over TLS,
on its own domain. Set this in LiveKit's configuration:

```yaml
turn:
  enabled: true
  domain: turn.example.com # a name that points at LiveKit
  tls_port: 5349 # or 443 when LiveKit has a public IP of its own
  udp_port: 3478
  cert_file: /certs/turn.crt
  key_file: /certs/turn.key
```

LiveKit then offers TURN to browsers automatically. You do not have to set anything in Lockroom. After you change the
network, start a test call from outside your network and check **Administration → Calls**. There should be no failed
joins, and packet loss should be a few percent at most.

### Test a connection

If calls fail for someone, ask them to open **Settings → Devices → Test your connection** on the network where it goes
wrong. Lockroom also offers the test when a call cannot connect. It tests the media server, each route in the table above,
the microphone and the camera. If something does not work, it says what they should tell you. The test does not call
anybody and does not count as a call.

**Download log** gives them a text file to send to you. It does not contain passwords or tokens, and the last part of
their own IP address is hidden.

LiveKit is sized separately from Lockroom. [Voice and video](sizing.md#voice-and-video) shows how much processor, memory
and bandwidth calls used in a measurement.
