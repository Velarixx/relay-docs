# Writing an extension

An extension adds something to Relay without changing Relay itself: a slash command, a card
with buttons, messages from another system, previews for its links, customers from a service of your own. It is a folder holding a
manifest, `extension.json`, and a JavaScript module. Relay runs each extension in a process of
its own that may read only its own folder and has no network, so everything it does goes
through Relay, which checks it against what the admin allowed.

## Start one

`deploy/extensions/new-extension.mjs`, which comes with these guides, makes a starting
extension. It needs only Node 22 or later:

```sh
node deploy/extensions/new-extension.mjs hello --dir my-extensions
```

This creates `my-extensions/hello` with a manifest and a module that answers `/hello`. Start
Relay with `EXTENSIONS_DIR` set to the folder above it (`EXTENSIONS_DIR=./my-extensions`), open
**Administration → Extensions**, and turn **hello** on. Its card lists exactly what it may do.
Type `/hello` in any room.

Relay reads the folder when it starts, so restart it after changing the manifest. A change to
the module is picked up the next time the extension's process starts: turn it off and on.

## The manifest

| Field            | What it is                                                                                                                                                                                                                                                                                         |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | 2 to 32 lower case letters, digits and dashes. It names the extension's bot, `ext-<id>`.                                                                                                                                                                                                           |
| `version`        | `major.minor.patch`. A later version replaces an earlier one; nothing older is installed.                                                                                                                                                                                                          |
| `name`           | Its name per language: `en` and `nl` are required, `de`, `fr` and `es` are shown when given.                                                                                                                                                                                                       |
| `description`    | One sentence per language, shown on its card.                                                                                                                                                                                                                                                      |
| `main`           | The module to run, inside the folder. `index.js` when left out.                                                                                                                                                                                                                                    |
| `permissions`    | What it may do; see below. It gets these and nothing else.                                                                                                                                                                                                                                         |
| `hosts`          | The web hosts it may fetch from with `http`, such as `api.example.com`. `"*"` means any public host.                                                                                                                                                                                               |
| `commands`       | Up to ten slash commands, each with a `name`, a `description` and a `usage` per language.                                                                                                                                                                                                          |
| `hooks`          | `["message.created"]` to hear new messages (needs `messages.read`).                                                                                                                                                                                                                                |
| `settings`       | Fields an admin fills in on its card: `key`, `label`, `hint`, `kind` (`text`, `url` or `secret`) and `required`. Secrets are stored encrypted and never shown again.                                                                                                                               |
| `account`        | Fields a person fills in under **Settings → Advanced → Linked accounts** to link their account in the other system (needs `accounts`).                                                                                                                                                             |
| `webhooks`       | URLs that receive calls from another system (needs `webhooks`); see below.                                                                                                                                                                                                                         |
| `schedule`       | Tasks run every so many minutes: `{ "name": "poll", "everyMinutes": 15 }` (needs `schedule`).                                                                                                                                                                                                      |
| `previews`       | Links it previews: a `host`, or the host of a URL `setting`, and an optional `path` pattern (needs `previews`).                                                                                                                                                                                    |
| `meetingService` | `true` for an extension that can hold calls in another meeting service (needs `calls`, and `calls` needs this); see below.                                                                                                                                                                         |
| `channels`       | Up to three services of its own in which customers write (needs `channels`); see below.                                                                                                                                                                                                            |
| `ui`             | `composerActions`: buttons by the message box that put a command in it. `messageActions`: items in each message's menu (need `commands`). `widgetActions`: buttons in the chat on your website (need `widget`). `customerPanels`: sections beside a customer conversation (need `customers.read`). |

### Permissions

