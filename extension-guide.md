# Writing an extension

An extension adds something to Lockroom without changing Lockroom itself: a slash command, a card with buttons, messages from
another system, previews for its links, or customers from your own service. It is a folder with a manifest,
`extension.json`, and a JavaScript module. Lockroom runs each extension in a separate process that can only read its own
folder and has no network. Everything the extension does goes through Lockroom, and Lockroom checks whether the admin allowed
it.

## Start one

`deploy/extensions/new-extension.mjs`, which comes with these guides, makes a simple extension to start from. You only
need Node 22 or later:

```sh
node deploy/extensions/new-extension.mjs hello --dir my-extensions
```

This creates `my-extensions/hello` with a manifest and a module that answers `/hello`. Start
Lockroom with `EXTENSIONS_DIR` set to the folder above it (`EXTENSIONS_DIR=./my-extensions`), open
**Administration → Extensions**, and turn **hello** on. Its card lists exactly what it may do.
Type `/hello` in any room.

Lockroom reads the folder when it starts, so restart Lockroom after you change the manifest. After a change to the module,
turn the extension off and on. Lockroom then starts its process again with the new module.

## The manifest

| Field            | What it is                                                                                                                                                                                                                                                                                          |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | 2 to 32 lower case letters, digits and dashes. It names the extension's bot, `ext-<id>`.                                                                                                                                                                                                            |
| `version`        | `major.minor.patch`. A later version replaces an earlier one. Nothing older is installed.                                                                                                                                                                                                           |
| `name`           | Its name per language. `en` and `nl` are required, `de`, `fr` and `es` are optional.                                                                                                                                                                                                                |
| `description`    | One sentence per language, shown on its card.                                                                                                                                                                                                                                                       |
| `main`           | The module to run, inside the folder. The default is `index.js`.                                                                                                                                                                                                                                    |
| `permissions`    | What it may do. See below. It gets only these permissions.                                                                                                                                                                                                                                          |
| `hosts`          | The web hosts it may fetch from with `http`, such as `api.example.com`. `"*"` means any public host.                                                                                                                                                                                                |
| `commands`       | Up to ten slash commands, each with a `name`, a `description` and a `usage` per language.                                                                                                                                                                                                           |
| `hooks`          | `["message.created"]` to get new messages (needs `messages.read`).                                                                                                                                                                                                                                  |
| `settings`       | Fields an admin fills in on its card: `key`, `label`, `hint`, `kind` (`text`, `url` or `secret`) and `required`. Lockroom stores secrets encrypted and never shows them again.                                                                                                                      |
| `account`        | Fields a person fills in under **Settings → Advanced → Linked accounts** to link their account in the other system (needs `accounts`).                                                                                                                                                              |
| `webhooks`       | URLs that receive calls from another system (needs `webhooks`). See below.                                                                                                                                                                                                                          |
| `schedule`       | Tasks that run every number of minutes: `{ "name": "poll", "everyMinutes": 15 }` (needs `schedule`).                                                                                                                                                                                                |
| `previews`       | Links that it shows previews for: a `host`, or the host of a URL `setting`, and an optional `path` pattern (needs `previews`).                                                                                                                                                                      |
| `meetingService` | `true` for an extension that can hold calls in another meeting service (needs `calls`, and `calls` needs this). See below.                                                                                                                                                                          |
| `channels`       | Up to three of its own services in which customers write (needs `channels`). See below.                                                                                                                                                                                                             |
| `ui`             | `composerActions`: buttons at the message box that put a command in it. `messageActions`: items in each message's menu (need `commands`). `widgetActions`: buttons in the chat on your website (need `widget`). `customerPanels`: sections next to a customer conversation (need `customers.read`). |

### Permissions

