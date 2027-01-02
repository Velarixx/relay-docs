# Production checklist

[Documentation](README.md) › Production checklist

Go through this list before people rely on Lockroom. The links explain each point.

## Before you invite anyone

- [ ] Lockroom answers at its real name over HTTPS, not `localhost` ([Install](install.md)).
- [ ] `SECRET_KEY` and the database password are long random values, and `SECRET_KEY` is also stored outside the server,
      in your password manager or secret store.
- [ ] Mail works: **Administration → Email → Send test email**. Invitations, password resets
      and notification emails depend on it.
- [ ] Registration is set to what you want (open, invite only or closed) under **Administration → Registration and
      sessions**.
- [ ] Owners and admins use two-factor sign-in, and the admin role requires it
      (**Administration → Roles**; see [Identity](identity.md#two-factor-sign-in-and-sessions)).
- [ ] `PUBLIC_URL` has the name that you will keep, because passkeys belong to it ([Passkeys](identity.md#passkeys)).
- [ ] If you use your own proxy, it passes on `/oauth` and every page ([Behind a reverse
      proxy](install.md#behind-a-reverse-proxy-you-already-run)).
- [ ] Single sign-on, if you use it, works for a test account, and account creation and role mapping
      do what you expect. **Try it** shows what the provider sends ([Identity](identity.md)).

## Keeping it safe

- [ ] A daily backup runs, and copies go to another machine ([Backups](operate.md#backups)).
- [ ] You have restored one backup on another machine and signed in to it.
- [ ] The server's operating system and Docker update automatically, or someone is responsible for updating them.
- [ ] Ports other than 80 and 443 (and the call ports, if used) are closed to the internet.
- [ ] Before you set network rules, a limit per IP address or an access policy that asks for a network: Lockroom knows
      [which proxy is yours](install.md#behind-a-reverse-proxy-you-already-run). **Administration → API access** warns you
      when most sign-ins seem to come from one IP address.
- [ ] You set the longest life of access tokens, if you want a limit ([Access tokens](admin-guide.md#access-tokens)).
- [ ] `METRICS_TOKEN` is set, or `/metrics` is not reachable from outside.
- [ ] You have read [Security and data flows](security.md) and turned off the outbound connections you do not want.

## Knowing it is healthy

- [ ] Your monitoring checks `/readyz` and tells you when it stops answering.
- [ ] The Grafana dashboard (`deploy/grafana/relay-dashboard.json`) or your own monitoring shows
      request times, live connections and job runs ([Health and monitoring](operate.md#health-and-monitoring)).
- [ ] Logs are kept for as long as your policies require.
- [ ] Someone reads the notice in Administration when a new version is out, and follows the
      [upgrade guide](upgrade-guide.md).

## If you use them

- [ ] Calls: after a test call from outside your network, there are no failed joins under **Administration → Calls**
      ([Calls and meetings](calls.md)).
- [ ] Telephony: its ports are only open to the exchange, and you agreed with your provider what happens with calls to
      an emergency number ([Telephony](telephony.md#emergency-calls)).
- [ ] Livechat: the window only appears on your own sites ([Livechat](livechat.md#the-chat-window-on-your-website)).
- [ ] Mobile apps: phones trust the server's certificate. `PUSH_GATEWAY_URL` is set if people with an iPhone or iPad
      should get notifications while the app is closed. The Android app does not need it ([Apps](apps.md)). The apps are
      not in the app stores yet.
- [ ] Pinned keys for the mobile app: two keys are in the list, the private key of the spare is kept offline, and the
      person who renews the certificate knows that its key must stay the same ([Keys of the
      server](device-policy.md#keys-of-the-server)).
- [ ] Other applications: signing in with Lockroom works there for a user who is not an administrator
      ([Sign in with Lockroom](sign-in-with-lockroom.md)).
- [ ] Certificates or smart cards: a card works ([Client certificates](identity.md#client-certificates-enterprise)), and
      every proxy in front of Lockroom removes the headers `Client-Cert` and `Relay-Proxy-Secret` that a browser sends
      ([Security](security.md#client-certificates)).
- [ ] An outside policy service: you know what users see when it is unavailable ([When something Lockroom uses is
      away](operate.md#when-something-lockroom-uses-is-away)).
- [ ] Enterprise: the licence is installed and **Administration → Licence** shows the seats you
      bought ([Licensing](licensing.md)).
- [ ] More than a few hundred people: your set-up matches [Sizing](sizing.md), with two or more instances ([High
      availability](high-availability.md)).
