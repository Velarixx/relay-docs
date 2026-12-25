# Relay API guide

[Documentation](README.md) › API guide

Relay has a REST API for scripts, bots and other systems. Everything the app does goes through
it. The full reference, with every route and field, is served by your Relay at `/api/docs`.

Every example below is a complete Node.js program (Node 22 or newer, no packages needed). They
are run against a real Relay by the test suite, so they keep working as Relay changes.

## Authentication

Create a **personal access token** in Relay under _Settings → API tokens_. Choose what it may do:

- `read` — see rooms, messages and people
- `write` — send messages and change rooms
- `admin` — use your administration rights (only as far as your own roles allow)

Send it on every request as `Authorization: Bearer rly_…`. Tokens never need the
`x-requested-with` header that the browser app sends. Signing out everywhere, or an
administrator doing that for you, also ends your tokens.

A **bot** is an account for an integration. An administrator creates it under
_Administration → Integrations_ and gets its token once; add the bot to the rooms it should work in.

Every example starts with this small helper. Set `RELAY_URL` to your Relay's URL and
`RELAY_TOKEN` to a token with the `read` and `write` scopes.

```js prelude
const base = process.env.RELAY_URL;
const token = process.env.RELAY_TOKEN;

/** Calls the Relay API and returns the JSON answer, or throws with Relay's error code. */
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

Messages come newest last. Ask for older ones with `before`, the `seq` of the oldest one you have.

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

Files go up as `multipart/form-data`, with an optional caption in `body`.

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

## Post from another system with an incoming webhook

An administrator creates an incoming webhook for a room under _Administration → Integrations_
(or with the API, as here, using a token with the `admin` scope). Its URL contains a secret;
anything that can make an HTTP request can post with it, no token needed.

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

Outgoing webhooks, slash commands and button clicks are sent to your system signed with the
secret you were shown when you created them. The `x-relay-signature` header looks like
`t=1700000000,v1=<hex>`: an HMAC-SHA256 of `<t>.<raw body>`. Check it, and reject old timestamps
so a captured request cannot be replayed.

```js
import { createHmac, timingSafeEqual } from 'node:crypto';

function verify(secret, header, rawBody, maxAgeSeconds = 300) {
  const parts = Object.fromEntries(header.split(',').map((p) => p.split('=')));
  const age = Math.abs(Date.now() / 1000 - Number(parts.t));
  if (!parts.t || !parts.v1 || age > maxAgeSeconds) return false;
  const expected = createHmac('sha256', secret).update(`${parts.t}.${rawBody}`).digest('hex');
  return timingSafeEqual(Buffer.from(expected), Buffer.from(parts.v1));
}

// What Relay would send:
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