| Permission       | Lets the extension                                                                             |
| ---------------- | ---------------------------------------------------------------------------------------------- |
| `commands`       | add its slash commands, answer clicks on its own cards, and add message actions                |
| `messages.read`  | get new messages in rooms its bot was added to (never in encrypted rooms)                      |
| `messages.post`  | post messages and cards where it was used or added                                             |
| `storage`        | store a small amount of its own data                                                           |
| `http`           | fetch from its `hosts`, and from the hosts of URL settings an admin filled in                  |
| `webhooks`       | receive calls from another system at its own URLs, checked against a secret                    |
| `schedule`       | run its tasks on a schedule                                                                    |
| `accounts`       | let users link their account in the other system                                               |
| `previews`       | make the previews for the links in its manifest                                                |
| `calls`          | hold calls in another meeting service, which gets the name of everyone who joins               |
| `channels`       | bring in customers from another service, and get the answers that agents send them             |
| `widget`         | show customers buttons, forms and cards in the chat on your website, and get what they fill in |
| `customers.read` | see who the customer is, for a panel next to a customer conversation                           |

An administrator agrees to these permissions when they turn the extension on. If a later version asks for more, or for
other `hosts`, it keeps working with the permissions it had. Its card shows what else it asks for, and it only gets that
if an administrator chooses **Allow** there. So make sure that a new version still works without the new permissions.

## The module

The module's default export has a function for each event that the extension handles. Each function gets the event and
`relay`. The extension can only do things through `relay`. Each call may take three seconds.

| Function          | Called when                                        | Gets                                                               | Returns                                                 |
| ----------------- | -------------------------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------- |
| `onCommand`       | someone uses one of its commands                   | `command`, `text`, `user`, `room`                                  | `{ ephemeral, text, embeds }`                           |
| `onAction`        | someone clicks a button on one of its cards        | `action` (`id`, `value`), `user`, `room`, `message`                | `{ ephemeral }` and/or `{ update: { text, embeds } }`   |
| `onMessage`       | a message is posted where its bot is               | `message` (`id`, `body`, `author`, `internal`), `room`             | nothing                                                 |
| `onWebhook`       | another system calls one of its URLs               | `name`, `headers`, `body`, `json`                                  | nothing, or `{ error }` for a call it will never accept |
| `onSchedule`      | one of its tasks is due                            | `name`                                                             | nothing                                                 |
| `onPreview`       | a message has a link from its manifest             | `url`                                                              | `{ title, description, siteName }` or null              |
| `onMessageAction` | someone chooses its item in a message's menu       | `actionId`, `message`, `user`, `room`                              | `{ text }`, shown only to that person                   |
| `onCallStart`     | a call starts in its meeting service               | `call` (`id`, `title`), `user`, `language`                         | `{ meeting }`, which the functions below get            |
| `onCallJoin`      | someone joins that call                            | `call`, `meeting`, `person` (`id`, `displayName`, `guest`), `host` | `{ url }` for that person                               |
| `onCallStatus`    | every minute during that call                      | `call`, `meeting`                                                  | `{ live, people }` or null                              |
| `onCallEnd`       | that call ended in Lockroom                        | `call`, `meeting`                                                  | nothing                                                 |
| `onChannelSend`   | an agent answers a customer on one of its channels | `channel`, `id`, `address`, `text`, `file`, `language`             | `{ id }` or `{ error, detail }`                         |
| `onWidgetAction`  | a customer clicks its button in the chat widget    | `actionId`, `conversation`, `customerId`                           | `{ text, message, dialog }`                             |
| `onWidgetForm`    | a customer sends a form it showed                  | the same, and `values`                                             | `{ text, message, dialog, errors }`                     |
| `onCustomerPanel` | an agent opens its panel                           | `panelId`, `conversation`, `contact`, `user`                       | `{ embeds }` or null                                    |

