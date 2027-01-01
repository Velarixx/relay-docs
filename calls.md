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
without an account, who wait until a member lets them in. A meeting can repeat every day, from
Monday to Friday, every week or every month, with or without a last day. Whoever planned it and the
room's moderators can change or cancel one date or all of them. A guest is let in for one date:
from half an hour before it until two hours after its end, and asks again for the next. Guests get the same call as members:
they can mute themselves, turn their camera on, share their screen, see shared screens and who is
there, and raise a hand. Withdrawing the link takes its guests out of the call at once. Calls in encrypted rooms are encrypted
end to end with keys made from the room's own key, so neither Relay nor LiveKit can decode them;
they cannot have guests, recordings or captions.

Members can be invited to a meeting by email, all of them or some, at most 500 for one meeting.
The mail has the date and time on the reader's own clock, a link to join and a calendar file, in the
reader's language. Everyone who was invited gets another mail when the meeting or one of its dates
changes or is cancelled, and their calendar follows. Only members with a confirmed email address who
have email notifications on get these mails, and nobody does after leaving the room. When the mail
server is away, Relay tries again for an hour or two. Planning, inviting and changing meetings can
send at most 2,000 emails for one user in an hour, in at most 40 times; cancelling a whole meeting is
always possible. Whoever may not post in the room, such as someone who was muted or banned, cannot
change a meeting there or invite to it either, only cancel it. The app does
not plan meetings in encrypted rooms. One that is planned there through the API has its card,
reminders and mails like any other, but the mail and the calendar file leave out the title and the
name of the room.

People who are not in the room can be invited too: colleagues, picked by name, and anyone else by
email address. Each gets a link of their own in the mail and in the calendar file, and the same link
goes along with every later change. It opens a page outside the room, where they ask to join under
the name in the invitation, or type one if it has none. They wait there until a member lets them in, for one
date at a time. A colleague who is signed in is recognised, and is still not a member of the room;
the mail never names the room. Members see who the invitation was made for beside whoever uses it, so
a link that was passed on shows. Taking someone off the list ends their link at once, also when they
are waiting or in the call, and tells them by email. For this:

- Inviting others takes the permission **Invite others to meetings by email**, under **Roles**,
  beside being allowed to change the meeting. Users have it at first.
- It works only where meetings can have guest links, and never in an encrypted room. Turning guest
  links off stops the links of everyone who was invited this way as well; whoever is in a call then
  can finish it.
- At most 50 from outside the room for one meeting, and 100 a day for each user who invites. Someone
  can change meetings with others in them 20 times an hour.
- The audit log keeps who invited whom, and who took someone off the list.
- Relay does not say whether an email address belongs to an account.

A call in a direct or group message rings for everyone in it, on every device they are signed in
on: with a sound, in one tab only, and with a notification that stays when Relay is not on the
screen. Each user chooses that sound, or none, under **Settings → Notifications**, apart from the
sound of messages. A browser plays sound only once the page has been clicked or typed in. Whoever
paused notifications, is set to busy or is in another call sees a quiet strip with **Join**.
Declining is for oneself alone; the call ends when nobody is left who could answer. **Calls** in
the room list shows what is going on, and each user's own calls and missed calls.

Anyone from the room can call others into a call that is going on. Someone who is not in the room
can be called by whoever may add people to it, unless they are banned from the room or its rules keep them
out. They get into that call only: they see and hear the call and who is in it, but not the room's
name, messages, thread or files. They are never host, and cannot call others in themselves. They
can leave and come back until the call ends, a host removes them or they are banned from the room.
As long as someone who was called is not there, a host can withdraw the invitation under
**Participants**. Calls in encrypted rooms are for
members, because only members have the key. Members of a room can also copy a link to its call; it
does nothing for anyone who is not in the room.

Each call has one message in its room, from its start to after its end, and what is written during
the call is the thread under that message. It follows the rules of the room: who can read it, how
long it is kept, encryption. Guests of a meeting have no access to the room and so none to the
thread. In a room shared with another Relay server a call has no thread, because calls stay within
their own workspace.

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
  guest links. Without them nobody from outside the room can be invited to a meeting either.

