# Telephony

[Documentation](README.md) › Telephony

You can connect Lockroom to your telephone exchange, or to a provider's SIP trunk, so that phone calls ring in Lockroom
(Enterprise). LiveKit SIP makes this connection. It is a service that runs next to [LiveKit](calls.md) and converts
telephone audio into a Lockroom call and back. This page is for the people who run the server and the people who manage the
exchange.

## What it is, and what it is not

- Lockroom works **next to** an exchange or provider and does not replace it. Numbers, desk phones, menus, opening hours
  and voicemail stay where they are.
- Lockroom's own calls must work first ([Calls and meetings](calls.md)). You also need an Enterprise licence, and an
  exchange or provider that offers a **SIP trunk to an IP address**.

What is not possible:

- **Signing in to a provider with a registration.** Some providers only send calls to a device that registers. In that
  case, put an exchange or a session border controller in between that can register.
- **Desk phones that register with Lockroom.** They stay on the exchange.
- **Taking over a call that the exchange hands to Lockroom with a transfer (REFER or Replaces).** Let the exchange itself
  send such a call to the extension number.
- **Fax, text messages and video** over the trunk.

### Emergency calls

Do not rely on Lockroom for calls to 112, 911 or another emergency number. **Agree with your provider or the people who run
the exchange how those calls are handled, and write down the outcome.** An emergency centre sees the location that
belongs to the line of the exchange, not where the caller is. If someone works at home or is travelling, help goes to
the office. Lockroom also does not work without power or internet. Make sure everyone has another telephone for
emergencies, and tell them to use it.

## Ports and firewall

The exchange and this machine talk to each other directly, not through your web proxy.

| Port        | Protocol    | For                                                |
| ----------- | ----------- | -------------------------------------------------- |
| 5060        | UDP and TCP | Setting up calls, without encryption               |
| 5061        | TCP         | Setting up calls over TLS                          |
| 10000–10099 | UDP         | The audio. Each phone call uses one of these ports |

**Only open them to the IP addresses of the exchange.** Attackers constantly search the internet for open SIP ports. If
they get in, they call expensive numbers at your cost. Lockroom refuses calls that do not come from your exchange and does
not answer them, but a closed port is better.

- Docker opens published ports even if `ufw` or another firewall on the machine itself blocks them. Limit them in the
  firewall in front of the machine, or in Docker's `DOCKER-USER` chain.
- If the exchange is in the same private network, set `SIP_BIND` to the machine's IP address in that network. No SIP
  ports are then open on its public IP address.
- For outgoing calls, the machine must be able to reach the exchange on the port you fill in, and on the UDP ports that
  the exchange uses for audio.
- LiveKit stores the password that the exchange signs in with as readable text in the Valkey or Redis it uses. Never
  open that store to other machines. The Compose file does not do this.

## With Docker Compose