`user` has `id`, `username`, `displayName` and `language`. `room` has `id`, `name` and `type`. `internal` is true for a
note that agents write to each other in a customer conversation. Never repeat it where the customer can read it. If
`onWebhook` returns `{ error }`, the calling system gets a 422 with your text, so that it does not send the same again.
If the function throws, that system gets a 502 and can try again later. Only the person who asked sees an
`ephemeral: true` answer. Otherwise the extension's bot posts the `text` and `embeds` in the room.

What `relay` offers:

| Call                                                         | Needs           | Does                                                                      |
| ------------------------------------------------------------ | --------------- | ------------------------------------------------------------------------- |
| `relay.messages.post({ roomId, text, embeds })`              | `messages.post` | posts as the extension's bot                                              |
| `relay.storage.get(key)` / `set(key, value)` / `delete(key)` | `storage`       | reads and changes its own data, any JSON value                            |
| `relay.storage.swap(key, expected, value)`                   | `storage`       | only sets the value if it is still `expected`. Returns true if it did     |
| `relay.http.get(url, headers)`                               | `http`          | `{ status, text, json() }`                                                |
| `relay.http.request({ url, method, headers, body })`         | `http`          | the same, with other methods                                              |
| `relay.settings.get()`                                       | —               | what the admin filled in, including secrets                               |
| `relay.accounts.get(userId)`                                 | `accounts`      | what that person filled in, or null                                       |
| `relay.rooms.follow(roomId)` / `unfollow(roomId)`            | `messages.post` | lets it post in a room later, from a webhook or a task                    |
| `relay.channels.receive(message)`                            | `channels`      | brings in what a customer wrote in its own service                        |
| `relay.channels.status({ channel, id, status })`             | `channels`      | reports whether an answer arrived there                                   |
| `relay.direct.open(userId)`                                  | `messages.post` | opens a direct message with someone who just used it, for private answers |

In a private room Lockroom can refuse `relay.rooms.follow` with the error `not_let_in`, because only owners and moderators
of the room can let somebody in. Call it before you store anything, and do not catch the error. The person then sees
that an owner or moderator has to use the extension there once.

### URLs for other systems

Each entry in `webhooks` gets a URL, shown on the extension's card:
`https://<your Lockroom>/api/v1/extensions/<id>/webhooks/<name>`. `verify` says how Lockroom checks that a call is genuine
before the extension gets it, with a setting as the secret:

- `{ "scheme": "hmac-sha256", "header": "x-hub-signature-256", "prefix": "sha256=", "secret": "secret" }`
  for an HMAC of the body,
- `{ "scheme": "token", "header": "x-gitlab-token", "secret": "secret" }` for a header that contains the secret,
- `{ "scheme": "bearer", "secret": "token" }` for `Authorization: Bearer`.

If a call fails the check, Lockroom answers 401 and the extension never gets it.

### Holding calls in another service

An administrator can choose an extension with `"meetingService": true` and the permission `calls` for the calls of the
workspace, under **Administration → Call settings**, or of one room, under **Room settings**. Lockroom still takes care of
everything about the room: who may start and join, ringing, the message about the call and the history. The service
handles the audio and video, in a separate window.

- `onCallStart` prepares the meeting. The other three functions get what it returns as `meeting`, up to 4 KB of JSON.
  Nobody else sees it. If this function fails, the call does not start. `title` is the name of the workspace, because
  only members may see the name of a room.
- `onCallJoin` returns the URL that lets one person in. `host` is true for the person who started the call and for
  moderators of the room. The URL must be on one of the extension's `hosts`, or on the host of a URL setting that an
  administrator filled in, and it must use `https` unless that setting does not. Lockroom only gives the URL to that person
  and never stores it.
- `onCallStatus` says whether the meeting is still going on and with how many `people`. Lockroom ends the call if the
  answer is twice in a row that nobody is there. If the service cannot tell, leave the function out or return null. The
  call then ends when everyone left it in Lockroom, when a host ends it, or after the longest time a call may last (12
  hours if no maximum is set).
- `onCallEnd` can end the meeting in the service.