Turning calls off does not cut anyone off: calls that are going on can finish.

## Phone calls

With a telephone exchange connected, phone calls ring in Relay as well (Enterprise): see
[Telephony](telephony.md).

## Calls in another meeting service

A workspace that already has BigBlueButton or Jitsi Meet can hold its calls there. Relay then needs
no media server of its own.

1. Turn on the extension under **Administration → Extensions** and fill in the URL of your server. For
   BigBlueButton, also fill in its shared secret. For Jitsi Meet, fill in the app ID and the secret if
   your server checks tokens. Without tokens, anyone who has the URL of a Jitsi room can go into it,
   and everyone has the same rights there.
2. Choose it as **Meeting service** under **Administration → Call settings** for all rooms, or under
   **Room settings** for one room. A room can also keep Relay's own calls while the others use the
   service.

Starting, ringing, joining, the message of the call and the history work as always. The service
opens in a window of its own, with the name of whoever joins; a guest of a meeting goes in once
they are let in. The host of the call and moderators of the room are moderators there, as far as the
service knows that. Recording, captions, raising hands, muting others, layouts and the device check
belong to Relay's own calls, so they are not shown; what the service has of its own is in its window.

- **Leave call** in Relay does not close the window of the service, and closing that window does not
  leave the call in Relay. Relay asks BigBlueButton every minute whether anyone is still there, and
  ends the call when everybody left. Jitsi Meet has no such question: the call ends when everyone
  left it in Relay, or after the maximum length, 12 hours if there is none.
- Muting on joining and who can share a screen are not passed on: set them in the service. The maximum
  number of participants holds for users who join in Relay, and not for guests.
- Encrypted rooms always use Relay's own calls.
- When the extension is turned off, calls in the rooms that use it cannot start, and Relay says why.
  When the service refuses or cannot be reached, the reason is on the extension's card.

## Calls with Docker Compose

The Compose file runs LiveKit too when started with the `calls` profile. Browsers reach it
under a name of its own, which Caddy gives a certificate, and send sound and picture to three
ports directly.