| Permission       | Lets the extension                                                                             |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| `commands`       | add its slash commands, answer clicks on its own cards, and add message actions                |
| `messages.read`  | hear new messages in rooms its bot was added to (never in encrypted rooms)                     |
| `messages.post`  | post messages and cards where it was used or added                                             |
| `storage`        | keep a small amount of its own data                                                            |
| `http`           | fetch from its `hosts`, and from the hosts of URL settings an admin filled in                  |
| `webhooks`       | receive calls from another system at its own URLs, checked against a secret                    |
| `schedule`       | run its tasks on their schedule                                                                |
| `accounts`       | let users link their account in the other system                                               |
| `previews`       | give the previews for links it claims                                                          |
| `calls`          | hold calls in another meeting service, which gets the name of everyone who joins               |
| `channels`       | bring in customers from another service, and get what agents answer them there                 |
| `widget`         | show customers buttons, forms and cards in the chat on your website, and get what they fill in |
| `customers.read` | learn who the customer is, for a panel beside a customer conversation                          |

An administrator agrees to these when turning the extension on. When a later version asks for more, or for other `hosts`, it goes on with what it had. What it asks for on top is on its card, and it gets that only when an administrator chooses **Allow** there. So write a new version in such a way that it still works without.

## The module

The module's default export holds a function for each thing the extension answers. Each gets
what happened and `relay`, the extension's only way to act. Each call has three seconds.

| Function          | Called when                                        | Gets                                                               | Returns                                               |
| ----------------- | -------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------- |
| `onCommand`       | someone uses one of its commands                   | `command`, `text`, `user`, `room`                                  | `{ ephemeral, text, embeds }`                         |
| `onAction`        | someone clicks a button on one of its cards        | `action` (`id`, `value`), `user`, `room`, `message`                | `{ ephemeral }` and/or `{ update: { text, embeds } }` |
| `onMessage`       | a message is posted where its bot is               | `message` (`id`, `body`, `author`, `internal`), `room`             | nothing                                               |
| `onWebhook`       | another system calls one of its URLs               | `name`, `headers`, `body`, `json`                                  | nothing, or `{ error }` for what it never takes       |
| `onSchedule`      | one of its tasks is due                            | `name`                                                             | nothing                                               |
| `onPreview`       | a message links to something it claims             | `url`                                                              | `{ title, description, siteName }` or null            |
| `onMessageAction` | someone picks its item in a message's menu         | `actionId`, `message`, `user`, `room`                              | `{ text }`, shown only to that person                 |
| `onCallStart`     | a call starts that it holds                        | `call` (`id`, `title`), `user`, `language`                         | `{ meeting }`, kept for the calls below               |
| `onCallJoin`      | someone goes into that call                        | `call`, `meeting`, `person` (`id`, `displayName`, `guest`), `host` | `{ url }` for that person                             |
| `onCallStatus`    | every minute while that call goes on               | `call`, `meeting`                                                  | `{ live, people }` or null                            |
| `onCallEnd`       | that call ended in Relay                           | `call`, `meeting`                                                  | nothing                                               |
| `onChannelSend`   | an agent answers a customer on one of its channels | `channel`, `id`, `address`, `text`, `file`, `language`             | `{ id }` or `{ error, detail }`                       |
| `onWidgetAction`  | a customer presses its button in the chat widget   | `actionId`, `conversation`, `customerId`                           | `{ text, message, dialog }`                           |
| `onWidgetForm`    | a customer sends a form it showed                  | the same, and `values`                                             | `{ text, message, dialog, errors }`                   |
| `onCustomerPanel` | an agent unfolds its panel                         | `panelId`, `conversation`, `contact`, `user`                       | `{ embeds }` or null                                  |

`user` has `id`, `username`, `displayName` and `language`; `room` has `id`, `name` and `type`.
`internal` is true for a note that agents write to each other in a customer conversation: never repeat it where the
customer reads along. `{ error }` from `onWebhook` answers the calling system with 422 and your words, so that it does not
send the same again; when the function throws, that system gets a 502 and can try later.
An `ephemeral: true` answer is seen only by the person who asked; otherwise its `text` and
`embeds` are posted in the room by the extension's bot.

What `relay` offers:

| Call                                                         | Needs           | Does                                                                |
| ------------------------------------------------------------ | --------------- | ------------------------------------------------------------------- |
| `relay.messages.post({ roomId, text, embeds })`              | `messages.post` | posts as the extension's bot                                        |
| `relay.storage.get(key)` / `set(key, value)` / `delete(key)` | `storage`       | its own data, any JSON value                                        |
| `relay.storage.swap(key, expected, value)`                   | `storage`       | sets the value only if it is still `expected`; true if it did       |
| `relay.http.get(url, headers)`                               | `http`          | `{ status, text, json() }`                                          |
| `relay.http.request({ url, method, headers, body })`         | `http`          | the same, for other methods                                         |
| `relay.settings.get()`                                       | —               | what the admin filled in, secrets included                          |
| `relay.accounts.get(userId)`                                 | `accounts`      | what that person filled in, or null                                 |
| `relay.rooms.follow(roomId)` / `unfollow(roomId)`            | `messages.post` | lets it post in a room later, from a webhook or a task              |
| `relay.channels.receive(message)`                            | `channels`      | brings in what a customer wrote in its own service                  |
| `relay.channels.status({ channel, id, status })`             | `channels`      | says what became of an answer there                                 |
| `relay.direct.open(userId)`                                  | `messages.post` | a direct message with someone who just used it, for private answers |

In a private room `relay.rooms.follow` can be refused with the error `not_let_in`, because only its owners and
moderators let somebody in. Call it before you store anything and let the error through: the person then reads that an
owner or moderator has to use the extension there once.

### URLs for other systems

Each entry in `webhooks` gets a URL, shown on the extension's card:
`https://<your Relay>/api/v1/extensions/<id>/webhooks/<name>`. Its `verify` says how Relay
checks a call is genuine before the extension sees it, using a setting as the secret:

- `{ "scheme": "hmac-sha256", "header": "x-hub-signature-256", "prefix": "sha256=", "secret": "secret" }`
  for an HMAC of the body,
- `{ "scheme": "token", "header": "x-gitlab-token", "secret": "secret" }` for a header that
  carries the secret,
- `{ "scheme": "bearer", "secret": "token" }` for `Authorization: Bearer`.

A call that fails the check is answered 401 and never reaches the extension.

### Holding calls in another service

An extension with `"meetingService": true` and the permission `calls` can be chosen for the calls
of the workspace, under **Administration → Call settings**, or of one room, under **Room
settings**. Relay keeps doing what is about the room: who may start and join, ringing, the message
of the call and the history. The service has the sound and picture, in a window of its own.

- `onCallStart` prepares the meeting. What it returns as `meeting`, up to 4 KB of JSON, comes back
  in the other three functions; nobody else sees it. When it fails, there is no call. `title` is the
  name of the workspace, because the name of a room is for its members only.
- `onCallJoin` returns the URL that lets one person in. `host` is true for whoever started the call
  and for moderators of the room. The URL has to be on one of the extension's `hosts`, or on the
  host of a URL setting that an administrator filled in, and use `https` unless that setting does
  not. Relay gives it to that person only, and never writes it down.
- `onCallStatus` says whether the meeting goes on and with how many `people`. Relay ends the call
  when it hears twice in a row that nobody is there. Leave the function out, or return null, when
  the service cannot tell: the call then ends when everyone left it in Relay, when a host ends it, or
  after the longest time a call may last (12 hours when no maximum is set).
- `onCallEnd` can end the meeting in the service.

An error that one of these throws is on the extension's card, so say what an administrator can do
about it. Whatever follows the host of a URL is left out there. Encrypted rooms always use Relay's
own calls. The extensions `bigbluebutton` and `jitsi` in Relay's `extensions` folder are examples.

### Bringing in customers from another service

With the permission `channels` an extension brings in customers who write somewhere else: in your own
app, shop or game, or in a service that Relay does not know. They land in the same queue, with the same
routing and reports as every other channel, and the answers of your agents go back the way they came.
Neither this nor what follows needs a licence.

