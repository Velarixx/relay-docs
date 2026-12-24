# Telephony

[Documentation](README.md) › Telephony

Relay can be connected to your telephone exchange, or to a provider's SIP trunk, so that phone calls
ring in Relay (Enterprise). The connection is made by LiveKit SIP: a service that runs beside
[LiveKit](calls.md) and turns telephone sound into a Relay call and back. This page is for whoever
runs the server and whoever looks after the exchange.

## What it is, and what it is not

- Relay stands **beside** an exchange or provider; it does not replace one. Numbers, desk phones,
  menus, opening hours and voicemail stay where they are.
- You need the calls of Relay itself working first ([Calls and meetings](calls.md)), an Enterprise
  licence, and an exchange or provider that offers a **SIP trunk to an IP address**.

What is not possible:

- **Signing in to a provider with a registration.** Some providers only send calls to a device that
  registers. Put an exchange or a session border controller in between that does.
- **Desk phones that register with Relay.** They stay on the exchange.
- **Taking over a call that the exchange hands to Relay with a transfer (REFER or Replaces).** Let
  the exchange send such a call to the extension number itself.
- **Fax, text messages and video** over the trunk.

### Emergency calls

Do not count on Relay for calls to 112, 911 or another emergency number. **Agree with your provider or
whoever runs the exchange how those calls go, and write down the outcome.** An emergency centre sees
the location that belongs to the line of the exchange, not where the caller is: someone who works at
home or on the road is looked for at the office. Relay does not work without power or internet
either. Make sure everyone has another telephone for emergencies, and tell them to use it.

## Ports and firewall

The exchange and this machine talk to each other directly, not through your web proxy.

| Port        | Protocol    | For                                                 |
| ----------- | ----------- | --------------------------------------------------- |
| 5060        | UDP and TCP | Setting up calls, without encryption                |
| 5061        | TCP         | Setting up calls over TLS                           |
| 10000–10099 | UDP         | The sound: each phone call takes one of these ports |

**Open them to the IP addresses of the exchange only.** The internet is searched for open SIP ports all
day, and whoever finds a way in calls expensive numbers at your cost. Relay refuses calls that are not
from your exchange and gives them no answer, but a closed port is better.

- Docker opens published ports past `ufw` and other firewalls on the machine itself. Limit them in the
  firewall in front of the machine, or in Docker's `DOCKER-USER` chain.
- With the exchange in the same private network, set `SIP_BIND` to the machine's IP address in that
  network. Nothing is then open on its public IP address.
- Going out, the machine must reach the exchange on the port you fill in, and on the UDP ports that the
  exchange uses for sound.
- LiveKit keeps the password that the exchange signs in with, readable, in the Valkey or Redis it uses.
  Never open that to other machines. The Compose file does not.

## With Docker Compose