If one of these functions throws an error, it appears on the extension's card, so say what an administrator can do
about it. Lockroom leaves out everything after the host of a URL there. Encrypted rooms always use Lockroom's own calls. The
extensions `bigbluebutton` and `jitsi` in Lockroom's `extensions` folder are examples.

### Bringing in customers from another service

With the permission `channels` an extension brings in customers who write somewhere else: in your own app, shop or game,
or in a service that Lockroom does not know. They enter the same queue, with the same routing and reports as every other
channel, and your agents' answers go back to that service. You do not need a licence for this, or for the parts below.

Each entry in `channels` is one such service, up to three for each extension:

| Field            | What it is                                                                                                                                                  |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | A short name that you choose. You get it back in every call.                                                                                                |
| `name`           | What managers see, per language.                                                                                                                            |
| `start`          | Who an agent may write to first: `any` customer, only one who wrote before (`known`, the default), or nobody (`never`).                                     |
| `campaigns`      | Whether you can use it for messages to many customers at once. The default is `false`.                                                                      |
| `freeReplyHours` | How long after the customer's last message an agent can answer, in hours. With `null`, or without this field, always. It has no effect if `start` is `any`. |
| `files`          | Whether it can send files. The default is `true`.                                                                                                           |
| `maxText`        | The maximum number of characters in one message, 100 to 10,000. Lockroom sends a longer answer in parts. The default is 4,000.                              |

After you turn the extension on, a manager still has to connect the channel under **Customer conversations → Set-up →
Channels → Connect a channel**, and choose its department there. Until then, and while the channel is off, `receive` and
`status` fail with `channel_not_connected`.

**A customer wrote.** Call `relay.channels.receive`:

| Field     | What it is                                                                                                                                                          |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `channel` | The `id` from the manifest.                                                                                                                                         |
| `id`      | A unique id for this message in that service, up to 200 characters. If you send the same `id` twice, it is one message, so it is safe to send it again.             |
| `address` | Who wrote: what you need to answer them, up to 200 characters. Within this channel, the same `address` is the same customer.                                        |
| `name`    | Their name there, up to 80 characters.                                                                                                                              |
| `text`    | What they wrote, up to 10,000 characters.                                                                                                                           |
| `files`   | Up to ten, each with a `name` and a `url`, and if needed a `mime` type and `headers`. Lockroom downloads them itself, only from hosts that the extension may reach. |

It returns `{ accepted }`, which is `false` if Lockroom already had that message. Lockroom first stores the message and
processes it right after. An extension may bring in 600 messages a minute. What an extension says about a customer is
not proof of who they are, so Lockroom does not treat them as verified.

**An agent answered.** Lockroom calls `onChannelSend` with `channel`, `id`, `address`, `text`, `file` and `language`. An
answer is a text, or one file with an empty `text`. `file` then has a `name`, `mime`, `size` and a `url` that works for
a day. `language` is the customer's language, or null if it is not known. The function does not get the name of the
agent or anything about the contact. Return one of these:

| Answer                         | Means                                                                                                                  |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| `{ id }`                       | It was sent. `id` is its number in your service, for `relay.channels.status`. Without it, Lockroom's own `id` is used. |
| `{ error: "unreachable" }`     | It was certainly not sent, but it may work later. Lockroom tries again, after up to 10 minutes.                        |
| `{ error: "blocked" }`         | The customer does not want messages from you.                                                                          |
| `{ error: "bad_address" }`     | This customer does not exist.                                                                                          |
| `{ error: "window_closed" }`   | The customer's last message is too long ago.                                                                           |
| `{ error: "refused", detail }` | Your service did not accept it. `detail` says why, and the agent can read it.                                          |