Each entry in `channels` is one such service, up to three for each extension:

| Field            | What it is                                                                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`             | A short name of your own, which comes back in every call.                                                                                        |
| `name`           | What managers see, per language.                                                                                                                 |
| `start`          | Whom an agent may write to first: `any` customer, only one who wrote before (`known`, when left out), or nobody (`never`).                       |
| `campaigns`      | Whether messages to many customers at once may go through it. `false` when left out.                                                             |
| `freeReplyHours` | How long after the customer's last message an agent can answer, in hours. `null`, or left out: always. It does not count where `start` is `any`. |
| `files`          | Whether it can send files. `true` when left out.                                                                                                 |
| `maxText`        | The most characters in one message, 100 to 10,000. A longer answer goes out in parts. 4,000 when left out.                                       |

Turning the extension on is not enough: a manager connects the channel under **Customer conversations →
Set-up → Channels → Connect a channel**, and chooses its department there. Until then, and while the
channel is off, `receive` and `status` fail with `channel_not_connected`.

**A customer wrote.** Call `relay.channels.receive`:

| Field     | What it is                                                                                                                                                  |
| --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `channel` | The `id` from the manifest.                                                                                                                                 |
| `id`      | What tells this message from every other in that service, up to 200 characters. The same `id` twice is one message, so it is safe to send it again.         |
| `address` | Who wrote: what you need to answer them, up to 200 characters. The same `address` is the same customer, in this channel only.                               |
| `name`    | How they are called there, up to 80 characters.                                                                                                             |
| `text`    | What they wrote, up to 10,000 characters.                                                                                                                   |
| `files`   | Up to ten, each with a `name` and a `url`, and when needed a `mime` type and `headers`. Relay fetches them itself, only from hosts the extension may reach. |

It returns `{ accepted }`, which is `false` when that message was here before. Relay writes the message
down and takes it in right after. An extension may bring in 600 messages a minute. What an extension says
about a customer is not proof of who they are: Relay does not count them as verified.

**An agent answered.** Relay calls `onChannelSend` with `channel`, `id`, `address`, `text`, `file` and
`language`. It is a text, or one file with an empty `text`: `file` then has a `name`, `mime`, `size` and
a `url` that works for a day. `language` is that of the customer, or null when it is not known. It gets
no name of the agent and nothing about the contact. Return one of these:

| Answer                         | Means                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------- |
| `{ id }`                       | It was sent. `id` is its number in your service, for `relay.channels.status`; without it, ours. |
| `{ error: "unreachable" }`     | Certainly not sent, and it may work later: Relay tries again, after up to 10 minutes.           |
| `{ error: "blocked" }`         | The customer does not want messages from you.                                                   |
| `{ error: "bad_address" }`     | There is no such customer.                                                                      |
| `{ error: "window_closed" }`   | It is too long ago that they wrote.                                                             |
| `{ error: "refused", detail }` | Your service did not take it. `detail` says why; the agent reads it.                            |

When the function throws or takes longer than three seconds, nobody can tell whether the customer has the
answer. Relay then does not send it again by itself, but asks the agent. So return `unreachable` only when
nothing was sent. `relay.http.request` helps: its error begins with `not_reached` when no connection came
about, and with `not_allowed` when Relay did not call at all because the host is inside your own network and no
administrator allowed it. When the extension could not be asked, because it did not start or was busy, Relay tries
again by itself.

The `id` stays the same when an answer is tried again, so your service can leave out what it has already. When you
said that an answer did not arrive and an agent sends it once more, it comes with another `id`.

**What became of it.** Some services say later whether a message arrived. Pass that on with
`relay.channels.status({ channel, id, status, error, detail })`, with `delivered` or `failed` as `status`.

This is the module of Relay's own extension **Own system** (`http-channel`), which connects any system that
can make and answer web requests. What that system sends and gets is in
[Customer conversations](livechat-channels.md#channels-from-extensions).

To make one of your own, start from these two files. The manifest names the channel, the two settings, the
two URLs that your system calls and how those calls are signed:

<!-- game: extension.json -->

```json
{
  "id": "game",
  "version": "1.0.0",
  "name": {
    "en": "My game",
    "nl": "Mijn spel"
  },
  "description": {
    "en": "Players who write in the game reach your agents.",
    "nl": "Spelers die in het spel schrijven, komen bij je agents."
  },
  "permissions": ["channels", "http", "webhooks"],
  "channels": [
    {
      "id": "main",
      "name": {
        "en": "My game",
        "nl": "Mijn spel"
      },
      "start": "known",
      "files": true,
      "maxText": 4000
    }
  ],
  "settings": [
    {
      "key": "url",
      "kind": "url",
      "required": true,
      "label": {
        "en": "Answer URL",
        "nl": "URL voor antwoorden"
      }
    },
    {
      "key": "secret",
      "kind": "secret",
      "required": true,
      "label": {
        "en": "Shared secret",
        "nl": "Gedeeld secret"
      }
    }
  ],
  "webhooks": [
    {
      "name": "messages",
      "verify": {
        "scheme": "hmac-sha256",
        "header": "x-signature",
        "prefix": "sha256=",
        "secret": "secret"
      }
    },
    {
      "name": "status",
      "verify": {
        "scheme": "hmac-sha256",
        "header": "x-signature",
        "prefix": "sha256=",
        "secret": "secret"
      }
    }
  ]
}
```

The module is the same as that of **Own system**:

<!-- http-channel: index.js -->

```js
// Own system: customers who write in a system of the workspace's own reach its agents in Relay,
// and the answers go back there. Both directions are signed with the same secret.
import { createHmac } from 'node:crypto';
import { setTimeout as wait } from 'node:timers/promises';