1. Set up calls first ([Calls with Docker Compose](calls.md#calls-with-docker-compose)).
2. In `.env`, say at which IP address (IPv4) the exchange reaches this machine. In a private network that
   is the private one:

   ```sh
   SIP_ADDRESS=192.168.1.10
   ```

   Without it LiveKit SIP asks a public server for the IP address, which only works for an exchange that
   comes in over the internet. It is separate from `LIVEKIT_NODE_IP`, which is the IP address for people's
   browsers.

3. `docker compose --profile calls --profile telephony up -d`.
4. Fill in **Administration → Telephony**, as below. Users see **Telephone** in the list on the left as soon as
   the connection is turned on there.

| Setting                        | What it does                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------ |
| `SIP_PORT`, `SIP_TLS_PORT`     | Other ports than 5060 and 5061, when those are taken                                 |
| `SIP_RTP_START`, `SIP_RTP_END` | The ports for sound. Keep the range to what you need: Docker opens every one of them |
| `SIP_BIND`                     | Listens on one IP address of this machine only                                       |
| `SIP_TLS_CERT`, `SIP_TLS_KEY`  | The certificate and key of LiveKit SIP, needed for TLS; see below                    |
| `SIP_TLS_CA`                   | What signed the certificate of the exchange, when that is not a public authority     |

## With Kubernetes

Telephony needs a LiveKit server that you run yourself, with a Redis or Valkey: LiveKit SIP and
LiveKit find each other there. The Relay chart then runs LiveKit SIP:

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

There is one pod, on the network of its node, because the exchange needs one IP address to send calls to
and the sound comes in on a hundred ports. Choose the node, and open the ports on it for the exchange.
When the pod is replaced it takes no new calls, and has 30 minutes to finish those that are going on;
`sip.terminationGracePeriodSeconds` changes that. Meanwhile phone calls do not come in, so upgrade
outside opening hours. A node that is lost takes telephony with it until you point the exchange and
`sip.address` at another: this part has no standby.

## In the exchange

Make a SIP trunk to `SIP_ADDRESS`, without registration, and send to it the extension numbers or outside
numbers that belong to people in Relay. What Relay speaks:

- Sound in G.722, or G.711 (A-law or μ-law); tones as RFC 4733 (`telephone-event`).
- UDP, TCP or TLS; sound encrypted with SRTP or not.
- Numbers as your exchange writes them: extension numbers as 2 to 6 digits, others preferably with the
  country code (`+31201234567`).

Then fill in **Administration → Telephony**:

- **From Relay to the exchange**: its name or IP address, the port, and a username and password if it
  asks for them.
- **From the exchange to Relay**: the IP addresses it calls from, or a username and password that it
  signs in with. One of the two is required and both together is best. IP addresses alone are only safe
  if nobody else can send from them.
- **Check** says whether LiveKit SIP is there. Fill in a number near you and Relay calls it too, and
  hangs up as soon as it rings. That call follows the same rules as any other and is in the list of calls.

## Extension numbers from your directory

You give extension numbers under **Administration → Phone numbers**, or your directory does:

- **LDAP**: enter the attribute in the provider under **Administration → Sign-in**, for example `ipPhone`
  or `telephoneNumber`. Each sync and each sign-in brings the numbers up to date.
- **SCIM**: Relay reads `phoneNumbers` by itself, the one of type `work` first. Mobile, home, fax and pager
  numbers are passed over.

Relay understands an extension number alone (`4101`), one behind a number (`+31201234567;ext=4101`,
`020 123 4567 x4101`), and an outside number that starts with your **Start of direct numbers**. Anything
else is passed over.

A number from the directory is changed there, not in Relay. When someone or something in Relay already has
the number, Relay leaves it alone and shows the clash above the list; once the number is free, Relay takes
it over within a minute.

## What calling may cost

Users with **Use the telephone** call colleagues and desk phones on the exchange. Numbers outside also take
**Call outside numbers**: no role has that from the start but the owner, administrators and the agents of
customer service. Under **Administration → Telephony** the rules set how far calls go:

| Rule                                     | What it does                                                                             |
| ---------------------------------------- | ---------------------------------------------------------------------------------------- |
| Countries that can be called             | Only your own from the start. Satellite and paid numbers are refused whatever you choose |
| Blocked numbers                          | By how they begin, however someone writes the number                                     |
| Outgoing calls at the same time          | For the whole workspace. Take no more than your provider allows                          |
| Longest call, calls and minutes per user | Counted over the last 24 hours. When they are used up Relay hangs up                     |
| Longest call after transfer outside      | Two outside numbers talk to each other then, and you pay for both                        |
| Emergency numbers                        | Always go through, for every user of the telephone, past every other rule                |

They hold for calling, transferring and adding a number alike, and are checked one call at a time, so two
calls at the same moment cannot share the last line. When someone reaches a limit it is in the audit log,
once a day per limit, and administrators of telephony get an email, at most one a day per user. Neither has the number in it.

Set limits at your provider too, for countries and for the amount per month: those hold when something else
goes wrong. Short numbers go to the exchange as they are, because only the exchange knows them. Relay refuses
those that it knows to be paid numbers in your country, but it does not know them all: put others, such as
1888, under blocked numbers. **Do not let the exchange give Relay an outside line after a prefix.**

What others see when you call is the direct number of the user, or the main number when they have none. Your
provider has to allow those numbers. Relay connects transfers itself: a call that was transferred outside goes
on through Relay, and shows under **Phone calls** until it is over.

## Customer service by telephone

Under **Administration → Phone numbers**, add a number of the kind for customer service and choose its
department. Whoever calls it rings all agents of that department who are available and not in a call, within
the opening hours of the department. The first to answer gets the caller.

**Outside opening hours Relay refuses the call at once and keeps nothing of it**: no missed call, and no number
to call back. Let the exchange send those calls to a voicemail or another number.

Relay finds the customer by their number, or makes a new contact. The call stands under **Customer
conversations** like any other, with how long it was. Agents write only notes there: nothing can be sent to a
telephone. A missed call has a **Call back** button, and agents can also call a customer from **Contacts**, if
they may call outside numbers. The customer then sees the customer service number. Someone who calls again
before an agent has talked with them does not stand in the queue twice.

## Meetings by telephone

Add a number of the kind for meetings under **Administration → Phone numbers**. Whoever plans a meeting can
then turn on **Joining by phone**. The meeting gets a PIN of 8 digits, which with the number stands on its card,
in the list of meetings and in the invitation email. Callers type the PIN and press #.

- The PIN works from 10 minutes before a date until 2 hours after it, for every date of a meeting that
  repeats. **Whoever has the PIN gets in**: callers are not held in a waiting room as guests are. Who calls early
  hears the others who are early, until someone starts the call.
- Others see the last two to four digits of a caller's number at most. Behind that, LiveKit gives every caller a
  code that it makes from the whole number. Someone in the call who knows how to read the code can find the
  number by trying. If that matters, have the exchange hide the numbers of who calls the meeting number.
- A host can mute callers, let them speak again and remove them. A number that was removed is refused for the
  rest of that call, but that does not keep out a person: whoever has the PIN can call from another line or hide
  their number. After removing someone who hid their number, everyone who hides it is refused. **Mute everyone**
  leaves telephones alone, because callers cannot unmute themselves.
- Callers count for the longest call and for how many can be in it.
- In a recording a caller is silent until a host asks them aloud and presses **They agreed**. In the first
  moment after a recorder or a caller comes in, before Relay has kept the two apart, a fraction of a second can
  be recorded.
- Encrypted rooms, and rooms whose calls another service holds, cannot be joined by telephone.

What LiveKit SIP decides, and Relay cannot change:

- The voice that asks for the PIN speaks English only.
- After one wrong PIN the call ends, and the caller has to call again.
- Two telephones that show the same number, or both hide it, count as one: the second takes the place of the
  first. Take that into account for an office that shows one number for all.

If you change the number for meetings, tell those who are invited: Relay does not send the emails again.

## Encryption with TLS

Without TLS, whoever is between Relay and the exchange can see who calls whom and listen in. That is
acceptable on a network of your own, not over the internet. Choose **TLS** with **Required** encryption
of the sound if the exchange can do both. Set up both directions below, also if you only call out: an
exchange may make a connection of its own to say that the other side hung up.

**From Relay to the exchange**, LiveKit SIP checks the certificate of the exchange, so it has to be valid
for the name that you filled in. Many exchanges have a certificate that they made themselves. Copy that
certificate, or the authority that signed it, to a file (PEM) on this machine and name it in
`SIP_TLS_CA`; on Kubernetes, put it under `ca.crt` in a Secret and name that in
`sip.tls.caSecretName`.

**From the exchange to Relay**, LiveKit SIP needs a certificate itself, for the name that the exchange
calls: name the files in `SIP_TLS_CERT` (with the whole chain) and `SIP_TLS_KEY`. The key file must
belong to root on this machine. During a call LiveKit SIP gives the exchange its IP address
(`SIP_ADDRESS`), so an exchange that checks the certificate may want that IP address in it too. Without
a certificate nothing answers on 5061: no calls come in over TLS, and calls that Relay made can seem to go
on after the other side hung up. Restart after renewing the certificate:

```sh
docker compose --profile calls --profile telephony up -d --force-recreate sip
```

## Phone numbers in logs

Relay writes no phone numbers in its log. LiveKit and LiveKit SIP do: the whole number of who calls and who is
called, when something goes wrong with a call. That is why both write only warnings and errors in the Compose
file, as LiveKit SIP does in the Helm chart; set the same for a LiveKit server of your own. To find a fault you
can set `SIP_LOG_LEVEL=info` in `.env` for a while: then the numbers of every call are in the log. Those logs do
not follow the number of days that Relay keeps calls, so keep them short and give few users access to them.

## Sizing

- Each phone call takes one port from the range for sound: 10000–10099 is enough for 100 at once.
- Every call is converted between the sound of the telephone and that of a browser, in both
  directions, so the processor decides how many fit. How many that is depends on the machine, and there
  is no measured figure yet: start with one free core and 256 MB of memory for small use, and watch the
  processor during your first busy days.
- One phone call needs about 100 kbit/s in each direction to the exchange, besides what the browser uses.
- LiveKit SIP belongs in the same data centre or office as LiveKit. Every step in between is delay that
  people hear.

## When it does not work

**Check** under **Administration → Telephony** says what is wrong in words. What often lies behind it:

| What you see                                       | Where to look                                                                                                                                  |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| The telephone service does not answer              | Is the profile `telephony` running, and does LiveKit SIP use the same Valkey as LiveKit? `docker compose logs sip`                             |
| A call goes on after the other side hung up        | With TLS: the exchange cannot reach port 5061, or LiveKit SIP has no certificate (`SIP_TLS_CERT`)                                              |
| The exchange does not answer                       | The port, UDP or TLS, a firewall, or a certificate that is not trusted (`SIP_TLS_CA`)                                                          |
| `sip` stops with `could not resolve external IP`   | There is no way to the internet: set `SIP_ADDRESS`                                                                                             |
| Calls ring, but there is no sound, or only one way | `SIP_ADDRESS` is not the IP address the exchange reaches this machine at, or the UDP ports are closed on one of the two sides                  |
| Calls do not come in                               | The exchange calls from another IP address than you filled in, or sends the number in another form. Its own log shows whether it got an answer |
| Calls stop after half a minute                     | The confirmation of the exchange does not arrive: a firewall or router that rewrites SIP ("SIP ALG"). Turn that off                            |
