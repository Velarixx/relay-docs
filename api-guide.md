# Lockroom API guide

[Documentation](README.md) › API guide

Lockroom has a REST API for scripts, bots and other systems. The app uses the same API for everything. The full reference,
with every route and field, is on your own Lockroom at `/api/docs`.

Every example below is a complete Node.js program (Node 22 or newer, no packages needed). Our tests run them against a
real Lockroom, so they keep working when Lockroom changes.

## Authentication

Create a **personal access token** in Lockroom under _Settings → Advanced_. Choose what it may do:

- `read` — see rooms, messages and people
- `write` — send messages and change rooms
- `admin` — use your administration rights (only as far as your own roles allow)

Send it on every request as `Authorization: Bearer rly_…`. Tokens never need the `x-requested-with` header that the
browser app sends. Your tokens also end when you sign out everywhere, or when an administrator does that for you or sets
a password for you. [Tokens that end](#tokens-that-end) explains when a token expires.

A **bot** is an account for an integration. An administrator creates it under _Administration → Integrations_ and sees
its token once. Add the bot to the rooms it should work in.

Every example starts with this small helper. Set `RELAY_URL` to your Lockroom's URL and
`RELAY_TOKEN` to a token with the `read` and `write` scopes.

```js prelude
const base = process.env.RELAY_URL;
const token = process.env.RELAY_TOKEN;

/** Calls the Lockroom API and returns the JSON answer, or throws with Lockroom's error code. */
async function relay(method, path, body) {
  const res = await fetch(`${base}${path}`, {
    method,
    headers: {
      authorization: `Bearer ${token}`,
      ...(body !== undefined ? { 'content-type': 'application/json' } : {}),
    },
    body: body !== undefined ? JSON.stringify(body) : undefined,
  });
  const answer = await res.json();
  if (!res.ok) throw new Error(`${res.status} ${answer.error?.code}: ${answer.error?.message}`);
  return answer;
}

/** A name nobody has used yet, so the examples can run more than once. */
const unique = (prefix) =>
  `${prefix}-${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
```

### Confirming who you are

Lockroom never asks a personal access token or a bot to confirm who it is. A script that signs in with a username and
password works like a browser. Lockroom refuses an important change with `403` and `confirm_required` if the script last
confirmed who it is too long ago. This is after 15 minutes, unless your administrator chose another time. It applies to
nearly every change under `/api/v1/admin/`, except trials and previews, and to changes to an account, such as a new
token. Use a token for such a script, or confirm:

| Request                           | What it does                                                             |
| --------------------------------- | ------------------------------------------------------------------------ |
| `GET /api/v1/auth/confirm/ways`   | Says how this person can confirm, and for how many minutes that is valid |
| `POST /api/v1/auth/confirm`       | Confirms, with `{ "way": "password", "password": "…" }` or another way   |
| `POST /api/v1/auth/confirm/email` | Sends a code by email, for `{ "way": "email", "code": "…" }`             |
| `POST /api/v1/auth/confirm/check` | Refuses with `confirm_required` if a download at `path` needs this first |

If you use a token, they answer `session_required`.

### Tokens that end

You choose how long a token lasts when you make it. An administrator can set the longest time for the whole workspace
([Access tokens](admin-guide.md#access-tokens)). You get an email a week before a token ends, unless you made it for a
week or less. Make a new one before then and give it to your script. Lockroom refuses a token that has ended with `401`.

- **You can only make tokens in a signed-in browser.** If you use a token for a request under `/api/v1/me/tokens`, the
  answer is `session_required`. If a new token would last longer than the workspace allows, Lockroom refuses it with `400`
  and `token_too_long`. `maxDays` in the details is the maximum.
- **A bot** gets a token that lasts as long as the workspace allows. `POST /api/v1/admin/bots` and
  `POST /api/v1/admin/bots/{botId}/token` return in `expiresAt` when it ends, or `null` if it does not end. The second
  one makes a new token and ends the old one at once. The people who manage integrations get the email about it.

The requests for the tokens of all users are under [Users, access and teams](#users-access-and-teams).

## Who am I?

```js
const me = await relay('GET', '/api/v1/me');
console.log(`Signed in as @${me.username} (${me.displayName})`);
```

## Create a channel and send a message

Messages are Markdown. Mention people with `@username`.

```js
const { room } = await relay('POST', '/api/v1/rooms', {
  type: 'channel',
  name: unique('api-guide'),
  topic: 'Made by the API guide',
});
const message = await relay('POST', `/api/v1/rooms/${room.id}/messages`, {
  body: 'Hello from a **script**!',
});
console.log(`Posted message ${message.id} in #${room.name}`);
```

## Read the history, page by page

The newest message comes last. To get older messages, send `before` with the `seq` of the oldest one you have.

```js
const { room } = await relay('POST', '/api/v1/rooms', { type: 'private', name: unique('history') });
for (let i = 1; i <= 5; i++) {
  await relay('POST', `/api/v1/rooms/${room.id}/messages`, { body: `Message ${i}` });
}
let page = await relay('GET', `/api/v1/rooms/${room.id}/messages?limit=2`);
const seen = [...page.messages];
while (page.hasMore) {
  page = await relay('GET', `/api/v1/rooms/${room.id}/messages?limit=2&before=${seen[0].seq}`);
  seen.unshift(...page.messages);
}
console.log(
  seen
    .filter((m) => m.kind === 'user')
    .map((m) => m.body)
    .join(', '),
);
```

## Reply in a thread and react

```js
const { room } = await relay('POST', '/api/v1/rooms', { type: 'private', name: unique('threads') });
const question = await relay('POST', `/api/v1/rooms/${room.id}/messages`, {
  body: 'Lunch at noon?',
});
await relay('POST', `/api/v1/rooms/${room.id}/messages`, {
  body: 'Works for me',
  threadRootId: question.id,
});
await relay('POST', `/api/v1/messages/${question.id}/reactions`, { emoji: '👍' });
const thread = await relay('GET', `/api/v1/messages/${question.id}/thread`);
console.log(`${thread.messages.length} reply in the thread`);
```

## Upload a file

Upload files as `multipart/form-data`, with an optional caption in `body`.

```js
const { room } = await relay('POST', '/api/v1/rooms', { type: 'private', name: unique('files') });
const form = new FormData();
form.append('body', 'The latest numbers');
form.append('file', new Blob(['quarter,revenue\nQ1,100\n'], { type: 'text/csv' }), 'numbers.csv');
const res = await fetch(`${base}/api/v1/rooms/${room.id}/files`, {
  method: 'POST',
  headers: { authorization: `Bearer ${token}` },
  body: form,
});
if (!res.ok) throw new Error(`upload failed: ${res.status}`);
const posted = await res.json();
console.log(`Uploaded ${posted.attachments[0].name} (${posted.attachments[0].size} bytes)`);
```

If you use a [virus scanner](admin-guide.md#virus-scanner), the message appears at once, and the attachment has a
`state`: `checking`, `ready`, `held` or `infected`. Until it is `ready`, a download answers `409` with `file_checking`
or `file_held`. If the file was removed, the answer is `410` with `file_infected`.

## Post from another system with an incoming webhook

An administrator creates an incoming webhook for a room under _Administration → Integrations_ (or with the API, as here,
using a token with the `admin` scope). Its URL contains a secret. Anything that can make an HTTP request can post with
it, without a token.

Cards (`embeds`) have a title, Markdown text, a link, a colour and fields.

```js
const adminToken = process.env.RELAY_ADMIN_TOKEN;
const admin = (method, path, body) =>
  fetch(`${base}${path}`, {
    method,
    headers: { authorization: `Bearer ${adminToken}`, 'content-type': 'application/json' },
    body: JSON.stringify(body),
  }).then((r) => r.json());

const { room } = await admin('POST', '/api/v1/rooms', { type: 'channel', name: unique('deploys') });
const { url } = await admin('POST', '/api/v1/admin/webhooks/incoming', {
  roomId: room.id,
  name: 'Deploy bot',
});

// From here on, this is all the other system needs: the address.
const res = await fetch(url, {
  method: 'POST',
  headers: { 'content-type': 'application/json' },
  body: JSON.stringify({
    text: 'Deployed **v2.4** to production',
    embeds: [
      {
        title: 'Release notes',
        url: 'https://example.com/releases/2.4',
        color: '#22c55e',
        fields: [{ title: 'Duration', value: '3 minutes', short: true }],
      },
    ],
  }),
});
if (!res.ok) throw new Error(`webhook failed: ${res.status}`);
console.log('Posted through the webhook');
```

## Check an outgoing webhook's signature

Lockroom signs the outgoing webhooks, slash commands and button clicks it sends to your system. It uses the secret that you
saw when you created them. The `x-lockroom-signature` header looks like `t=1700000000,v1=<hex>`: an HMAC-SHA256 of
`<t>.<raw body>`. Check it, and reject old timestamps, so that nobody can send a captured request again.

Servers before 0.4.0 only send headers that begin with `x-relay-`, such as `x-relay-signature`. Newer ones send both.

```js
import { createHmac, timingSafeEqual } from 'node:crypto';

function verify(secret, header, rawBody, maxAgeSeconds = 300) {
  const parts = Object.fromEntries(header.split(',').map((p) => p.split('=')));
  const age = Math.abs(Date.now() / 1000 - Number(parts.t));
  if (!parts.t || !parts.v1 || age > maxAgeSeconds) return false;
  const expected = createHmac('sha256', secret).update(`${parts.t}.${rawBody}`).digest('hex');
  return timingSafeEqual(Buffer.from(expected), Buffer.from(parts.v1));
}

// What Lockroom would send:
const secret = 'whsec_example';
const body = JSON.stringify({ event: 'message.sent', message: { text: 'hi' } });
const t = Math.floor(Date.now() / 1000);
const header = `t=${t},v1=${createHmac('sha256', secret).update(`${t}.${body}`).digest('hex')}`;

console.log('valid:', verify(secret, header, body));
console.log('tampered:', verify(secret, header, body.replace('hi', 'bye')));
if (!verify(secret, header, body) || verify(secret, header, body.replace('hi', 'bye'))) {
  throw new Error('signature check is wrong');
}
```

An outgoing webhook can get the events `message.sent`, `room.created` and `user.joined`, and events from [customer
conversations](#customer-conversation-events).

## Customer conversations

The owner of the token needs the same permissions as in the app. These are the requests that other systems use most. The
reference has the input and the answer of each request.

| Request                                                     | What it does                                                     | Permission                           |
| ----------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------ |
| `GET /api/v1/livechat/queue`                                | Who is waiting                                                   | Answer customer conversations        |
| `POST /api/v1/livechat/conversations/{roomId}/take`         | Takes a waiting customer                                         | Answer customer conversations        |
| `POST /api/v1/rooms/{roomId}/messages`                      | Sends an answer. With `"internal": true`, only colleagues see it | none, if you are in the conversation |
| `POST /api/v1/livechat/conversations/{roomId}/close`        | Closes a conversation, with `tags` and a `summary`               | none, if the conversation is yours   |
| `GET /api/v1/livechat/all-conversations`                    | Finds conversations, including closed ones                       | See every customer conversation      |
| `GET /api/v1/livechat/contacts`                             | Finds contacts, with the search words in `q`                     | any in customer service              |
| `POST /api/v1/livechat/contacts`                            | Adds a contact                                                   | Answer customer conversations        |
| `POST /api/v1/livechat/contacts/{id}/conversations`         | Starts a conversation with a contact                             | Start customer conversations         |
| `POST /api/v1/livechat/contacts/{id}/consents` (Enterprise) | Records that somebody agreed to be contacted, or withdrew this   | Answer customer conversations        |
| `POST /api/v1/livechat/campaigns` (Enterprise)              | Makes a campaign with a `name`, as a draft                       | Make and send campaigns              |

This adds a contact and asks on which channels you can write to them first:

```js
const service = async (method, path, body) => {
  const res = await fetch(`${base}${path}`, {
    method,
    headers: {
      authorization: `Bearer ${process.env.RELAY_ADMIN_TOKEN}`,
      'content-type': 'application/json',
    },
    body: body && JSON.stringify(body),
  });
  const answer = await res.json();
  if (!res.ok) throw new Error(`${res.status} ${answer.error?.code}`);
  return answer;
};

const contact = await service('POST', '/api/v1/livechat/contacts', {
  name: 'Mia Jansen',
  email: `${unique('mia')}@shop.example`,
});
const { ways } = await service('GET', `/api/v1/livechat/contacts/${contact.id}/ways`);
for (const way of ways) console.log(way.name, way.channelId, way.can, way.reason ?? '');
console.log(`${contact.name} can be reached on ${ways.length} channels`);
```

`can` is `write`, `template` or `no`. Then send the first message to
`POST /api/v1/livechat/contacts/{id}/conversations`. Only use `subject` for email:

```json
{ "channelId": "019c…", "subject": "Your order", "body": "Good news: it left our warehouse today." }
```

The answer is the conversation, with its `roomId`. Send the next messages to that room. You can read the customer's
answers there or get them through a webhook.

Before a campaign may write to somebody, record what they agreed to with
`POST /api/v1/livechat/contacts/{id}/consents`. `kind` is `email`, `sms`, `whatsapp` or `extension`:

```json
{
  "kind": "email",
  "granted": true,
  "at": "2027-01-15T10:00:00Z",
  "statement": "Yes, mail me about offers.",
  "evidence": "Order form 1042"
}
```

The error codes you may have to deal with:

| Status and code                         | What it means                                                                                 |
| --------------------------------------- | --------------------------------------------------------------------------------------------- |
| 403 `license_required`                  | You need Enterprise for this                                                                  |
| 403 `not_your_conversation`             | Somebody else has the conversation, or nobody does. Take it first                             |
| 403 `contact_blocked`                   | You cannot write to a blocked contact                                                         |
| 409 `already_taken`                     | Somebody else took the customer                                                               |
| 409 `channel_off`                       | The channel is off or removed                                                                 |
| 400 or 409 `conversation_closed`        | The conversation is closed. A customer who comes back starts a new one                        |
| 400 `tags_required`, `summary_required` | The department requires a tag or a closing note first                                         |
| 409 `translation_failed`                | Lockroom could not translate the answer and did not send it                                   |
| 409 `no_mail_server`                    | You need a mail server for a transcript or a campaign by email                                |
| 409 `campaign_state`                    | This is not possible in the current status of the campaign, which is in `status` in `details` |
| 429 `rate_limited`                      | Too many requests at once. Try again after `retryAfterSeconds`, which is in `details`         |

To fill in a campaign that you made this way, use `PATCH /api/v1/livechat/campaigns/{id}`. The web app shows who gets
it. To send it, choose **Start** there. Your own service can also [choose who gets a
customer](livechat-routing.md#asking-an-outside-service), [decide on a greeting](livechat.md#asking-another-service) or
[bring in its own customers](livechat-channels.md#your-own-system).

### Customer conversation events

Choose these events for an outgoing webhook. Lockroom only sends customer conversations to webhooks for the whole
workspace, never to webhooks of one room.

| Event                    | When                                              | Extra fields                                                           |
| ------------------------ | ------------------------------------------------- | ---------------------------------------------------------------------- |
| `livechat.opened`        | a conversation begins                             |                                                                        |
| `livechat.taken`         | an agent gets it from the queue                   |                                                                        |
| `livechat.transferred`   | an agent transfers it to somebody or a department | `previous`: the `agentId` and `departmentId` from before               |
| `livechat.requeued`      | it is back in the queue                           | `reason`: `returned`, `offline`, `unanswered`, `bot` or `agent_left`   |
| `livechat.held`          | it is put on hold                                 |                                                                        |
| `livechat.resumed`       | it continues after being on hold                  |                                                                        |
| `livechat.target_missed` | a target is missed (Enterprise)                   | `clock`: `first`, `next` or `resolution`, and `dueAt`: when it was due |
| `livechat.closed`        | it is closed                                      |                                                                        |
| `livechat.rated`         | the customer gives a score                        |                                                                        |
| `livechat.message`       | the customer writes                               | `message`: its `id`, `body` and `createdAt`                            |

Lockroom sends each event once, with the conversation as it is at that moment: its status, channel, department, agent,
contact (name, email, phone) and score, your own fields, the priority, how the identity of the customer was verified
(`verified`), and the result once it is closed (`outcome`).

## Users, access and teams

A token with the `admin` scope can do the same as the pages of Administration, as far as the roles of its owner allow.
These requests need some more explanation than the reference gives:

- **Permissions in two lists.** `GET /api/v1/me` and `GET /api/v1/admin/roles` return the permissions of version 0.2.0
  in `permissions` and later ones, such as `admin.view`, in `newPermissions`. Send both when you change a role. If you
  leave out the second list, the role keeps its permissions from that list. `GET /api/v1/admin/role-choices` lists the
  roles you can give.
- **Finding people.** To write to somebody, or add them to a room, you need the permission `directory.view` or a room
  you share. Otherwise the answer is `404` and `user_not_found`. The role `bot` does not have this permission.
- **A password.** `PUT /api/v1/admin/users/{userId}/password` sets one. If you leave out `password`, Lockroom makes one and
  returns it once. With `"mustChange": false`, the person does not have to choose their own.
  `POST /api/v1/admin/users/{userId}/unlock` ends a lock.
- **Access policies** (Enterprise) are under `/api/v1/admin/access/policies`. Send the whole policy with `PUT`,
  including the `updatedAt` that you read. `policy_changed` means that somebody else changed it first. To turn a policy
  on, use `POST /api/v1/admin/access/policies/{id}/state` with `state` and, in `expect`, how many people leave and join.
  You get these numbers from `POST /api/v1/admin/access/policies/preview`. If the numbers have changed by then, nothing
  happens and the answer is `preview_changed`. A `PUT` of a policy that is on needs the same `expect`.
- **Rooms.** `PATCH /api/v1/rooms/{roomId}` with a `teamId`, and `PUT /api/v1/rooms/{roomId}/classification`, answer
  `409` and `people_would_leave` if an access policy would then apply that some people do not meet. The details say how
  many (`leave`), whether a room loses its owner (`ownerless`) and whether nobody is left (`empty`). To continue, send
  `"expect": { "leave": 3 }` with that number. `owner_would_leave` (`403`) means that an owner of the room or an
  administrator has to do it.
- **Profile fields.** `PATCH /api/v1/admin/profile-fields/{fieldId}` answers `field_has_values` if you lock a field that
  people filled in. Send `values` as `clear` or `keep`. If the answer is `people_would_lose_access`, send the number
  from that answer as `expectLost`. `choice_in_use` means that a policy uses the field and somebody has that choice.
- **Provisioning.** In the list at `GET /api/v1/admin/scim/tokens`, `mayCreate` says whether you may make a token there.

- **Place, device and files in a policy.** An access policy has a `whereRule`. It is `null`, or it has `match` (`all` or
  `any`) and, in `of`, up to 10 of `{ "kind": "network", "ranges": [...] }`, `{ "kind": "device", "trusted": "mail" }`
  and `{ "kind": "app", "values": [...] }`. Each target can have `"covers": "files"` instead of `"room"`. The `state`
  can also be `trying`. `GET /api/v1/admin/access/policies/{id}/tries` then shows whom the policy would have refused. If
  a room is closed from where the caller is, the answer is `403` and `room_closed_here`. A personal access token has no
  confirmed device and no app, so a policy that requires one refuses it.
- **Direct messages.** `POST /api/v1/dms` starts one. Lockroom can refuse this with `dm_role` or `dm_person`
  ([Errors](#errors)). You can check this first with `mayMessage` in `GET /api/v1/users/{userId}`. It is `yes`, `role`
  if a rule of the workspace does not allow it or the caller's own role does not have the permission **Start direct
  messages**, or `person` if the other person chose this. `GET /api/v1/admin/direct-roles` lists the roles that you can
  use in a rule.
- **Names and email addresses of others.** If full names are hidden, `displayName` is the username. The profile at
  `GET /api/v1/users/{userId}` only has `email` and `lastHere` if the caller may see them. `lastHere` is a date in the
  time zone of that user. It is never earlier than 31 days ago, so that date means 31 days ago or longer. `othersSee` in
  `GET /api/v1/me` says for `name`, `email` and `lastHere` whether others can see yours: `always`, `never` or `choice`.
- **Hiding your status.** Send the whole list to `PUT /api/v1/me/status-hidden-from` as `{ "userIds": ["…"] }`, with at
  most 100 IDs. `GET` returns the list. Both answer with `users`. After 30 changes in ten minutes the answer is `429`.
- **Who is online** is at `GET /api/v1/presence?ids=…`, with commas between the IDs. `ids` can be 4,000 characters long,
  which is about 100 IDs. Add `&said=true` to also get the status text of each person. If somebody hides their status
  from the caller, they are `offline` there without a status text.
- **Approved devices.** `{ "kind": "device", "trusted": "admin" }` requires a device that an administrator approved.
  `approveHelps` in a subscription says whether an approval would open the room there.
- **An outside service with a policy.** With `askService` a policy asks the service, and `serviceName` is the name of
  the policy in that service. The answer of the preview then has `service`. If `left` is above zero, Lockroom is still
  asking, so send the same request again after a moment. `silent` is the number of people for whom there was no answer.
  Include that number in `expect`. If you turn the policy on while Lockroom is still asking, the answer is `409` and
  `policy_service_asking`. Use `GET` and `PUT /api/v1/admin/access/service` to set up the service itself.
- **A room that waits for that service.** `GET /api/v1/rooms` lists the caller's waiting rooms separately, in `waiting`,
  and such a subscription has `awaitsAnswer`. The caller can only read the name of the room.
- **Workspace marking** (Enterprise): set it with `PUT /api/v1/admin/marking`, with `text` and `color`. Everybody can
  read it from `GET /api/v1/settings/public`, as `marking.text` and `marking.color`.
- **Devices** (Enterprise) are at `GET /api/v1/admin/devices`. `POST /api/v1/admin/sessions/{id}/end` signs one out. Use
  `POST` on `/api/v1/admin/devices/{id}/wipe` and `/api/v1/admin/devices/{id}/approve` to ask for a wipe or give an
  approval, and `DELETE` to cancel it. `own_device` and `own_device_wipe` mean that another administrator has to do it.
- **The keys of the server**, for the rules of the mobile app: `GET /api/v1/admin/device-policy/certificate` returns the
  `host` and, in `chain`, the name and key (`pin`) of each certificate that Lockroom's own URL shows. If Lockroom cannot read
  them, `problem` says why.
- **Your own email address.** `POST /api/v1/me/email` sends a link to the new email address and
  `DELETE /api/v1/me/email` cancels the change. `field_locked` means that the workspace manages this field, and
  `email_managed` that a directory does.
- **Somebody's picture:** administrators can change it with `PUT` and `DELETE /api/v1/admin/users/{userId}/avatar`.
- **Guests.** `guest_domain` means that the email domain is not allowed for guests. With SCIM, the answer is `400` and
  `invalidValue`.
- **Guests from a room.** `GET` and `POST /api/v1/rooms/{roomId}/guest-invites` list and make invitations, and
  `DELETE /api/v1/rooms/{roomId}/guest-invites/{inviteId}` withdraws one. You need a token with the `admin` scope from
  somebody who may add people to that room. `guest_invite_no_mail` means that the workspace has no mail server.
  `invite_address_often`, `guest_invites_day` and `invite_links_day` mean that a daily limit was reached.
- **Opening an invitation.** `GET /api/v1/invites/{token}` has `room` and `confirmAddress`. If `confirmAddress` is true,
  signing up answers `invite_address_first`. Then send the email address to `POST /api/v1/invites/{token}/address`,
  which always answers `202`, whether the email address is known or not, and continue with the link in that mail.
  Somebody who is signed in accepts with `POST /api/v1/invites/{token}/accept`. The answer to a sign-up has a `roomId`
  if the invitation is for one room or one team.
- **Turning passwords off:** an owner does this with `PUT /api/v1/admin/sign-in-ways` in a browser. A personal access
  token cannot show that another way to sign in works. The requests to move people are under
  `/api/v1/admin/sign-in-moves`.
- **File rules** are under `/api/v1/admin/file-rules`. If somebody may not send a file, the answer is `403` and
  `file_rule_upload`. If they may not open it, the answer is `403` and `file_rule_download`, or `file_closed` if an
  access policy closes it. You can check first with `GET /api/v1/me/file-limits` what the caller may not do. The rules
  also apply to bots. To make an exception, add their role to `exceptRoles`.

Teams:

| Request                                             | What it does                                                                     | Who                        |
| --------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------- |
| `GET /api/v1/teams/{teamId}`                        | The team, its rooms, and in which roles people can be invited                    | People who manage the team |
| `GET /api/v1/teams/{teamId}/people`                 | Its people, 50 at a time from `offset`                                           | People who manage the team |
| `GET /api/v1/teams/{teamId}/invites`                | Open invitations. `POST` makes one                                               | People who may invite      |
| `DELETE /api/v1/teams/{teamId}/invites/{inviteId}`  | Withdraws an invitation                                                          | People who may invite      |
| `POST /api/v1/team-invites/{token}/accept`          | Joins the team with an invitation                                                | Anybody with an account    |
| `GET /api/v1/teams/{teamId}/rooms/{roomId}/preview` | Who leaves the room if it moves into the team                                    | People who may move it     |
| `POST /api/v1/teams/{teamId}/close-preview`         | What closing or opening the team does, with a `mark`                             | Manage all rooms           |
| `PUT /api/v1/admin/rooms/{teamId}/team`             | Closes or opens it with `closed` and that `mark` in `expect`. Sets `teamInvites` | Manage all rooms           |
| `GET /api/v1/teams/{teamId}/rooms/{roomId}/people`  | Who in the room can be its owner                                                 | Manage all rooms           |
| `GET /api/v1/admin/users/{userId}/reach-preview`    | What somebody leaves if they can only find their own teams                       | Manage users               |

To invite people you need a token with the `admin` scope. `PATCH /api/v1/admin/users/{userId}` with `"reach": "teams"`
limits somebody to their own teams, and `"reach": "workspace"` ends that.

Permission schemes (Enterprise), for people who manage all rooms:

| Request                                   | What it does                                                                |
| ----------------------------------------- | --------------------------------------------------------------------------- |
| `GET /api/v1/admin/schemes`               | The schemes, and the number of teams and rooms each one applies to          |
| `POST /api/v1/admin/schemes`              | Makes one, with `name`, `rules` and `makeRooms` (`members` or `moderators`) |
| `GET /api/v1/admin/schemes/{id}`          | One scheme, with the teams and rooms it was chosen for                      |
| `PUT /api/v1/admin/schemes/{id}`          | Changes it, and the rules of every room that uses it                        |
| `DELETE /api/v1/admin/schemes/{id}`       | Deletes it. `toTeam` says how many rooms now use the scheme of their team   |
| `GET /api/v1/admin/schemes/rooms`         | Finds teams and rooms by name with `q`                                      |
| `PUT /api/v1/admin/rooms/{roomId}/scheme` | Chooses the scheme of a team or a room with `schemeId`. `null` removes it   |

A room has `rulesFrom`, the name of the scheme that its rules come from, and a team also has `makeRooms`. A room or a
team has `schemeId` if a scheme was chosen for it. If you change such rules in the room itself, the answer is `409` and
`rules_from_scheme`. `scheme_name_taken` means that another scheme has that name.

[Access tokens](admin-guide.md#access-tokens) of all users, for people who may manage users:

| Request                            | What it does                                                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `GET /api/v1/admin/tokens`         | Every token that still works, its owner, when it was last used and when it ends                              |
| `POST /api/v1/admin/tokens/revoke` | Revokes up to 100 with `{ "ids": ["…"] }`, or all with `{ "all": true }`. Add `"bots": true` to include bots |
| `GET /api/v1/admin/tokens/limit`   | How many tokens last longer than the maximum that is set                                                     |
| `POST /api/v1/admin/tokens/limit`  | Also gives those tokens an end, with the `maxDays` you read, but never within 8 days                         |

`leftOut` in the answers is the number of tokens of users who have permissions that you do not have. Those do not
change. If somebody set another maximum in the meantime, the last request answers `409` and `token_limit_changed`.

Sign-in providers and applications:

- `POST /api/v1/admin/identity-providers/{providerId}/sync` returns how many people were seen, created, updated,
  deactivated and skipped. If the sync [stopped](identity.md#when-many-are-missing), the answer has `held`. Send
  `"confirm": true` to deactivate these people.
- `POST /api/v1/admin/identity-providers/read-metadata` reads the metadata of a SAML provider, and
  `POST /api/v1/admin/identity-providers/{providerId}/certificate` makes, uses or removes Lockroom's
  own certificate (`action`: `new`, `use` or `remove`).
- `POST /api/v1/admin/identity-providers/{providerId}/proxy-secret` makes the secret that a proxy needs for [client
  certificates](identity.md#client-certificates-enterprise), and returns it once. The old one stops working at once.
  Only the proxy uses `GET /api/v1/auth/certificate/{providerId}`. Scripts do not need it.
- If you delete a provider that an access policy uses, the answer is `409` and `provider_in_policy`.
- You can only test a provider or a directory in a signed-in browser, not with a token. The same applies to the requests
  under `/api/v1/admin/applications`, for [applications](sign-in-with-lockroom.md) that users sign in to with Lockroom. If you
  use a token, the answer is `session_required`.

## Decide about access with a service of your own

An [access policy](admin-guide.md#outside-policy-service) can ask your own service, with the OpenID AuthZEN
Authorization API 1.0. Lockroom sends a `POST` to `/access/v1/evaluation` under the URL you entered:

```json
{
  "subject": {
    "type": "user",
    "id": "0198f3a2-6c1e-7d44-9a55-2f0c7be81c11",
    "properties": { "Department": "Finance", "groups": ["finance-eu"], "userGroups": ["Auditors"] }
  },
  "action": { "name": "enter" },
  "resource": { "type": "access-policy", "id": "ledger" },
  "context": { "time": "2026-12-31T09:00:00.000Z" }
}
```

`subject.id` is the ID of the user in Lockroom, and `resource.id` is the name of the policy, or its **Name for the
service**. `properties` only contains what an administrator ticked: profile fields with their label as the name,
`groups` from sign-in, and `userGroups` from Lockroom. Answer with status `200` and the decision:

```json
{ "decision": true }
```

- **Only `200` with `true` is a yes, and only `200` with `false` is a no.** Everything else counts as no answer,
  including `false` with an `error` in its `context`. Use that if the service does not know the user.
- **Several users in one request.** Lockroom also sends up to 50 at a time to `/access/v1/evaluations`, in `evaluations`,
  and expects `{ "evaluations": [{ "decision": true }, …] }`, with the same number of decisions in the same order. If
  the service cannot do that, answer `404` there. Lockroom then asks one by one. Such an answer can be at most 4 MB.
- **Answer quickly.** A user who opens Lockroom waits at most two seconds for the answer. If nobody is waiting, it can take
  ten seconds.
- **Who asks.** Each request has your access token as `Authorization: Bearer`, an `x-request-id`, and an
  `x-lockroom-signature` made with the signing secret. Check the signature in the same way as for [an outgoing
  webhook](#check-an-outgoing-webhooks-signature).

## Answer a slash command or a button

For a custom command (`/weather paris`) or a click on a card's button, Lockroom sends a `POST` to your endpoint:

```json
{
  "type": "command",
  "command": "weather",
  "text": "paris",
  "user": { "id": "…", "username": "ada" },
  "room": { "id": "…", "name": "general" }
}
```

Answer within five seconds with JSON. For a command, `{ "text": "…", "ephemeral": false }` posts the answer in the room.
By default, only the person who used the command sees it. For a click, `{ "ephemeral": "Thanks!" }` shows a note to the
person who clicked, and `{ "update": { "text": "Approved", "embeds": [] } }` replaces the card.

## Connect an AI tool (Model Context Protocol)

Lockroom has a Model Context Protocol endpoint at `/api/v1/mcp`. An AI tool that supports this protocol can list your
rooms, read them, search them and post in them. Make a personal access token under _Settings → Advanced_ and give the
tool the URL and the token:

```json
{
  "mcpServers": {
    "relay": {
      "url": "https://chat.example.com/api/v1/mcp",
      "headers": { "Authorization": "Bearer rly_..." }
    }
  }
}
```

The tools are `list_rooms`, `read_messages`, `search` and `post_message`. Each tool works with your permissions, through
the same API as everything else. A token with only the `read` scope cannot post, and the AI tool only sees the rooms you
can read. The endpoint answers over plain HTTP POST (the Streamable HTTP transport, without server-sent events) and does
not keep a session. Only tokens work there, and not browser sign-ins.

## Call the API from a web page

A script on a page of another website can call Lockroom if an administrator allows that website:

1. Under **Administration → API access**, add it to **Websites that may call the API**, one per line and without a path,
   such as `https://intranet.example.com`.
2. Let the script send an access token with every request:

```html
<script type="module">
  const res = await fetch('https://chat.example.com/api/v1/me', {
    headers: { authorization: 'Bearer rly_…' },
  });
  console.log(await res.json());
</script>
```

**Everybody who opens the page can read its token.** Use the token of a bot with only the `read` scope, in rooms that
all visitors may read. If that is not enough, let the server of the website call Lockroom and keep the token there.

- **Do not use `credentials: 'include'`.** Lockroom never treats such a request as coming from the user who is signed in in
  the same browser, and the browser then does not give the answer to your script.
- **Do not send other headers** than `Authorization` and `Content-Type`. Otherwise the browser does not send the
  request.
- **If the browser shows an error about CORS**, the website is not in the list, or is written differently from how the
  browser shows it.

To show Lockroom itself in a page, see [Lockroom in your own portal](sign-in-with-lockroom.md#lockroom-in-your-own-portal).

## Too many requests

An administrator can limit the number of requests per minute ([API access](admin-guide.md#api-access)). Lockroom counts
each request for its token, then for the user, then for the IP address, and refuses it if one of these limits is
reached. For a bot, only the limits for its token and the IP address apply. The answer is `429`, with the seconds to
wait in the header `Retry-After` and in the details:

```json
{
  "error": {
    "code": "rate_limited",
    "message": "Too many requests, try again later",
    "details": { "retryAfterSeconds": 23, "limit": "token" }
  }
}
```

`limit` is `token`, `person` or `address`. Lockroom did not do anything with the request, so wait that long and send it
again:

```js
async function patiently(path) {
  for (;;) {
    const res = await fetch(`${base}${path}`, { headers: { authorization: `Bearer ${token}` } });
    if (res.status !== 429) return res.json();
    const seconds = Number(res.headers.get('retry-after') ?? 60);
    console.log(`Waiting ${seconds} seconds`);
    await new Promise((done) => setTimeout(done, seconds * 1000));
  }
}
const { username } = await patiently('/api/v1/me');
console.log(`Lockroom answered @${username}`);
```

- **What counts:** every request under `/api/`, including pictures and files. A tool call of the [Model Context
  Protocol](#connect-an-ai-tool-model-context-protocol) is one request.
- **A post to an incoming webhook** counts for the IP address it comes from.
- **What does not count:** signing in, the reference at `/api/docs`, and what messaging services send for customers.
- **Some requests have their own limit**, such as signing in. They give the same answer, without `limit`.
- **Who was refused** in the last hour is at `GET /api/v1/admin/api-limits/reached`, for people who may change the
  settings.

## Errors

Errors always look like `{ "error": { "code": "…", "message": "…" } }` with a matching HTTP status: `401` without a
valid token, `403` if it is not allowed (`token_scope` if the token does not have the right scope), `404` for things
that do not exist or that you cannot see, and `429` if you send [too many requests](#too-many-requests).

Some codes about signing in and access:

| Code                                     | Status | What it means                                                                                      |
| ---------------------------------------- | ------ | -------------------------------------------------------------------------------------------------- |
| `confirm_required`                       | 403    | You first have to [confirm who you are](#confirming-who-you-are)                                   |
| `session_required`                       | 403    | This only works in a signed-in browser                                                             |
| `account_locked`                         | 403    | Too many wrong attempts. `until` in the details says when the lock ends, or is empty               |
| `password_change_required`               | 403    | The person first has to choose another password                                                    |
| `password_weak`                          | 400    | The password does not meet a rule. The details say which one, such as `kinds` or `used_before`     |
| `directory_away`                         | 503    | Lockroom cannot reach the directory that checks the password                                       |
| `managed_elsewhere`, `sign_in_elsewhere` | 409    | You cannot set a password, because the account comes from SCIM or a sign-in provider               |
| `not_for_bots`                           | 400    | A bot does not have a password. It uses its access token                                           |
| `last_owner_inside`                      | 400    | These `rooms` need another owner before you leave the team                                         |
| `request_kept_out`                       | 409    | The person who asked to join may not enter the room, because of a policy, a level or a closed team |
| `team_closed`                            | 403    | Only people who manage all rooms can do this with a closed team                                    |
| `older_server_running`                   | 409    | A server with an older version is running next to this one                                         |
| `dm_role`                                | 403    | A rule of the workspace does not allow a direct message with these `people` (usernames)            |
| `dm_person`                              | 403    | These `people` do not want new direct messages from the caller                                     |
| `token_too_long`                         | 400    | A token can last at most `maxDays` in this workspace                                               |