const CHANNEL = 'main';
/** Relay stops an extension after three seconds; a system that is slower than this may still have it. */
const PATIENCE_MS = 2500;

const sign = (secret, body) => `sha256=${createHmac('sha256', secret).update(body).digest('hex')}`;

/** Systems number things as well, and write names of any length. */
const textOf = (value) => (['string', 'number'].includes(typeof value) ? String(value) : '');
/** At most so long, without half a character at the end. */
const cut = (value, most) => value.slice(0, most).replace(/[\uD800-\uDBFF]$/, '');

/** What Relay says of a call that it will never take, however often it is sent. */
const NEVER = /^(invalid_input|empty_message|host_not_listed)/;

const inTime = (work) =>
  Promise.race([
    work,
    wait(PATIENCE_MS).then(() => {
      throw new Error('The system did not answer in time');
    }),
  ]);

export default {
  // A customer wrote there, or an answer arrived or did not.
  async onWebhook({ name, json }, relay) {
    if (typeof json !== 'object' || json === null) return { error: 'This is not a JSON object' };
    try {
      if (name === 'status') {
        const { id, status, error, detail } = json;
        await relay.channels.status({
          channel: CHANNEL,
          id: textOf(id),
          status,
          error: error ?? undefined,
          detail: cut(textOf(detail), 2000),
        });
        return null;
      }
      const { id, from, text, files } = json;
      await relay.channels.receive({
        channel: CHANNEL,
        id: textOf(id),
        address: textOf(from?.id),
        name: cut(textOf(from?.name).trim(), 80),
        text: textOf(text),
        files: files ?? [],
      });
      return null;
    } catch (err) {
      // Anything else may go well later, and that system is told to send it again.
      if (NEVER.test(err.message)) return { error: cut(err.message, 500) };
      throw err;
    }
  },

  // An agent answered: a text, or one file with a link that works for a day.
  async onChannelSend({ id, address, text, file, language }, relay) {
    const { url, secret } = await relay.settings.get();
    if (!url || !secret) return { error: 'refused', detail: 'The card is not filled in' };
    const body = JSON.stringify({ id, to: address, text, file, language });
    let res;
    try {
      res = await inTime(
        relay.http.request({
          url,
          method: 'POST',
          headers: { 'content-type': 'application/json', 'x-signature': sign(secret, body) },
          body,
        }),
      );
    } catch (err) {
      // Nobody was there. Anything else that goes wrong leaves open whether it arrived.
      if (err.message.startsWith('not_reached')) return { error: 'unreachable' };
      // Relay itself does not call that address, for as long as no administrator allows it.
      if (/^(not_allowed|invalid_input)/.test(err.message))
        return { error: 'refused', detail: 'Relay may not call the answer URL' };
      throw err;
    }
    if (res.status >= 200 && res.status < 300) return {};
    if (res.status === 410) return { error: 'blocked' };
    if (res.status === 404) return { error: 'bad_address' };
    // It certainly did not take this one, so Relay sends it again later.
    if (res.status === 429 || res.status === 503) return { error: 'unreachable' };
    if (res.status >= 500) throw new Error(`The system answered with HTTP ${res.status}`);
    return { error: 'refused', detail: `HTTP ${res.status}` };
  },
};
```

### Buttons and forms in the chat on your website

With the permission `widget` an extension shows customers something in the chat widget: buttons above the
message box, forms, and cards with buttons in the chat itself. Relay draws all of it. An extension gives
words, never HTML.

An entry in `ui.widgetActions` is a button above the message box, from the moment a chat has begun: an `id`
and a `label` per language. The widget shows at most six, over all extensions. A press calls
`onWidgetAction` with:

- `actionId`: which button,
- `conversation`: its `roomId` and the `language` of the customer,
- `customerId`: the customer's number in your own system, only when your website
  [vouched for them](livechat.md#recognised-visitors) in this chat, and otherwise null. Never go by
  a name or an email address that somebody typed.

What comes back can have any of these:

| Field     | What happens                                                                                                 |
| --------- | ------------------------------------------------------------------------------------------------------------ |
| `text`    | Only this customer sees it, above the message box, until they hide it. Up to 2,000 characters.               |
| `message` | `{ text, embeds }`: the extension's bot says it in the chat, where the agents read it too. Up to five cards. |
| `dialog`  | Opens a form.                                                                                                |
| `errors`  | Only after a form: what is wrong with a field, by its `key`. The form stays open.                            |

A form is `{ title, submit, fields }`: a title, the word on its button, and one to eight fields. A field has a
`key`, a `label`, a `kind`, and when you want a `hint`, `required` and a first `value`.

| `kind`     | Comes back as                                                       |
| ---------- | ------------------------------------------------------------------- |
| `text`     | text of up to 500 characters                                        |
| `longtext` | text of up to 4,000 characters                                      |
| `email`    | an email address                                                    |
| `number`   | a number                                                            |
| `date`     | text such as `2027-03-14`                                           |
| `select`   | the `value` of one of its `options`, up to 50 of `{ value, label }` |
| `checkbox` | `true` or `false`; when it is `required`, only `true` is taken      |

Above every form stands which extension asks. There is no kind for passwords: Relay never asks a
customer for one. Relay checks the answers itself, and then calls `onWidgetForm` with the same things as
`onWidgetAction`, together with `values`: what was filled in, by `key`, and null for what was left empty.
A form can be sent once, within 30 minutes. When your function fails, the customer reads that it did
not work, and can send the form again.

A card of the extension in the chat can have buttons too. When a customer presses one, `onAction` is called
as usual, with `user.type` set to `visitor` and no name. It can also return a `dialog`. An extension
cannot send a customer a direct message, and cannot `follow` the customer conversation because a customer pressed something:
agents write notes to each other there. That takes somebody of the workspace who uses the extension in it. Without the permission `widget`, only the agents see
the cards of an extension.

### A panel beside a customer conversation

With the permission `customers.read` an extension shows agents something about the customer they are helping,
such as orders or a subscription. An entry in `ui.customerPanels`, of which there can be three, is a section beside the
conversation with an `id` and a `label` per language. When an agent unfolds it, `onCustomerPanel` is called with:

- `panelId`: which panel,
- `conversation`: `id`, `channel`, `department`, `status`, `tags`, `fields`, `startedAt` and a `link` to it. What was
  said in it is not there,
- `contact`: `id`, `name`, `email`, `phone`, `externalId` (the customer's number in your own system), `fields` and
  `verified`. While `verified` is false, `name` and `email` are only what somebody typed; the panel says so to the agent,
- `user`: the agent, with `id`, `username`, `displayName` and `language`. The names are null where customers are not told
  the names of agents either.

It returns `{ embeds }` with up to five cards of a `title`, `text`, `url` and `fields`, or null when there is nothing.
Buttons are left out, and `text` is shown exactly as it is, without any formatting. Relay keeps the answer for a minute, for that agent only; **Refresh** asks
again. When the extension does not answer, the panel says so, and the conversation goes on as ever.

What an extension keeps with `relay.storage` about a customer is its own: Relay does not know what is in it, and does
not remove it when a contact or a conversation is deleted. Keep as little as you can there, by the `id` of the contact
or the conversation and never by a name, and say in your own description what you keep and for how long.

## A worked example: stand-ups

This extension collects each person's stand-up note during the day with `/standup note …`,
and `/standup` posts them all in the room. It runs as a test with every Relay build, exactly as
written here.

<!-- file: extension.json -->

```json
{
  "id": "standup",
  "version": "1.0.0",
  "name": { "en": "Stand-up", "nl": "Stand-up" },
  "description": {
    "en": "Collects everyone's stand-up note and posts them together.",
    "nl": "Verzamelt ieders stand-upnotitie en plaatst ze samen."
  },
  "permissions": ["commands", "messages.post", "storage"],
  "commands": [
    {
      "name": "standup",
      "description": {
        "en": "Add your note, or post today's notes",
        "nl": "Voeg je notitie toe, of plaats die van vandaag"
      },
      "usage": { "en": "/standup [note <text>]", "nl": "/standup [note <tekst>]" }
    }
  ]
}
```

<!-- file: index.js -->

```js
// Notes are kept per room and per day, keyed by the person, until someone posts them.
const TEXT = {
  en: { saved: 'Noted.', none: 'No notes yet today.', title: 'Stand-up' },
  nl: { saved: 'Genoteerd.', none: 'Nog geen notities vandaag.', title: 'Stand-up' },
};