An outgoing webhook is told of `message.sent`, `room.created` and `user.joined`, and of what happens in
[customer conversations](#customer-conversation-events).

## Customer conversations

Whoever the token belongs to needs the same rights as in the app. These are the requests other systems use most; what
each takes and answers is in the reference.

| Request                                                     | What it does                                             | Permission                           |
| ----------------------------------------------------------- | -------------------------------------------------------- | ------------------------------------ |
| `GET /api/v1/livechat/queue`                                | Who is waiting                                           | Answer customer conversations        |
| `POST /api/v1/livechat/conversations/{roomId}/take`         | Takes a waiting customer                                 | Answer customer conversations        |
| `POST /api/v1/rooms/{roomId}/messages`                      | Answers; with `"internal": true` only colleagues see it  | none, for who is in the conversation |
| `POST /api/v1/livechat/conversations/{roomId}/close`        | Closes a conversation, with `tags` and a `summary`       | none, for who has the conversation   |
| `GET /api/v1/livechat/all-conversations`                    | Finds conversations, also closed ones                    | See every customer conversation      |
| `GET /api/v1/livechat/contacts`                             | Finds contacts, with `q` as the words to look for        | any in customer service              |
| `POST /api/v1/livechat/contacts`                            | Adds a contact                                           | Answer customer conversations        |
| `POST /api/v1/livechat/contacts/{id}/conversations`         | Writes to a contact first                                | Start customer conversations         |
| `POST /api/v1/livechat/contacts/{id}/consents` (Enterprise) | Records that somebody agreed to be contacted, or stopped | Answer customer conversations        |
| `POST /api/v1/livechat/campaigns` (Enterprise)              | Makes a campaign with a `name`, as a draft               | Make and send campaigns              |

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
`POST /api/v1/livechat/contacts/{id}/conversations`; a `subject` is for email only:

```json
{ "channelId": "019c…", "subject": "Your order", "body": "Good news: it left our warehouse today." }
```

The answer is the conversation, with its `roomId`. Write the next messages to that room, and read what the customer
answers there or hear it through a webhook.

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

| Status and code                         | What it means                                                                |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| 403 `license_required`                  | This needs Enterprise                                                        |
| 403 `not_your_conversation`             | Somebody else has it, or nobody does: take it first                          |
| 403 `contact_blocked`                   | A blocked contact cannot be written to                                       |
| 409 `already_taken`                     | Somebody else took the customer                                              |
| 409 `channel_off`                       | The channel is off or removed                                                |
| 400 or 409 `conversation_closed`        | It is over; a customer who comes back starts a new one                       |
| 400 `tags_required`, `summary_required` | The department asks for a tag or a closing note first                        |
| 409 `translation_failed`                | The answer could not be translated, and was not sent                         |
| 409 `no_mail_server`                    | A transcript or a campaign by email needs a mail server                      |
| 409 `campaign_state`                    | A campaign cannot do that now; `status` in `details` says how it stands      |
| 429 `rate_limited`                      | Too many at once: try again after `retryAfterSeconds`, which is in `details` |

A campaign that was made this way is filled in with `PATCH /api/v1/livechat/campaigns/{id}`. The web app shows who gets
it, and sends it with **Start**. Your own service can also
[choose who gets a customer](livechat-routing.md#asking-an-outside-service),
[decide on a greeting](livechat.md#asking-another-service) or
[bring in customers of its own](livechat-channels.md#your-own-system).

### Customer conversation events

Choose these events for an outgoing webhook. Customer conversations go only to webhooks for the whole workspace, never to
those of one room.

| Event                    | When                                          | What comes with it                                                     |
| ------------------------ | --------------------------------------------- | ---------------------------------------------------------------------- |
| `livechat.opened`        | a conversation begins                         |                                                                        |
| `livechat.taken`         | an agent gets it from the queue               |                                                                        |
| `livechat.transferred`   | an agent hands it to somebody or a department | `previous`: the `agentId` and `departmentId` it had                    |
| `livechat.requeued`      | it waits again                                | `reason`: `returned`, `offline`, `unanswered`, `bot` or `agent_left`   |
| `livechat.held`          | it goes on hold                               |                                                                        |
| `livechat.resumed`       | it goes on again                              |                                                                        |
| `livechat.target_missed` | a target is missed (Enterprise)               | `clock`: `first`, `next` or `resolution`; and `dueAt`, when it was due |
| `livechat.closed`        | it is closed                                  |                                                                        |
| `livechat.rated`         | the customer gives a score                    |                                                                        |
| `livechat.message`       | the customer writes                           | `message`: its `id`, `body` and `createdAt`                            |

Each event is sent once, and carries the conversation as it stands then: its status, channel, department, agent,
contact (name, email, phone) and score, your own fields, the priority, how the identity of the customer was
verified (`verified`), and once it is closed what became of it (`outcome`).

## Answer a slash command or a button

A custom command (`/weather paris`) or a click on a card's button is a `POST` to your endpoint:

```json
{
  "type": "command",
  "command": "weather",
  "text": "paris",
  "user": { "id": "…", "username": "ada" },
  "room": { "id": "…", "name": "general" }
}
```

Answer within five seconds with JSON. For a command, `{ "text": "…", "ephemeral": false }` posts
the answer in the room; by default only the person who ran it sees it. For a click,
`{ "ephemeral": "Thanks!" }` shows a note to the person who clicked, and
`{ "update": { "text": "Approved", "embeds": [] } }` replaces the card.

## Connect an AI tool (Model Context Protocol)

Relay has a Model Context Protocol endpoint at `/api/v1/mcp`, so an AI tool that speaks the
protocol can list your rooms, read them, search them and post in them. Make a personal access
token under _Settings → API tokens_ and give the tool the URL and the token:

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

The tools are `list_rooms`, `read_messages`, `search` and `post_message`. Each runs as you,
through the same API as everything else: a token with only the `read` scope cannot post, and
the tool sees only the rooms you can read. The endpoint answers over plain HTTP POST (the
Streamable HTTP transport, without server-sent events) and keeps no session; browser sign-ins
are refused there, only tokens work.

## Errors

Errors always look like `{ "error": { "code": "…", "message": "…" } }` with a fitting HTTP status:
`401` without a valid token, `403` when it is not allowed (`token_scope` when the token lacks a
scope), `404` for things that do not exist or that you cannot see, `429` when you send too much.
