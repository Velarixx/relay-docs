# Livechat: channels and inboxes

[Documentation](README.md) › Livechat: channels

Customers can reach you by email, on messaging services and from services of your own, besides the
[chat on your website](livechat.md). They all come into the same queue, with the same departments and reports, and what
an agent answers goes back the way the customer came. This guide says how to connect each of them, and what customers
are sent.

## Connecting a channel

Everything is under **Customer conversations → Set-up → Channels**. **Connect a channel** asks for what the service
needs, and for a department when its conversations should go to one. The list shows for each channel whether it
works, and what is wrong when it does not. You can turn a channel off for a while, or remove it: that erases its keys,
while its conversations stay and keep its name. On a channel that is off or removed agents can no longer answer.

A new channel cannot call a server inside your own network, unless an administrator adds its host name to **Internal
hosts integrations may call**. Channels from before this rule keep working.

### Who can start a conversation

Each email inbox and messaging channel has **Who can start a conversation**: everyone, or only contacts you know.
Somebody is known here as soon as one of your contacts has their email address or number, also when they gave it
themselves in an earlier conversation. Somebody who is not known gets a short answer, at most once a day. Conversations
that were open already go on.

### How much is taken in

One customer can send 30 messages a minute, ten files a message and 100 MB of files a day on a messaging
channel. What is over is not taken in, and a line in the conversation tells your agents. For email the limits are under
[What is not taken in](#what-is-not-taken-in).

## Email inboxes

Every email inbox your customers write to can be a channel of its own, in every edition: one for sales
and one for support, each with its own department. Choose **Email** and fill in:

- **Email address:** where customers write to, and what they answer to.
- **Sender name:** what customers see as the sender. Empty uses the name of your workspace.
- **IMAP URL:** the mailbox Relay reads every minute, such as
  `imaps://support%40example.com:password@mail.example.com:993/INBOX`. Write an `@` in the username as
  `%40`. Relay reads new mail only, and marks what it has taken in as read.
- **SMTP URL** (optional): the mail server that sends the answers. Without one they go out through the
  mail server of your workspace, with the inbox as the reply address.

Relay signs in to both before it saves, and says what is wrong when that fails. It stores the URLs
encrypted and never shows them again. A mailbox can be read by one inbox only, and not also for the answers to
notification email. Mailboxes that need OAuth to
sign in cannot be read; forward them to a mailbox with IMAP.

A mail becomes a conversation with its subject on the first line. Bold and italic text, lists, tables and
links stay; pictures and files come along. Nothing in a mail can do anything in Relay: scripts, styles and
forms are left out, pictures on another server are not fetched, so the sender does not learn that the mail
was read, and a link always shows where it really goes when its words say something else. A mail is taken in
once, also when it came to two inboxes.

Answers go back with the same formatting and with their files, up to 15 MB together. Larger files go as a
link that works for seven days. Only the customer who wrote gets the answer, not others who were copied in.

**Check now**, in the list of channels, reads an inbox at once. A mail that
could not be taken in is named there by its subject; Relay goes on trying it once an hour.

A support mailbox set up before there were inboxes becomes one by itself when Relay is updated. Its
conversations go on, and no mail comes in twice. When you remove an inbox and connect it again, a conversation goes
on in the new one as soon as the customer writes.

### What is not taken in

- Files that are larger than your workspace allows, or of a type it does not take, and what comes after the
  twentieth file of one mail. A line in the conversation names each file and says why.
- A mail larger than 35 MB as a whole. The conversation says so, and the mail stays in the mailbox.
- More than ten new conversations an hour from one email address. The rest waits in the mailbox.
- Automatic answers, such as out-of-office messages, and mail that comes through a mailing list. Some groups
  send mail on as a list does: let customers write to the mailbox itself, or forward their mail without a group.

## Messaging channels (Enterprise)

Customers can write from WhatsApp, text messages (SMS), a Telegram bot, Messenger and Instagram. Agents answer in the
conversation as usual, and their text, pictures and files go back out on the channel the customer used.

These channels were tried against stand-ins that act as the services do, and not against the services themselves. Send a
few messages both ways with an account of your own before you give customers the number or the page.

- **WhatsApp** (the business API): the service URL (`https://graph.facebook.com/v25.0`),
  the phone number ID and business account ID, an access token, the app secret (Relay checks
  every delivery against it) and a verify token you choose. Then, in WhatsApp's settings, set
  the webhook to the URL Relay shows, with that verify token. WhatsApp allows free replies
  for 24 hours after the customer's last message; after that, agents see a notice and can send
  one of your approved templates instead, filling in its values.
- **SMS** through a gateway that speaks the widely used Twilio-style API: its URL, your
  account ID, the sending number and the auth token. Point the gateway's incoming-message
  webhook at the URL Relay shows; Relay checks its signature on every delivery.
- **Telegram:** `https://api.telegram.org` and the bot's token. Relay sets the bot's webhook
  itself, with a secret it checks on every delivery.

Tokens are stored encrypted and never shown again. A delivery that is not signed by the
service is refused, and a message delivered twice is taken in once. Files agents send are
fetched by the service from a link that works for one day, so the service has to be able to reach your Relay.

### Messenger and Instagram (Enterprise)

People who write to your page on Messenger, or send your business a direct message on Instagram, come into the same queue.
You need a Meta app of your own that may read and send these messages for your page or account.

1. Choose Messenger or Instagram under **Connect a channel**.
2. Fill in the page ID or the account ID, an access token, the app secret and a verify token of your choice. The service URL is
   filled in already.
3. In the settings of your Meta app, set the webhook to the URL that Relay shows, with the same verify token, and subscribe
   to messages.

Meta lets you answer within 24 hours of the customer's last message. The conversation shows until when. After that the
agent reads that it is over, and can write again as soon as the customer does. There are no templates here, as WhatsApp has.

Meta can approve your app for answers by people up to 7 days. Only when you have that approval, turn on **Answer up to 7
days** at the channel. Bots, and the messages that Relay sends by itself, always keep to 24 hours.

A picture or file goes out by itself, after the text. When a customer shares a post or a place, or presses a button, the agent
reads what it was.

## Channels from extensions

An extension can bring in customers who write in a service that Relay does not know, such as your own app, shop or
game. They come into the same queue, and what your agents answer goes back there. This is part of every edition.

1. Turn the extension on under **Administration → Extensions**, and fill in what it needs on its card.
2. Choose the channel of the extension under **Connect a channel**.

When the extension is turned off, the channel in the list says so. Agents cannot answer there until it is on again.
Customers from such a channel are not verified: Relay knows only what the extension says of them.

An extension can also show customers buttons and forms in the chat on your website, and show your agents
something about the customer they are helping, such as orders. That panel stands beside the conversation, under the
contact. It loads when you unfold it. When the customer is not verified, a line above it says so: check who you are talking to
before you share anything from it. What each extension may do is on its card, and
[Writing an extension](extension-guide.md) says how to make one.

### Your own system

The extension **Own system** connects any system that can make and answer web requests. Fill in on its card:

- **Answer URL**: where Relay sends what an agent answers,
- **Shared secret**: a long random text that your system knows too.

When that system is inside your own network and its host name is not among the **Internal hosts integrations may call**,
Relay does not call it, and the agent reads that the answer was refused.

Both sides sign what they send. The header `x-signature` holds `sha256=` and then the HMAC-SHA256 of the body with the
shared secret, in hexadecimal. Relay refuses a call without the right signature; let your system do the same.

**A customer wrote.** Send this to the URL named `messages` on the card of the extension:

```json
{
  "id": "m-1001",
  "from": { "id": "player-7", "name": "Lisa" },
  "text": "My sword is gone.",
  "files": [{ "name": "screen.png", "url": "https://game.example/files/screen.png" }]
}
```

`id` is different for each message. When you send one again with the same `id`, it is taken in once. `from.id` tells which
customer it is, and comes back with each answer. Both can be a number or a text of up to 200 characters. A `name` longer
than 80 characters is cut off, and may be left out. A `text` has up to 10,000 characters. `files` may be left out; there
can be ten in one message, and they must be on the host of the answer URL.

| Relay answers | What it means                                                                                           |
| ------------- | ------------------------------------------------------------------------------------------------------- |
| 202           | It has the message.                                                                                     |
| 401           | The signature is wrong.                                                                                 |
| 404           | The extension is off.                                                                                   |
| 422           | It never takes this one: something is missing, too long or not on the right host. The answer says what. |
| 429 or 502    | Not now, for example because the channel is not connected yet. Send it again later with the same `id`.  |

**An agent answered.** Relay sends this to the answer URL:

```json
{
  "id": "0b8f1c5e-5d0c-4a51-9a53-0c1f1c9f3c11",
  "to": "player-7",
  "text": "We have put it back.",
  "file": null,
  "language": "en"
}
```

A file comes by itself, with an empty `text`: `file` then has a `name`, `mime`, `size` and a `url` that works for a day.
Answer within two and a half seconds:

| Your answer | What Relay does                                                                  |
| ----------- | -------------------------------------------------------------------------------- |
| 200 to 299  | It arrived.                                                                      |
| 410         | The customer does not want messages. The agent reads that.                       |
| 404         | There is no such customer. The agent reads that.                                 |
| 429 or 503  | Tries again later, with the same `id`.                                           |
| No answer   | When nobody was there: tries again later. When it took too long: asks the agent. |
| Another 4xx | Your system refused it. The agent reads the number.                              |
| Another 5xx | Nobody knows whether it arrived, so Relay asks the agent.                        |

When your system finds out later what became of an answer, send `{ "id", "status" }` to the URL named `status`, with the `id`
that Relay sent and `delivered` or `failed`. With `failed` you can add an `error`: `blocked`, `bad_address`, `window_closed`,
`refused` or `unreachable`, and a `detail` in words. When an agent then sends the answer once more, it comes with
another `id`.

## Messages Relay sends by itself

Every channel can have an opening message and a closing message. You find them when you connect or edit a channel, under
**Messages Relay sends by itself**. For the chat on your website they are under
**Administration → Conversation settings**, in **Look and texts of the widget**.

- The **opening message** goes to a customer who starts a conversation, once. By email, each customer gets it once a day. It does not
  count as an answer: the customer still waits for your agent.
- The **closing message** goes when an agent or a silence ends the conversation, before the question for a score. A customer who
  ends the chat gets none.

You can write each in every language of Relay. Customers get the text in their own language, or else in the language of
customer service. When there is none in either, nothing goes out. Empty fields send nothing, which is how Relay starts.

Blocked customers get neither. When the service no longer allows an answer, Relay leaves the message out.

## Writing to a customer first

Agents can start a conversation with a contact. Open the contact and choose **Start a conversation**,
which is also in the panel beside a website chat, a call or a conversation that ended. Relay shows your channels, and
what is possible on each:

| Channel                 | What you can send first                                                                    |
| ----------------------- | ------------------------------------------------------------------------------------------ |
| Email                   | A subject and a message, when the contact has an email address.                            |
| SMS                     | A message, when the contact has a phone number.                                            |
| WhatsApp                | An approved template. A message of your own within 24 hours of their last one.             |
| Telegram                | A message, once they wrote to your bot.                                                    |
| Messenger and Instagram | A message within 24 hours of their last one.                                               |
| An extension            | What the extension allows. Without anything about it, a message to those who wrote before. |

You can use a canned response. Relay fills in what it knows of the contact, and does not send while something is open in it.
With message translation on, tick **Translate this conversation** and the customer gets the subject, the message and
[every answer after it](#answers-in-the-customers-language-enterprise) in their own language.

The conversation is yours at once, and the customer's answer comes in the same one. It counts among the conversations you have, but
your limit does not stop you. When there is already an open conversation with this contact on the channel, Relay shows that one
instead. A blocked contact cannot be written to. One agent can start 30 conversations an hour.

Starting a conversation needs the permission **Start customer conversations**, which agents have. Think of the rules in your
country about writing to people who did not ask for it.

## Answers in the customer's language (Enterprise)

With message translation on (**Administration → Messages and files**), the agent of a conversation finds
**Translate this conversation** beside it, with the **Customer's language**. That language is filled in when
the chat window or an earlier translation told Relay.

- **Both ways.** The agent reads the customer in their own language and writes in it; the customer gets every
  answer in theirs. That holds for typed and planned answers, canned responses, the text beside a file, and a
  question with buttons and its answers. When [you write first](#writing-to-a-customer-first), your first message can
  be translated too.
- **What the customer got** stands under the agent's words: "Sent in German: …". It is also in the transcript and in a
  [compliance export](compliance-export.md).
- **Nothing goes out untranslated by accident.** When the translation fails, nothing is sent. The agent chooses
  **Try again** or **Send as written**. An answer that is in the customer's language already goes as it is, if the
  translation service can tell; otherwise Relay asks the agent.
- **A planned answer** that could not be translated waits above the message field with the same two choices. One that
  comes again, such as every day, passes over that time and goes on with the next.
- **Changing an answer** translates it again. If that fails, nothing changes. On messaging channels and by email a
  changed answer is not sent again, so the text under it stays what the customer has.
- **The choice belongs to the conversation.** Whoever takes it over finds it on, and can turn it off.
- **Never translated:** internal notes, threads, templates, your opening and closing texts, answers of bots and
  the names of files. Links, code, mentions, email addresses, amounts, order numbers and dates in figures stay as they were typed.

The panel says where the text goes: to the service you chose, by its name, or nowhere outside your own server.
[Data loss rules](data-loss-rules.md) look at an answer before it goes to that service, and at the
translation before it goes to the customer. The built-in translator knows English and Dutch only.

## Transcripts

**Transcript**, beside a conversation, gives what was said to somebody else.

- **Send by email.** To the customer's email address, or another one. Relay says so when the customer never
  confirmed it. An agent can send five a day per conversation, and five to one email address. Agents see in the
  conversation where it went. This is a permission of its own, under **Administration → Roles**.
- **Print.** A page with only the conversation, to print or to save as PDF in your browser, with the internal
  notes if you tick **Include internal notes**. It shows every script and emoji your computer has.
- **Download PDF** (Enterprise). Holds what the customer read. For your own records, with the internal notes, open
  **Print**, tick **Include internal notes** and choose **Download PDF** there. It has Latin, Greek and Cyrillic letters,
  and when it lacks a character its last line says so. The email to a customer gets this PDF with it, when that can show
  everything.

What a customer gets holds only what they could read in the chat, with the greeting before it and an approved template
that was sent: no internal notes, no deleted messages and nothing about who took it over. When the customer asks for it
in the chat, it is in the language of that chat. Files are in it by name only. Names of agents follow
**Name of the agent** in [the look of the widget](livechat.md#the-look-of-the-widget), and times follow the time zone of your business hours.

**By itself.** Tick **Send the transcript when a conversation ends** under **Set-up**. It goes only when an agent
answered and the customer has an email address, not when the chat ended because the customer left your
website, and not for conversations by email or phone. A customer gets one transcript per conversation: whoever asked for it in the
chat does not get it again at the end.

Sending a transcript takes a mail server. Without one Relay says so, and nothing is sent.

## When an answer does not arrive

Answers by email and on messaging channels are sent in the background, in the order they were
written. When the service or the mail server cannot be reached or is too busy, Relay tries again
after 5 seconds, 30 seconds, 2 minutes and 10 minutes, and what is written meanwhile waits its turn.

When it still does not work, or the service refuses the answer, a line in the conversation says
**Not delivered**, with the reason. **View** goes to the answer it is about, and **Send again** sends
it once more. Some reasons do not change by trying again, such as a customer who blocked you or a file
that is too large; then there is no button.

Sometimes nobody can tell whether an answer arrived, for example because the connection broke off
halfway. Relay never sends such an answer again by itself: it asks you first, because the customer may
get it twice.

Good to know:

- A text that is too long for a service goes out in several messages. When one of them does not arrive,
  **Send again** sends only what is missing. When you changed the text in the meantime, Relay asks you
  first, because all of it then goes out again.
- An answer by email goes to the email address the customer wrote from.
- Nothing more can be sent, also not once more, in a conversation that is closed.
- A message that disappears after reading is only for colleagues: Relay refuses it for a customer.
- A message you delete before it is sent is not sent.
- A message **from** a customer that Relay cannot take in at once is tried again after the same four waits,
  and then every hour until it works. What the same customer writes meanwhile waits for the first four
  tries, and is then taken in before it.
- When a file a customer sent cannot be fetched, also not after a few tries, the message comes without it
  and a line says so.
- When a customer moves to another number and the service says so, their conversation goes on there, and the
  old number is taken off the contact: it may soon be somebody else's.

- One WhatsApp app has one webhook. With several numbers in one app, connect each number as a channel
  with the same app secret and point the app at the webhook of one of them: every message goes to the
  channel of the number it was sent to.