export default {
  async onCommand({ text, user, room }, relay) {
    const t = TEXT[user.language] ?? TEXT.en;
    const key = `notes:${room.id}:${new Date().toISOString().slice(0, 10)}`;
    const notes = (await relay.storage.get(key)) ?? {};
    const note = /^note\s+(.+)$/s.exec(text.trim());
    if (note) {
      notes[user.displayName] = note[1].trim();
      await relay.storage.set(key, notes);
      return { ephemeral: true, text: t.saved };
    }
    const lines = Object.entries(notes).map(([name, n]) => `- **${name}**: ${n}`);
    if (lines.length === 0) return { ephemeral: true, text: t.none };
    await relay.storage.delete(key);
    return { ephemeral: false, text: [`**${t.title}**`, ...lines].join('\n') };
  },
};
```

With both files in `my-extensions/standup` and the extension turned on, Ada types
`/standup note Finished the invoice export` and Charles types `/standup note Reviewing #42`.
Then `/standup` posts:

<!-- result -->

```text
**Stand-up**
- **Ada Lovelace**: Finished the invoice export
- **Charles Babbage**: Reviewing #42
```

## A second example: orders

This extension puts a shop beside the chat. Customers look up an order themselves with a button in the widget, and
agents see the last orders of the customer they are helping. The shop has two URLs of its own that answer
with JSON: `/orders/<number>` and `/customers/<email>/orders`. This example runs as a test too.