1. Set up calls first ([Calls with Docker Compose](calls.md#calls-with-docker-compose)).
2. In `.env`, fill in the IP address (IPv4) at which the exchange reaches this machine. In a private network, that is
   the private one:

   ```sh
   SIP_ADDRESS=192.168.1.10
   ```

   Without it, LiveKit SIP asks a public server for the IP address, which only works if the exchange connects over the
   internet. This setting is separate from `LIVEKIT_NODE_IP`, which is the IP address for people's browsers.

3. `docker compose --profile calls --profile telephony up -d`.
4. Fill in **Administration → Telephony**, as below. Users see **Telephone** in the list on the left as soon as
   the connection is turned on there.

| Setting                        | What it does                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------ |
| `SIP_PORT`, `SIP_TLS_PORT`     | Other ports than 5060 and 5061, if those are in use                                        |
| `SIP_RTP_START`, `SIP_RTP_END` | The ports for audio. Keep the range as small as possible, because Docker opens all of them |
| `SIP_BIND`                     | Only listens on one IP address of this machine                                             |
| `SIP_TLS_CERT`, `SIP_TLS_KEY`  | The certificate and key of LiveKit SIP, needed for TLS; see below                          |
| `SIP_TLS_CA`                   | The authority that signed the certificate of the exchange, if it is not a public one       |

## With Kubernetes

Telephony needs a LiveKit server that you run yourself, with a Redis or Valkey, because LiveKit SIP and LiveKit find
each other there. The Lockroom chart then runs LiveKit SIP:

```yaml
sip:
  enabled: true
  livekitUrl: ws://livekit:7880
  redis:
    address: livekit-redis:6379
  address: 192.168.1.10
  tls:
    secretName: sip-tls
  nodeSelector:
    kubernetes.io/hostname: node-1
```

The LiveKit key pair comes from `secrets` (`LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET`). If you keep
those in a Secret of your own, give the whole configuration of LiveKit SIP in `sip.existingSecret`, under
`config.yaml`.

There is one pod, on the network of its node, because the exchange needs one IP address to send calls to and the audio
comes in on a hundred ports. Choose the node, and open the ports on it for the exchange. When the pod is replaced, it
does not accept new calls and has 30 minutes to finish current ones. You can change this with
`sip.terminationGracePeriodSeconds`. Phone calls do not come in during that time, so upgrade outside opening hours. This
part has no standby. If the node fails, telephony does not work until you point the exchange and `sip.address` to
another node.

## In the exchange

Make a SIP trunk to `SIP_ADDRESS`, without registration. Send the extension numbers or outside numbers of people in
Lockroom to it. Lockroom supports:

- Audio in G.722, or G.711 (A-law or μ-law), and tones as RFC 4733 (`telephone-event`).
- UDP, TCP or TLS, and audio with or without SRTP encryption.
- Numbers as your exchange writes them: extension numbers as 2 to 6 digits, others preferably with the country code
  (`+31201234567`).

Then fill in **Administration → Telephony**:

- **From Lockroom to the exchange**: its name or IP address, the port, and a username and password if the exchange asks for
  them.
- **From the exchange to Lockroom**: the IP addresses it calls from, or a username and password that it signs in with. You
  need at least one of the two, and both together is best. IP addresses alone are only safe if nobody else can send from
  them.
- **Check** says whether LiveKit SIP is running. If you fill in the number of a phone near you, Lockroom also calls it and
  hangs up as soon as it rings. That call follows the same rules as any other and appears in the list of calls.

## Extension numbers from your directory

You give extension numbers under **Administration → Phone numbers**, or your directory does:

- **LDAP**: enter the attribute in the provider under **Administration → Sign-in**, for example `ipPhone` or
  `telephoneNumber`. Each sync and each sign-in updates the numbers.
- **SCIM**: Lockroom reads `phoneNumbers` automatically, and looks at the one of type `work` first. It ignores mobile,
  home, fax and pager numbers.

Lockroom recognises an extension number alone (`4101`), one after a number (`+31201234567;ext=4101`, `020 123 4567 x4101`),
and an outside number that starts with your **Start of direct numbers**. It ignores everything else.

If a number comes from the directory, change it there and not in Lockroom. If someone or something in Lockroom already has the
number, Lockroom does not change it and shows the conflict above the list. Once the number is free, Lockroom assigns it within
a minute.

## What calling may cost

Users with **Use the telephone** can call colleagues and desk phones on the exchange. For outside numbers they also need
**Call outside numbers**. By default, only the owner, administrators and the agents of customer service have that
permission. You limit calls with the rules under **Administration → Telephony**:

| Rule                                     | What it does                                                                                       |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Countries that can be called             | By default only your own. Satellite and paid numbers are always refused                            |
| Blocked numbers                          | You fill in how the numbers start. It does not matter how someone writes the number                |
| Outgoing calls at the same time          | For the whole workspace. Do not choose more than your provider allows                              |
| Longest call, calls and minutes per user | Counted over the last 24 hours. Once they are used up, Lockroom hangs up                           |
| Longest call after transfer outside      | After such a transfer, two outside numbers talk to each other, and you pay for both                |
| Emergency numbers                        | These calls always go through for everyone who can use the telephone, whatever the other rules say |

The rules apply to calling, transferring and adding a number. Lockroom checks one call at a time, so two calls at the same
moment cannot both use the last line. When someone reaches a limit, this is recorded in the audit log, once a day per
limit. Administrators of telephony get an email about it, at most one a day per user. The phone number is not in the
audit log or the email.

Also set limits at your provider, for countries and for the amount per month. Those still apply if something else goes
wrong. Lockroom sends short numbers to the exchange unchanged, because only the exchange knows them. Lockroom refuses the
short numbers that it knows to be paid numbers in your country, but it does not know all of them. Add others, such as
1888, to the blocked numbers. **Do not let the exchange give Lockroom an outside line after a prefix.**

When a user calls, others see that user's direct number, or the main number if they have none. Your provider must allow
those numbers. Lockroom connects transfers itself. A call that was transferred outside still runs through Lockroom, and stays
under **Phone calls** until it is over.

## Customer service by telephone

Under **Administration → Phone numbers**, add a number of the kind for customer service and choose its department. When
somebody calls it, the phone rings for all agents of that department who are available and not in a call, within the
opening hours of the department. The first agent to answer gets the caller.

**Outside opening hours, Lockroom refuses the call at once and does not record it.** There is no missed call and no number
to call back. Let the exchange send those calls to a voicemail or another number.

Lockroom finds the customer by their number, or makes a new contact. The call appears under **Customer conversations** like
any other, with its length. Agents can only write notes there, because nothing can be sent to a telephone. A missed call
has a **Call back** button, and agents can also call a customer from **Contacts** if they may call outside numbers. The
customer then sees the customer service number. Someone who calls again before an agent has talked with them is only in
the queue once.

## Meetings by telephone

Add a number of the kind for meetings under **Administration → Phone numbers**. People who plan a meeting can then turn
on **Joining by phone**. The meeting gets a PIN of 8 digits. The number and the PIN are on its card, in the list of
meetings and in the invitation email. Callers type the PIN and press #.

- The PIN works from 10 minutes before a date until 2 hours after it, for every date of a meeting that repeats.
  **Everybody who has the PIN gets in**, because callers do not wait in a waiting room like guests do. People who call
  early hear each other until someone starts the call.
- Others see at most the last two to four digits of a caller's number. However, LiveKit also gives every caller a code
  that it makes from the whole number. Someone in the call who can read that code can find the number by trying. If that
  matters to you, let the exchange hide the numbers of people who call the meeting number.
- A host can mute callers, let them speak again and remove them. A number that was removed is refused for the rest of
  that call. That does not keep the person out, because anyone with the PIN can call from another line or hide their
  number. If a host removes someone who hid their number, everyone who hides their number is refused. **Mute everyone**
  does not mute telephones, because callers cannot unmute themselves.
- Callers count towards the maximum length of a call and the maximum number of participants.
- In a recording a caller is silent until a host asks them aloud and presses **They agreed**. Right after a recorder or
  a caller joins, before Lockroom has separated the two, a fraction of a second can be recorded.
- People cannot join by telephone in encrypted rooms, or in rooms that use another service for calls.

LiveKit SIP decides the following, and Lockroom cannot change it:

- The voice that asks for the PIN only speaks English.
- After one wrong PIN the call ends, and the caller has to call again.
- Two telephones that show the same number, or both hide it, count as one, and the second replaces the first. Keep this
  in mind if an office shows one number for everybody.

If you change the number for meetings, tell the people who are invited, because Lockroom does not send the emails again.

## Encryption with TLS

Without TLS, anyone between Lockroom and the exchange can see who calls whom and listen in. That is acceptable on your own
network, but not over the internet. Choose **TLS** with **Required** encryption of the audio if the exchange supports
both. Set up both directions below, even if you only call out, because an exchange may make its own connection to say
that the other side hung up.

**From Lockroom to the exchange**, LiveKit SIP checks the certificate of the exchange, so it must be valid for the name
that you filled in. Many exchanges have a self-signed certificate. Copy that certificate, or the authority that signed
it, to a file (PEM) on this machine and put the name of the file in `SIP_TLS_CA`. On Kubernetes, put it under `ca.crt`
in a Secret and put the name of the Secret in `sip.tls.caSecretName`.

**From the exchange to Lockroom**, LiveKit SIP needs its own certificate, for the name that the exchange calls. Put the
names of the files in `SIP_TLS_CERT` (with the whole chain) and `SIP_TLS_KEY`. The key file must belong to root on this
machine. During a call LiveKit SIP gives the exchange its IP address (`SIP_ADDRESS`), so an exchange that checks the
certificate may also need that IP address in it. Without a certificate nothing answers on 5061. Calls then do not come
in over TLS, and calls that Lockroom made can seem to continue after the other side hung up. Restart after you renew the
certificate:

```sh
docker compose --profile calls --profile telephony up -d --force-recreate sip
```

## Phone numbers in logs

Lockroom does not write phone numbers in its log. LiveKit and LiveKit SIP do. If something goes wrong with a call, they log
the whole number of the caller and of the person who is called. That is why both only write warnings and errors in the
Compose file, as LiveKit SIP does in the Helm chart. Set the same for your own LiveKit server. To find a problem, you
can set `SIP_LOG_LEVEL=info` in `.env` for a while. The numbers of every call are then in the log. The number of days
that Lockroom keeps calls does not apply to those logs, so do not keep them long and only give a few users access to them.

## Sizing

- Each phone call uses one port from the range for audio, so 10000–10099 is enough for 100 at once.
- LiveKit SIP converts the audio of every call between telephone and browser, in both directions, so the processor
  limits how many calls are possible. That number depends on the machine, and we have not measured it yet. Start with
  one free core and 256 MB of memory for small use, and watch the processor during your first busy days.
- One phone call needs about 100 kbit/s in each direction to the exchange, in addition to what the browser uses.
- Run LiveKit SIP in the same data centre or office as LiveKit. Every step in between adds delay that people hear.

## When it does not work

**Check** under **Administration → Telephony** explains what is wrong. These are common causes:

| What you see                                       | Where to look                                                                                                                                      |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| The telephone service does not answer              | Check that the profile `telephony` is running and that LiveKit SIP uses the same Valkey as LiveKit: `docker compose logs sip`                      |
| A call goes on after the other side hung up        | With TLS: the exchange cannot reach port 5061, or LiveKit SIP has no certificate (`SIP_TLS_CERT`)                                                  |
| The exchange does not answer                       | The port, UDP or TLS, a firewall, or a certificate that is not trusted (`SIP_TLS_CA`)                                                              |
| `sip` stops with `could not resolve external IP`   | There is no internet access: set `SIP_ADDRESS`                                                                                                     |
| Calls ring, but there is no sound, or only one way | `SIP_ADDRESS` is not the IP address the exchange reaches this machine at, or the UDP ports are closed on one of the two sides                      |
| Calls do not come in                               | The exchange calls from a different IP address than you filled in, or sends the number in another form. Its own log shows whether it got an answer |
| Calls stop after half a minute                     | The confirmation of the exchange does not arrive, because a firewall or router rewrites SIP ("SIP ALG"). Turn that off                             |