If the function throws or takes longer than three seconds, Lockroom cannot know whether the customer got the answer. Lockroom
then does not send it again automatically, but asks the agent. So only return `unreachable` if nothing was sent. The
errors of `relay.http.request` help with this. An error begins with `not_reached` if there was no connection, and with
`not_allowed` if Lockroom did not call at all because the host is inside your own network and no administrator allowed it.
If Lockroom could not call the extension, because it did not start or was busy, Lockroom tries again automatically.

When Lockroom tries an answer again, the `id` stays the same, so your service can skip what it already has. If you
reported that an answer did not arrive and an agent sends it again, it has another `id`.

**Whether it arrived.** Some services say later whether a message arrived. Pass that on with
`relay.channels.status({ channel, id, status, error, detail })`, with `delivered` or `failed` as `status`.

Lockroom has its own extension for this, **Own system** (`http-channel`). It connects any system that can make and answer
web requests. [Customer conversations](livechat-channels.md#channels-from-extensions) explains what that system sends
and gets.

To make your own extension, start from these two files. The manifest contains the channel, the two settings, the two
URLs that your system calls and how those calls are signed:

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

The module is the same as the module of **Own system**:

<!-- http-channel: index.js -->

```js
// Own system: customers who write in a system of the workspace's own reach its agents in Lockroom,
// and the answers go back there. Both directions are signed with the same secret.
import { createHmac } from 'node:crypto';
import { setTimeout as wait } from 'node:timers/promises';

const CHANNEL = 'main';
/** Lockroom stops an extension after three seconds; a system that is slower than this may still have it. */
const PATIENCE_MS = 2500;

const sign = (secret, body) => `sha256=${createHmac('sha256', secret).update(body).digest('hex')}`;

/** Systems number things as well, and write names of any length. */
const textOf = (value) => (['string', 'number'].includes(typeof value) ? String(value) : '');
/** At most so long, without half a character at the end. */
const cut = (value, most) => value.slice(0, most).replace(/[\uD800-\uDBFF]$/, '');

/** What Lockroom says of a call that it will never take, however often it is sent. */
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
      // Lockroom itself does not call that address, for as long as no administrator allows it.
      if (/^(not_allowed|invalid_input)/.test(err.message))
        return { error: 'refused', detail: 'Lockroom may not call the answer URL' };
      throw err;
    }
    if (res.status >= 200 && res.status < 300) return {};
    if (res.status === 410) return { error: 'blocked' };
    if (res.status === 404) return { error: 'bad_address' };
    // It certainly did not take this one, so Lockroom sends it again later.
    if (res.status === 429 || res.status === 503) return { error: 'unreachable' };
    if (res.status >= 500) throw new Error(`The system answered with HTTP ${res.status}`);
    return { error: 'refused', detail: `HTTP ${res.status}` };
  },
};
```

### Buttons and forms in the chat on your website

With the permission `widget` an extension can show things to customers in the chat widget: buttons above the message
box, forms, and cards with buttons in the chat itself. Lockroom draws all of this. An extension only provides text, never
HTML.

An entry in `ui.widgetActions` is a button above the message box, with an `id` and a `label` per language. Customers
see it as soon as a chat has begun. The widget shows at most six buttons, from all extensions together. A click calls
`onWidgetAction` with:

- `actionId`: which button,
- `conversation`: its `roomId` and the `language` of the customer,
- `customerId`: the customer's number in your own system, but only if your website [identified
  them](livechat.md#recognised-visitors) in this chat. Otherwise it is null. Never rely on a name or an email address
  that somebody typed.

The answer can have any of these fields:

| Field     | What happens                                                                                                       |
| --------- | ------------------------------------------------------------------------------------------------------------------ |
| `text`    | Only this customer sees it, above the message box, until they hide it. Up to 2,000 characters.                     |
| `message` | `{ text, embeds }`: the extension's bot posts it in the chat, where the agents can also read it. Up to five cards. |
| `dialog`  | Opens a form.                                                                                                      |
| `errors`  | Only after a form: what is wrong with each field, by its `key`. The form stays open.                               |

A form is `{ title, submit, fields }`: a title, the text on its button, and one to eight fields. A field has a `key`, a
`label` and a `kind`. You can add a `hint`, `required` and an initial `value`.

| `kind`     | What you get back                                                   |
| ---------- | ------------------------------------------------------------------- |
| `text`     | text of up to 500 characters                                        |
| `longtext` | text of up to 4,000 characters                                      |
| `email`    | an email address                                                    |
| `number`   | a number                                                            |
| `date`     | text such as `2027-03-14`                                           |
| `select`   | the `value` of one of its `options`, up to 50 of `{ value, label }` |
| `checkbox` | `true` or `false`. If it is `required`, only `true` is accepted     |

The name of the extension is above every form. There is no kind for passwords, because Lockroom never asks a customer for
one. Lockroom checks the answers itself. It then calls `onWidgetForm` with the same input as `onWidgetAction`, and with
`values`: the answers by `key`, and null for empty fields. Customers can send a form once, within 30 minutes. If your
function fails, the customer sees that it did not work, and can send the form again.

A card of the extension in the chat can also have buttons. When a customer clicks one, Lockroom calls `onAction` as
usual, with `user.type` set to `visitor` and no name. It can also return a `dialog`. An extension cannot send a
customer a direct message. It also cannot `follow` the customer conversation because a customer clicked something,
because agents write notes to each other there. Somebody from the workspace first has to use the extension there.
Without the permission `widget`, only the agents see the cards of an extension.

### A panel beside a customer conversation

With the permission `customers.read` an extension can show agents information about the customer they are helping, such
as orders or a subscription. Each entry in `ui.customerPanels` is a section next to the conversation, with an `id` and a
`label` per language. There can be up to three. When an agent opens one, Lockroom calls `onCustomerPanel` with:

- `panelId`: which panel,
- `conversation`: `id`, `channel`, `department`, `status`, `tags`, `fields`, `startedAt` and a `link` to it, but not the
  messages,
- `contact`: `id`, `name`, `email`, `phone`, `externalId` (the customer's number in your own system), `fields` and
  `verified`. While `verified` is false, `name` and `email` are only what somebody typed. The panel tells the agent
  this,
- `user`: the agent, with `id`, `username`, `displayName` and `language`. The names are null if customers do not see the
  names of agents either.

It returns `{ embeds }` with up to five cards that have a `title`, `text`, `url` and `fields`, or null if there is
nothing. Lockroom leaves out buttons, and shows `text` exactly as it is, without formatting. Lockroom keeps the answer for a
minute, only for that agent. **Refresh** asks again. If the extension does not answer, the panel says so, and the
conversation continues as usual.

Your extension is responsible for what it stores about a customer with `relay.storage`. Lockroom does not know what is in
it, and does not remove it when a contact or a conversation is deleted. Store as little as possible there, under the
`id` of the contact or the conversation and never under a name. Say in your own description what you store and for how
long.

## A worked example: stand-ups

This extension collects each person's stand-up note during the day with `/standup note …`. `/standup` then posts them
all in the room. We test it with every Lockroom build, exactly as it is written here.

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

This extension connects a shop to the chat. Customers can look up an order themselves with a button in the widget, and
agents see the last orders of the customer they are helping. The shop has two URLs that answer with JSON:
`/orders/<number>` and `/customers/<email>/orders`. We also test this example.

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

Lisa clicks **Track my order**, fills in `1001` and her email address, and sees a card with her order in the chat. Her
agent opens **Orders** next to the chat and sees the same order.

## Sharing an extension

Your own extension stays in your `EXTENSIONS_DIR`. Copy the folder to each Lockroom that should have it. The **Catalogue**
on the extensions page lists the extensions that the Lockroom team publishes. These are signed, and Lockroom only installs
bundles with a correct signature. You therefore cannot install your own extension from there or upload it as a bundle.
