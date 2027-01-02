# Livechat: channels and inboxes

[Documentation](README.md) › Livechat: channels

Besides the [chat on your website](livechat.md), customers can reach you by email, on messaging services and from your
own services. They all come into the same queue, with the same departments and reports. An agent's answer goes back on
the channel that the customer used. This guide explains how to connect each channel, and what customers receive.

## Connecting a channel

Everything is under **Customer conversations → Set-up → Channels**. **Connect a channel** asks for the details of the
service, and for a department if its conversations should go to one. The list shows for each channel whether it works,
and what is wrong if it does not. You can turn a channel off for a while, or remove it. Removing it deletes its keys,
but its conversations stay and keep its name. Agents can no longer answer on a channel that is off or removed.

A new channel can only call a server inside your own network if an administrator adds its host name to **Internal hosts
integrations may call**. Channels from before this rule keep working.

### Who can start a conversation

Each email inbox and messaging channel has **Who can start a conversation**: everyone, or only contacts you know. You
know somebody as soon as one of your contacts has their email address or number, even if they gave it themselves in an
earlier conversation. People you do not know get a short answer, at most once a day. Conversations that were already
open continue.

### How much is taken in

One customer can send 30 messages a minute, ten files a message and 100 MB of files a day on a messaging
channel. Lockroom does not take in more than that, and a line in the conversation tells your agents. The limits for email are
under [What is not taken in](#what-is-not-taken-in).

## Email inboxes

Every email inbox that your customers write to can be a separate channel, in every edition. For example, you can have
one for sales and one for support, each with its own department. Choose **Email** and fill in:

- **Email address:** the email address that customers write to and reply to.
- **Sender name:** what customers see as the sender. If empty, Lockroom uses the name of your workspace.
- **IMAP URL:** the mailbox Lockroom reads every minute, such as
  `imaps://support%40example.com:password@mail.example.com:993/INBOX`. Write an `@` in the username as `%40`. Lockroom only
  reads new mail, and marks the mail it has taken in as read.
- **SMTP URL** (optional): the mail server that sends the answers. If empty, Lockroom uses the mail server of your
  workspace, with the inbox as the reply address.

Lockroom signs in to both before it saves, and says what is wrong if that fails. It stores the URLs encrypted and never
shows them again. You can use a mailbox for only one inbox, and not also for the answers to notification email. A
mailbox at Microsoft 365 does not accept a password, so first [connect Microsoft 365](microsoft-365.md) and then choose
it here. Lockroom cannot read other mailboxes that need OAuth. Forward their mail to a mailbox with IMAP.

A mail becomes a conversation with its subject on the first line. Lockroom keeps bold and italic text, lists, tables,
links, pictures and files. It removes scripts, styles and forms, so a mail cannot run anything in Lockroom. It does not
load pictures from another server, so the sender does not find out that the mail was read. If the text of a link says
something else, Lockroom shows where the link really goes. Lockroom takes in a mail once, even if it came to two inboxes.

Answers keep their formatting and files, up to 15 MB in total. Lockroom sends larger files as a link that works for seven
days. Only the customer who wrote gets the answer, and not the people in CC.

**Check now**, in the list of channels, reads an inbox at once. If Lockroom could not take in a mail, the list shows its
subject. Lockroom tries it again once an hour.

If you set up a support mailbox before Lockroom had inboxes, the update turns it into an inbox automatically. Its
conversations continue, and no mail comes in twice. If you remove an inbox and connect it again, a conversation
continues in the new one as soon as the customer writes.

### What is not taken in

- Files that are larger than your workspace allows, or of a type it does not accept, and all files after the twentieth
  in one mail. A line in the conversation names each file and says why.
- A mail larger than 35 MB in total. The conversation says so, and the mail stays in the mailbox.
- More than ten new conversations an hour from one email address. The rest waits in the mailbox.
- Automatic answers, such as out-of-office messages, and mail that comes through a mailing list. Some groups forward
  mail in the same way as a list. In that case, let customers write to the mailbox itself, or forward their mail without
  a group.

## Messaging channels (Enterprise)

Customers can write from WhatsApp, text messages (SMS), a Telegram bot, Messenger and Instagram. Agents answer in the
conversation as usual, and Lockroom sends their text, pictures and files on the channel the customer used.

We tested these channels with stand-ins that behave like the services, and not with the services themselves. Send a few
messages both ways with your own account before you give customers the number or the page.

- **WhatsApp** (the business API): the service URL (`https://graph.facebook.com/v25.0`), the phone number ID and
  business account ID, an access token, the app secret (Lockroom checks every delivery against it) and a verify token you
  choose. Then, in WhatsApp's settings, set the webhook to the URL Lockroom shows, with that verify token. WhatsApp allows
  free replies for 24 hours after the customer's last message. After that, agents see a notice. They can then send one
  of your approved templates and fill in its values.
- **SMS** through a gateway that uses the common Twilio-style API: its URL, your account ID, the sending number and the
  auth token. Point the gateway's incoming-message webhook to the URL Lockroom shows. Lockroom checks its signature on every
  delivery.
- **Telegram:** `https://api.telegram.org` and the bot's token. Lockroom sets the bot's webhook
  itself, with a secret it checks on every delivery.

Lockroom stores tokens encrypted and never shows them again. It refuses a delivery that is not signed by the service, and
takes in a message once if it is delivered twice. The service downloads the files that agents send from a link that
works for one day, so it must be able to reach your Lockroom server.

### Messenger and Instagram (Enterprise)

People who write to your page on Messenger, or send your business a direct message on Instagram, come into the same
queue. You need your own Meta app that may read and send these messages for your page or account.

1. Choose Messenger or Instagram under **Connect a channel**.
2. Fill in the page ID or the account ID, an access token, the app secret and a verify token of your choice. The service
   URL is already filled in.
3. In the settings of your Meta app, set the webhook to the URL that Lockroom shows, with the same verify token, and subscribe
   to messages.

Meta lets you answer within 24 hours of the customer's last message. The conversation shows until when. After that,
Lockroom tells the agent that the time is over. The agent can write again as soon as the customer does. Unlike WhatsApp,
there are no templates here.

Meta can approve your app for answers by people up to 7 days. Only turn on **Answer up to 7 days** at the channel if you
have that approval. The limit of 24 hours always applies to bots and to the messages that Lockroom sends automatically.

A picture or file goes out as a separate message, after the text. If a customer shares a post or a place, or presses a
button, the agent sees what it was.

## Channels from extensions

An extension can connect a service that Lockroom does not know, such as your own app, shop or game. Customers who write
there come into the same queue, and the answers of your agents go back there. This is part of every edition.

1. Turn the extension on under **Administration → Extensions**, and fill in what it needs on its card.
2. Choose the channel of the extension under **Connect a channel**.

If the extension is turned off, the channel in the list says so. Agents cannot answer there until it is on again.
Customers from such a channel are not verified, because Lockroom only knows what the extension says about them.

An extension can also show customers buttons and forms in the chat on your website, and show your agents something about
the customer they are helping, such as orders. That panel is next to the conversation, under the contact. It loads when
you open it. If the customer is not verified, a line above it says so. Then check who you are talking to before you
share anything from it. The card of each extension shows what it may do, and [Writing an extension](extension-guide.md)
explains how to make one.

### Your own system

The extension **Own system** connects any system that can make and answer web requests. Fill in on its card:

- **Answer URL**: where Lockroom sends what an agent answers,
- **Shared secret**: a long random text that your system knows too.

If that system is inside your own network and its host name is not in **Internal hosts integrations may call**, Lockroom
does not call it, and the agent sees that the answer was refused.

Both sides sign what they send. The header `x-signature` contains `sha256=`, followed by the HMAC-SHA256 of the body
with the shared secret, in hexadecimal. Lockroom refuses a call without the right signature. Your system should do the
same.

**A customer wrote.** Send this to the URL named `messages` on the card of the extension:

```json
{
  "id": "m-1001",
  "from": { "id": "player-7", "name": "Lisa" },
  "text": "My sword is gone.",
  "files": [{ "name": "screen.png", "url": "https://game.example/files/screen.png" }]
}
```

Use a different `id` for each message. If you send a message again with the same `id`, Lockroom takes it in once. `from.id`
says which customer it is, and is included in each answer. Both can be a number or a text of up to 200 characters.
`name` is optional, and Lockroom cuts it off after 80 characters. A `text` can have up to 10,000 characters. `files` is
optional. One message can have ten files, and they must be on the host of the answer URL.

| Lockroom answers | What it means                                                                                                                |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 202              | Lockroom has the message.                                                                                                    |
| 401              | The signature is wrong.                                                                                                      |
| 404              | The extension is off.                                                                                                        |
| 422              | Lockroom cannot take in this message, because something is missing, too long or not on the right host. The answer says what. |
| 429 or 502       | Not now, for example because the channel is not connected yet. Send it again later with the same `id`.                       |

**An agent answered.** Lockroom sends this to the answer URL:

```json
{
  "id": "0b8f1c5e-5d0c-4a51-9a53-0c1f1c9f3c11",
  "to": "player-7",
  "text": "We have put it back.",
  "file": null,
  "language": "en"
}
```

A file is sent separately, with an empty `text`. `file` then has a `name`, `mime`, `size` and a `url` that works for a
day. Answer within two and a half seconds:

| Your answer | What Lockroom does                                                                                 |
| ----------- | -------------------------------------------------------------------------------------------------- |
| 200 to 299  | It arrived.                                                                                        |
| 410         | The customer does not want messages. The agent sees this.                                          |
| 404         | There is no such customer. The agent sees this.                                                    |
| 429 or 503  | Lockroom tries again later, with the same `id`.                                                    |
| No answer   | If Lockroom could not connect, it tries again later. If it took too long, Lockroom asks the agent. |
| Another 4xx | Your system refused it. The agent sees the number.                                                 |
| Another 5xx | Nobody knows whether it arrived, so Lockroom asks the agent.                                       |

If your system finds out later what happened to an answer, send `{ "id", "status" }` to the URL named `status`, with the
`id` that Lockroom sent and `delivered` or `failed`. With `failed` you can add an `error` (`blocked`, `bad_address`,
`window_closed`, `refused` or `unreachable`) and a `detail` in words. If an agent then sends the answer again, it has a
new `id`.

## Messages Lockroom sends by itself

Every channel can have an opening message and a closing message. You can set them when you connect or edit a channel,
under **Messages sent automatically**. For the chat on your website they are under **Administration → Conversation
settings**, in **Look and texts of the widget**.

- The **opening message** goes once to a customer who starts a conversation. By email, each customer gets it at most
  once a day. It does not count as an answer, so the customer still waits for your agent.
- The **closing message** goes out when an agent or a silence ends the conversation, before the question for a score.
  Customers who end the chat themselves do not get it.

You can write each message in every language of Lockroom. Customers get the text in their own language, or otherwise in the
language of customer service. If there is no text in either language, Lockroom does not send anything. By default, all
fields are empty.

Blocked customers do not get these messages. Lockroom also does not send them if the service no longer allows an answer.

## Writing to a customer first

Agents can start a conversation with a contact. Open the contact and choose **Start a conversation**, which is also in
the panel next to a website chat, a call or a conversation that ended. Lockroom shows your channels, and what is possible
on each:

| Channel                 | What you can send first                                                              |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Email                   | A subject and a message, if the contact has an email address.                        |
| SMS                     | A message, if the contact has a phone number.                                        |
| WhatsApp                | An approved template, or your own message within 24 hours of their last one.         |
| Telegram                | A message, if they have written to your bot before.                                  |
| Messenger and Instagram | A message within 24 hours of their last one.                                         |
| An extension            | What the extension allows. If it does not say, a message to people who wrote before. |

You can use a canned response. Lockroom fills in what it knows about the contact, and does not send the message until
everything is filled in. With message translation on, tick **Translate this conversation** and the customer gets the
subject, the message and [every answer after it](#answers-in-the-customers-language-enterprise) in their own language.

The conversation is yours at once, and the customer's answer comes in the same one. It counts towards the conversations
you have, but you can also start one if you are at your limit. If there is already an open conversation with this
contact on the channel, Lockroom shows that one instead. You cannot write to a blocked contact. One agent can start 30
conversations an hour.

Starting a conversation needs the permission **Start customer conversations**, which agents have. Check the rules in
your country about writing to people who did not ask for it.

## Answers in the customer's language (Enterprise)

With message translation on (**Administration → Messages and files**), the agent of a conversation sees **Translate this
conversation** next to it, with the **Customer's language**. Lockroom fills in that language if it knows it from the chat
window or an earlier translation.

- **Both ways.** Agents read and write in their own language, and the customer gets every answer in theirs. This applies
  to typed and planned answers, canned responses, the text with a file, and a question with buttons and its answers. If
  [you write first](#writing-to-a-customer-first), Lockroom can also translate your first message.
- **What the customer got** is shown under the agent's text: "Sent in German: …". It is also in the transcript and in a
  [compliance export](compliance-export.md).
- **Nothing goes out untranslated by accident.** If the translation fails, Lockroom does not send anything. The agent
  chooses **Try again** or **Send as written**. If an answer is already in the customer's language and the translation
  service recognises that, Lockroom sends it unchanged. Otherwise it asks the agent.
- **A planned answer** that could not be translated waits above the message field with the same two choices. A repeating
  answer, for example every day, skips that time and continues with the next.
- **Changing an answer** translates it again. If that fails, nothing changes. On messaging channels and by email a
  changed answer is not sent again, so the text under it stays what the customer has.
- **The choice belongs to the conversation.** If another agent takes over, translation is still on, and they can turn it
  off.
- **Never translated:** internal notes, threads, templates, your opening and closing texts, answers of bots and the
  names of files. Links, code, mentions, email addresses, amounts, order numbers and dates in numbers stay as they were
  typed.

The panel says where the text goes: to the service you chose, with its name, or nowhere outside your own server. [Data
loss rules](data-loss-rules.md) check an answer before it goes to that service, and check the translation before it goes
to the customer. The built-in translator only knows English and Dutch.

## Transcripts

With **Transcript**, next to a conversation, you can give the text of a conversation to somebody else.

- **Send by email.** To the customer's email address, or another one. Lockroom tells you if the customer never confirmed
  it. An agent can send five a day per conversation, and five to one email address. Agents see in the conversation where
  it was sent. It only shows the names that customers may see, whatever email address you fill in. This is a separate
  permission, under **Administration → Roles**.
- **Print.** A page with only the conversation, to print or to save as PDF in your browser, with the internal
  notes if you tick **Include internal notes**. It shows every script and emoji your computer has.
- **Download PDF** (Enterprise). Contains what the customer could read. For your own records, with the internal notes,
  open **Print**, tick **Include internal notes** and choose **Download PDF** there. The PDF supports Latin, Greek and
  Cyrillic letters. If a character is missing, its last line says so. Lockroom adds this PDF to the email to a customer if
  it can show everything.

A customer only gets what they could read in the chat, with the greeting before it and approved templates that were
sent. It does not contain internal notes, deleted messages or who took the conversation over. If the customer asks for
it in the chat, it is in the language of that chat. Files are only listed by name. The setting **Name of the agent** in
[the look of the widget](livechat.md#the-look-of-the-widget) also applies here. If an agent prints or downloads a
transcript, a colleague whose full name is hidden is shown with their username. Times are in the time zone of your
business hours.

**Automatically.** Tick **Send the transcript when a conversation ends** under **Set-up**. Lockroom only sends it if an
agent answered and the customer has an email address. It does not send it if the chat ended because the customer left
your website, or for conversations by email or phone. A customer gets one transcript per conversation, so if they asked
for it in the chat, they do not get it again at the end.

You need a mail server to send a transcript. Without one, Lockroom says so and does not send anything.

## When an answer does not arrive

Lockroom sends answers by email and on messaging channels in the background, in the order they were written. If the service
or the mail server cannot be reached or is too busy, Lockroom tries again after 5 seconds, 30 seconds, 2 minutes and 10
minutes. Newer answers wait until then.

If it still does not work, or the service refuses the answer, a line in the conversation says **Not delivered**, with
the reason. **View** goes to the answer, and **Send again** sends it again. If trying again does not help, for example
because the customer blocked you or a file is too large, there is no button.

Sometimes Lockroom cannot tell whether an answer arrived, for example because the connection was lost halfway. Lockroom
never sends such an answer again automatically. It asks you first, because the customer may get it twice.

Good to know:

- A text that is too long for a service is sent in several messages. If one of them does not arrive, **Send again** only
  sends the missing part. If you changed the text in the meantime, Lockroom asks you first, because it then sends the whole
  text again.
- An answer by email goes to the email address the customer wrote from.
- In a closed conversation you cannot send anything, and you cannot send an answer again.
- A message that disappears after reading is only for colleagues. You cannot send one to a customer.
- If you delete a message before it is sent, the customer does not get it.
- If Lockroom cannot take in a message **from** a customer at once, it tries again after the same four waiting times, and
  then every hour until it works. Newer messages from the same customer wait for the first four tries. After that, Lockroom
  takes them in first.
- If Lockroom cannot download a file that a customer sent, even after a few tries, the message comes without it and a line
  says so.
- If a customer changes to another number and the service tells Lockroom, their conversation continues there. Lockroom removes
  the old number from the contact, because it may soon belong to somebody else.

- One WhatsApp app has one webhook. With several numbers in one app, connect each number as a channel with the same app
  secret and point the app to the webhook of one of them. Every message goes to the channel of the number it was sent
  to.