1. Point a second DNS name at the machine, for example `rtc.example.com`.
2. Open port 7881 (TCP) and ports 7882 and 3478 (UDP) in the machine's firewall. Behind a router,
   [send them on](#behind-a-router) to the machine as well.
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
and check **Administration → Calls** (see below). `LIVEKIT_TCP_PORT`, `LIVEKIT_UDP_PORT` and
`LIVEKIT_TURN_PORT` in `.env` change the ports when 7881, 7882 or 3478 is taken.

Finding that IP address takes one question to a public STUN server each time LiveKit starts, and
LiveKit does not start without an answer. Set the IP address yourself and nothing is asked: see
[Without internet](#without-internet), which works on a machine with internet too.

### Behind a router

A machine at home or in an office usually shares one public IP address with everything else on its
network, and the router has to send calls on to it:

1. Let the router always give the machine the same IP address, often called a DHCP reservation.
2. Under **Port forwarding** or **NAT**, send 7881 (TCP), 7882 (UDP) and 3478 (UDP) on to that
   IP address, each to the same port. They come beside 80 and 443 (TCP), which Relay and LiveKit's
   signalling need, unless those go [through a tunnel](#behind-a-tunnel).
3. Turn Wi-Fi off on a phone and [test the connection](#test-a-connection) over mobile data. Test it
   once inside your own network too.

Good to know:

- **The router's own IP address can be a shared one.** When its status page shows another IP address
  than a "what is my IP" website does, there is something in between. That can be a second
  router, which then has to send the ports on to yours. It can also be your provider, which
  shares one public IP address between customers (CGNAT). Sending ports on is not enough then: ask for
  a public IP address of your own, or run LiveKit on a machine that has one.
- **LiveKit logs `could not validate external IP`** when it cannot reach itself at the public IP address.
  Either port 7882 (UDP) is not sent on yet, or your router does not let your own network
  reach its public IP address. LiveKit announces that IP address all the same, so with the ports open
  calls from outside can work.
- **People on the same network as the machine** go to the public IP address too, out to the router and
  back in. Not every router can do that, and some lose part of the sound and picture on the way.
  LiveKit's relay on port 3478 takes the same way, so it does not help there. Behind a router that
  cannot do it, the relay does not work for people outside either.
- **When your public IP address changes**, LiveKit keeps announcing the old one, because it looks it
  up only when it starts. Run `docker compose --profile calls restart livekit`. If you set
  `LIVEKIT_NODE_IP`, change it in `.env` and run `docker compose --profile calls up -d` instead. DNS
  names that point at the old IP address have to change as well.
- **A VPN on the router or on the machine** can send LiveKit's traffic out through the VPN's
  IP address. Calls with people outside then fail, while chat [through a tunnel](#behind-a-tunnel)
  goes on working. Leave the machine out of the VPN, and restart LiveKit as above: it may have looked up
  the VPN's IP address.
- Everyone in a call can find out the public IP address of your network.

### Behind a tunnel

A tunnel that carries websites, such as Cloudflare Tunnel, can carry LiveKit's signalling, which
starts a call, but not the sound and picture.

1. Give the tunnel a second name for LiveKit, for example `rtc.example.com`, and send it to port 7880
   of LiveKit. It has to pass WebSocket connections on. The Compose file does not open that port on the
   machine: a tunnel that runs as a container in the same Docker network reaches it at
   `http://livekit:7880`.
2. Set `LIVEKIT_URL` to that name, such as `wss://rtc.example.com`, and leave `LIVEKIT_DOMAIN` empty.
   The other settings stay as above.
3. Ports 7881, 7882 and 3478 still have to be open to the internet where LiveKit runs, also when the
   tunnel was there to avoid that. If you cannot open them, run LiveKit on a machine with a
   public IP address.

## Without internet

Calls work on a network that has no way to the internet. Set up the Compose file as above, with
three differences:

1. In `.env`, say at which IP address (IPv4) people's computers reach this machine. It has to stay
   the same, so give the machine a fixed one:

   ```sh
   LIVEKIT_NODE_IP=192.168.1.10
   ```

   Without it LiveKit does not start here, and `docker compose logs livekit` says
   `could not resolve external IP`.

2. Let your own DNS point `RELAY_DOMAIN` and `LIVEKIT_DOMAIN` at that IP address.
3. Browsers give a camera and microphone to HTTPS pages only, and no public certificate authority
   can check a machine it cannot reach. Put Relay and LiveKit behind your own proxy with your own
   certificates, or use names that end in `.internal`, such as `chat.internal` and
   `rtc.internal`: Caddy then signs both with an authority of its own. Install that authority on
   every device, or browsers warn about it:

   ```sh
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt relay-root.crt
   ```

Browsers then send sound and picture to this machine only. LiveKit's own relay is on in the
Compose file, and that is also what keeps browsers from asking a public STUN server for their
IP address, on networks with internet as much as without. Before each release a call is made between
two browsers with this Compose file on a network that is cut off, over the direct way and through
the relay. What else to switch off is in
[Security and data flows](security.md#running-without-internet-access).

With a LiveKit of your own, set the same in its configuration:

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

**Recording** (Enterprise, the `call.record` permission) uses LiveKit Egress, which writes an MP4
straight into Relay's bucket, so it needs the S3 storage driver. With Docker Compose, add its
profile: `docker compose --profile calls --profile recording up -d`; the recorder takes about 2 GB
of memory and two processor cores while it records. With a LiveKit server of your own, run Egress
next to it and give both the same Valkey (LiveKit's `redis` setting). When Egress reaches the bucket at another
URL than Relay does, set `LIVEKIT_RECORDING_S3_ENDPOINT`. When a recording
stops, the file is posted in the room, so it follows the room's access and retention.

Nobody is recorded without having agreed. Whoever asks for a recording has everyone in the call
asked, guests too: **Agree**, **Listen only** or **Leave call**. The recording starts once all have
answered, or after 30 seconds; it does not start when others are in the call and nobody else
agreed. Whoever has not agreed by then cannot send sound, camera or screen, because the server
takes that right away, and can still listen, watch and agree later. Whoever joins later is asked
first. When the recording stops, everyone can speak again. Callers by telephone cannot answer the
question: everyone goes on hearing them, but they are not in the recording until a host asks them aloud and
presses **They agreed**.

Under **Administration → Call settings** you set how long a recording may last (it then stops and
is kept, and the room is told) and its quality: 720p, 1080p, or the sound only.

## Captions and transcripts

**Captions and transcripts** (Enterprise) need a speech-to-text service that speaks the
OpenAI-compatible `/audio/transcriptions` API, set under **Settings → AI assistant and
translation** (URL up to and including `/v1`, model, key). It can be one you host
yourself. Anyone in a call can turn captions on; everyone in it then sees "Captions on", and
each person's browser sends a few seconds of their own microphone at a time to Relay, which
passes it to that service. What was said is kept with the call: its record in the room has a
**Transcript** button for whoever may read the room. With the assistant switched on, a summary
of the call is posted in the room when it ends.

The service hears better when it knows the language. Set it under **Administration → Call
settings**, or leave it to the service; whoever turns captions on can choose another language for
that call with the button beside **Captions**.

A recording gets a transcript too, also when captions were off, or on for a part of it only. Relay
reads the sound from the finished recording in short pieces and sends those to the same service; the
transcript appears with the record of the call by itself. That text is marked **Recording**: it does
not show who spoke. When the service is away, Relay tries again for about an hour, keeps what it has
and then says in the room what is missing. Encrypted calls are never recorded or transcribed.

## Call quality, firewalls and TURN

**Administration → Calls** shows which calls are going on, and past calls with who took part,
guests included, when they were and how long they lasted. You can search by room or name and filter
by day. A direct call is shown by its people only, and nothing of what was said is there. Calls stay
in the list for as long as their room exists. The page is for whoever can see the workspace's
statistics.

Below that it lists recent calls with how many people took part, how many tried
and failed to connect, and the packet loss, bitrate and round-trip time their browsers measured
(each browser reports every fifteen seconds). Failed joins and high packet loss are nearly
always the network between people and LiveKit, not Relay.

Browsers reach LiveKit directly, so its ports must be open from wherever people are:

| Port                       | What it carries                                                |
| -------------------------- | -------------------------------------------------------------- |
| 443 (TCP)                  | LiveKit's signalling, as `wss://` through your reverse proxy   |
| 7882 (UDP), or a UDP range | The media itself; the best path when it is open                |
| 7881 (TCP)                 | Media over TCP when UDP is blocked; slower, but works          |
| 3478 (UDP)                 | LiveKit's own relay (TURN), which the Compose file switches on |
| 5349 or 443 (TLS)          | The same relay over TLS, for the strictest networks            |

LiveKit must also announce an IP address people can reach: `rtc.use_external_ip: true` (the
Compose file sets it) finds its public IP address itself, or set `rtc.node_ip` to the public IP when
it sits behind NAT (`LIVEKIT_NODE_IP` in the Compose file).

Switch the relay on for a LiveKit of your own too: one without a relay over UDP or `stun_servers`
of your own sends every browser in a call to public STUN servers. Calls also connect with port 3478
closed. Only someone let into a call can use the relay. It passes nothing on to private
IP addresses, but does to public ones, as every TURN server does.

Some office and hotel networks allow nothing but HTTPS on port 443. For those, let
LiveKit's TURN server answer with TLS as well, on its own domain, in LiveKit's configuration:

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

### Test a connection

When calls fail for someone, ask them to open **Settings → Devices → Test your connection** in the
network where it goes wrong. Relay also offers the test when a call cannot connect. It tries the
media server, each route in the table above, the microphone and the camera, and says what to tell
you about whatever does not work. Nobody is called, and the test does not count as a call.

**Download log** gives them a text file to send to you. It has no passwords or tokens in it, and the
last part of their own IP address is masked.

LiveKit is sized separately from Relay: see [Voice and video](sizing.md#voice-and-video) for how much
processor, memory and bandwidth calls took in a measurement.