<!-- orders: extension.json -->

```json
{
  "id": "orders",
  "version": "1.0.0",
  "name": { "en": "Shop", "nl": "Winkel" },
  "description": {
    "en": "Customers look up their order in the chat, and agents see what they bought.",
    "nl": "Klanten zoeken hun bestelling op in de chat, en agents zien wat zij kochten."
  },
  "permissions": ["widget", "customers.read", "http"],
  "settings": [
    {
      "key": "shop",
      "kind": "url",
      "required": true,
      "label": { "en": "URL of the shop", "nl": "URL van de winkel" }
    },
    {
      "key": "token",
      "kind": "secret",
      "required": true,
      "label": { "en": "Token of the shop", "nl": "Token van de winkel" }
    }
  ],
  "ui": {
    "widgetActions": [
      { "id": "track", "label": { "en": "Track my order", "nl": "Volg mijn bestelling" } }
    ],
    "customerPanels": [{ "id": "orders", "label": { "en": "Orders", "nl": "Bestellingen" } }]
  }
}
```

<!-- orders: index.js -->

```js
const TEXT = {
  en: {
    title: 'Where is my order?',
    submit: 'Look it up',
    number: 'Order number',
    email: 'Email address of the order',
    unknown: 'We know no order with this number and email address.',
    order: 'Order',
    status: 'Status',
    total: 'Total',
  },
  nl: {
    title: 'Waar is mijn bestelling?',
    submit: 'Opzoeken',
    number: 'Bestelnummer',
    email: 'E-mailadres van de bestelling',
    unknown: 'We kennen geen bestelling met dit nummer en e-mailadres.',
    order: 'Bestelling',
    status: 'Status',
    total: 'Totaal',
  },
};
const words = (language) => TEXT[language] ?? TEXT.en;

/** What the shop answers, or null when it does not know it. */
async function ask(relay, path) {
  const { shop, token } = await relay.settings.get();
  const url = `${shop.replace(/\/$/, '')}/${path}`;
  const res = await relay.http.get(url, { authorization: `Bearer ${token}` });
  if (res.status === 404) return null;
  if (res.status !== 200) throw new Error(`The shop answered with HTTP ${res.status}`);
  return res.json();
}

const cardOf = (order, t) => ({
  title: `${t.order} ${order.number}`,
  url: order.url,
  fields: [
    { title: t.status, value: order.status, short: true },
    { title: t.total, value: order.total, short: true },
  ],
});

export default {
  // The button above the message box.
  onWidgetAction({ conversation }) {
    const t = words(conversation.language);
    return {
      dialog: {
        title: t.title,
        submit: t.submit,
        fields: [
          { key: 'number', label: t.number, kind: 'text', required: true },
          { key: 'email', label: t.email, kind: 'email', required: true },
        ],
      },
    };
  },

  // Both have to be right: a number alone is easy to guess.
  async onWidgetForm({ values, conversation }, relay) {
    const t = words(conversation.language);
    const order = await ask(relay, `orders/${encodeURIComponent(values.number)}`);
    if (order?.email.toLowerCase() !== values.email.toLowerCase())
      return { errors: { number: t.unknown } };
    return { message: { embeds: [cardOf(order, t)] } };
  },

  // The panel beside a conversation.
  async onCustomerPanel({ contact, user }, relay) {
    if (!contact.email) return null;
    const orders = await ask(relay, `customers/${encodeURIComponent(contact.email)}/orders`);
    return { embeds: (orders ?? []).slice(0, 5).map((one) => cardOf(one, words(user.language))) };
  },
};
```

Lisa presses **Track my order**, fills in `1001` and her email address, and reads a card with her order in the chat.
Her agent unfolds **Orders** beside the chat and sees the same order.

## Sharing an extension

An extension of your own stays in your `EXTENSIONS_DIR`; copy the folder to each Relay that
should have it. The **Catalogue** on the extensions page lists the extensions the Relay team
publishes; those are signed, and Relay installs only bundles whose signature checks out, so an
extension of your own cannot be installed from there or uploaded as a bundle.
