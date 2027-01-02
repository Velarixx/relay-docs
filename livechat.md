# Livechat: the chat on your website

[Documentation](README.md) › Livechat

Livechat brings customers into Lockroom: from a chat window on your website, by email, and with Enterprise from WhatsApp,
text messages, Telegram, Messenger and Instagram. Agents answer them in the same app that their team uses. The [user
guide](user-guide.md#customer-conversations-for-support-agents) explains how agents work.

## In which order

Each step works without the ones after it. There are five guides:

| Step                                                                               | Where it is described                                   |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------- |
| 1. Put the chat on your website, and choose what it asks and how it looks          | this guide                                              |
| 2. Choose who answers: agents, departments, business hours and who gets a customer | [Routing and teams](livechat-routing.md)                |
| 3. Connect email inboxes and messaging channels, and see what customers receive    | [Channels and inboxes](livechat-channels.md)            |
| 4. Keep contacts, delete what a customer wants deleted, and send campaigns         | [Contacts and campaigns](livechat-customers.md)         |
| 5. Follow what happens: the board, the list, reports and scores                    | [Monitoring and reports](livechat-reports.md)           |
| Send events to other systems                                                       | [API guide](api-guide.md#customer-conversation-events)  |
| Phone calls (Enterprise)                                                           | [Telephony](telephony.md#customer-service-by-telephone) |

The settings are in two places. **Administration → Conversation settings** is for administrators: the widget, the time
zone and everything that depends on time. **Customer conversations → Set-up** is for customer service managers:
departments, channels, tags and the rest.

## The chat window on your website

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/website-chat-dark.png" />
  <img src="images/website-chat-light.png" alt="The chat open on the website of a made-up agency, with a question of a customer and the answer of an agent" width="860" />
</picture>

1. Under **Administration → Conversation settings**, tick **Turn on the customer chat widget** and list the sites that
   may show it under **Websites that may show the widget**, for example `https://www.example.com`. Separate them with
   commas. Other sites cannot show it.
2. Give the people who answer the **Customer service** role, under **Administration → Users**.
3. Put this line on every page that should offer the chat, before `</body>`. You can copy it under **Customer
   conversations → Set-up → Chat on your website**, with the URL of your own Lockroom server:

   ```html
   <script src="https://chat.example.com/widget/loader.js" async></script>
   ```

Open one of those pages and send a message. It waits under **Customer conversations** until somebody takes it.

If you are closed, or too many customers are already waiting, the window shows a form for a message instead. See
[Messages left while nobody is there](livechat-routing.md#messages-left-while-nobody-is-there). One IP address can start
20 chats in an hour. If many people share one IP address, for example in an office, change this with
`RATE_LIMIT_CHATS_PER_IP`.

## Before a chat

Under **Customer conversations → Set-up → Before a chat** you choose what happens before the chat begins. You do not
have to change anything here.

- **Questions before a chat.** Name, email, phone, department and message can each be required, optional or not asked,
  in the order you choose. You can also ask for your own [fields](livechat-customers.md#own-fields). If you do not ask
  anything, the first message begins the chat, and agents see a name such as "Visitor 4821". If the message is not one
  of the questions, the visitor writes it after answering them. The form for when you are closed asks the same
  questions, and always asks for an email address and a message.
- **Who can start a chat.** Everyone, only people who confirm their email address, or only contacts you know. For the
  last two, visitors first confirm their email address with a code by email, unless your website tells Lockroom who they
  are. You know somebody if a colleague, an import or your website made their contact, or if a person has answered them
  before. The window says the same to everybody, so nobody can find out whose email address you know. If you do not know
  somebody, the email tells them that they cannot start a chat. This needs a mail server, unless your website tells
  Lockroom who its visitors are.
- **Privacy notice.** A short text with a link, for each language of the chat. You can only show it, or require the
  visitor to agree to it. Lockroom stores with the conversation when they agreed and to which text. Lockroom only asks again
  in the same browser after you change the text.

Lockroom does not translate your own texts, such as the name of a field. They are the same in every language.

### Codes by email

An agent can also ask for a code during a chat: **Ask for a code** in the panel about the customer. The customer types
it in the chat. From then on their email address counts as verified, also on their contact. A code has 6 digits, works
for 10 minutes and allows 5 attempts. An email address gets at most 3 codes an hour and 10 a day.

## Recognised visitors

If your website knows who a visitor is (they are signed in there), it can tell the widget. Lockroom then does not ask for
their name and email, and adds their conversations to one contact. Set **Administration → Conversation settings →
Identity secret** to a long random value that only your website and Lockroom know. Your website then puts a token on the
widget's script tag:

```html
<script src="https://chat.example.com/widget/loader.js" data-identity="TOKEN" async></script>
```

The token is `PAYLOAD.SIGNATURE`: `PAYLOAD` is the base64url of a JSON object with `id` (the customer's id in your
system), `name`, `email` and `exp` (expiry in Unix seconds, at most seven days ahead), and `SIGNATURE` is the base64url
HMAC-SHA256 of the `PAYLOAD` text with the secret. Make it on your server for each page, and never put the secret in the
page. Lockroom ignores a token that is unsigned, changed, expired or signed with another secret, and then asks the visitor
who they are as usual.

## What a visitor sees in the chat

- **Typing.** The visitor can see when an agent is writing to them, and the agent can see when the visitor is writing.
  Neither sees the text until it is sent. The visitor does not see that somebody writes an internal note or in a thread.
- **New answers.** When the chat is closed, its button shows how many answers the visitor has not seen. A short tone
  plays at most once in three seconds and in one tab only. There is no tone if the visitor reads the answer right away
  in another tab. **Mute sounds** in the menu of the chat (**More**) turns the tone off in that browser. Most browsers
  only allow sound after the visitor has clicked something on the page. An answer counts as read once the end of the
  chat is in view. If read receipts are on, agents can see that too.
- **Formatting.** Bold, italic and strikethrough text, lists, quotes, code, tables and links look the same as for
  agents. Visitors can use them too, and pick an emoji. A link shows the website it leads to. If the text of a link
  names a different website, the chat shows the full URL, and only that URL can be clicked. A message cannot add HTML,
  scripts, styles or a picture from elsewhere to the chat or your website.
- **Who speaks.** People have their name above a message, and a bot has **(Bot)** after its name. Messages from Lockroom
  itself are in the middle without a name.

## Leaving a chat

The menu at the top of the widget (**More**) shows what a customer can do during a chat:

- **Another department.** The customer chooses a department that is open, and waits there. The agent who had the chat no
  longer has it. The agent who takes it can see in the conversation that it was moved. Forwarding rules only apply to
  agents. A customer can choose every department that is offered before a chat. This option is not shown if no other
  department is open.
- **Open in a window.** The chat continues in a small separate window, which stays open when the customer leaves your
  website. The link to it works once, for five minutes, and only for the customer it was made for. The window forgets
  the customer when it is closed.
- **End chat.** After the customer confirms, the conversation is closed. The agent sees that the customer ended it.
  Lockroom never asks a customer for tags or a summary that a department requires. Add them afterwards if you need them.

If a customer puts a picture in the text of a message, colleagues see it as a link. It only opens when somebody clicks
it, so a customer cannot find out when a message was read.

## The look of the widget

**Administration → Conversation settings** has a part **Look and texts of the widget**, with a preview:

- **Texts.** The title, the welcome line and the offline line, for each language. Customers see the language of their
  browser. If a title is empty, the chat uses the English one. If the welcome or offline line is empty, it uses the
  standard text in that language.
- **Position on the page.** Bottom right or bottom left. A page can ask for the other side with
  `data-position="left"` or `data-position="right"` on the script tag.
- **Logo of the widget.** A PNG, JPEG or WebP image of up to 1 MB, for all languages. The background is white, or almost
  black on a dark page, so choose a logo that is visible on both. If you use your own style sheet, the background is the
  widget colour.
- **Name of the agent.** With **Hide the name**, customers see "Customer service" in their own language: in the chat,
  while somebody is typing, and in the transcript they ask for. The name never leaves the server. Bots keep their name,
  so that it is clear that they are not a person. Lockroom does not hide a name that an agent types in a message. Without
  **Hide the name**, customers see the full name, even if [colleagues see only the
  username](admin-guide.md#direct-messages-and-privacy).

### A style sheet of your own

**Style sheet for the widget** accepts CSS of up to 50,000 characters, which Lockroom adds after its own styles. Use the
names below to choose what to style. They stay the same in new versions, but the names of classes do not.

| Name                               | What it is                                                       |
| ---------------------------------- | ---------------------------------------------------------------- |
| `launcher`, `count`                | The round button, and the number of new messages                 |
| `panel`                            | The open widget                                                  |
| `head`, `logo`, `title`            | Its top, with the logo and the title                             |
| `greeting`                         | A greeting that appears automatically                            |
| `form`, `field`, `button`          | The questions before a chat, and their button                    |
| `messages`                         | The list of messages                                             |
| `message-visitor`, `message-agent` | One message of the customer, or of your side                     |
| `composer`, `send`                 | Where the customer writes, and the button next to it             |
| `menu`, `dialog`                   | The menu, and a question or form above the chat                  |
| `card`, `buttons`                  | What bots and extensions show, and their buttons                 |
| `call`                             | The message that somebody calls, and the button back to the call |

```css
[data-part='head'] {
  background: linear-gradient(90deg, #0f172a, #1e3a5f);
  color: white;
}
[data-theme='dark'] [data-part='message-agent'] {
  border-radius: 6px;
}
[data-part='send']:hover {
  background: #1e3a5f;
}
```

With a style sheet, the head has the widget colour by default, with readable text. Without one it is plain. If you give
it another background, also set `color`.

A rule can set colours, backgrounds, borders, rounded corners, shadows, fonts, the size and spacing of text, padding and
gaps. Sizes have a maximum, so that there is always room for the chat: 16px for padding and gaps, 4px for borders and
20px for text. If a line cannot be used, the settings page shows the first one and does not save the style sheet. A
style sheet cannot do these things:

- Load anything: `url()`, `@import` and `@font-face` are refused, so no other website can see who opens the chat. Fonts
  must be on the customer's device.
- Move or remove a part of the widget, or put text in it. Lockroom does not check your colours, so make sure that all text
  is readable, in light and in dark.
- Style the name above a message, the mark of a bot or the privacy notice.

Visitors who set more contrast on their device get Lockroom's own colours, without your style sheet. To repair a style
sheet, choose **Open without the style sheet** under the preview. You then see the widget without your styles.

### Light or dark

The widget looks like your page. It follows the `color-scheme` that your styles declare, even if your page switches
while the visitor is reading. If your page is dark but does not declare this, put `data-theme="dark"` on the script tag.
`light` and `system` (follow the visitor's device) work the same way. Visitors who set more contrast on their device get
the high-contrast version.

## Steering the chat from your website

Your pages can open the chat, fill in fields and get events from it. You can copy the lines for this under **Customer
conversations → Set-up → Chat on your website**. Servers before 0.4.0 only know the old name, `relayChat`.

```html
<script>
  window.lockroomChat =
    window.lockroomChat ||
    function () {
      (window.lockroomChat.q = window.lockroomChat.q || []).push(arguments);
    };
</script>
<script src="https://chat.example.com/widget/loader.js" async></script>
```

The first part saves the calls from your page until the chat has loaded. If your website only has the script tag, it
keeps working and does not need this part.

| Call                                  | What it does                                                                                                                                               |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lockroomChat('open')`                | Opens the chat. After a click on your page, the visitor can type in it right away.                                                                         |
| `lockroomChat('close')`               | Closes it.                                                                                                                                                 |
| `lockroomChat('toggle')`              | Opens it if it is closed, and closes it if it is open.                                                                                                     |
| `lockroomChat('hide')`                | Hides the chat and its button until `show`. Greetings wait. Answers are still counted and play a sound.                                                    |
| `lockroomChat('show')`                | Shows it again.                                                                                                                                            |
| `lockroomChat('fill', { … })`         | Fills in `name`, `email`, `phone`, `department` (its name), `message`, or your own fields by key under `fields`. It never replaces what the visitor typed. |
| `lockroomChat('identify', token)`     | Says who the visitor is, with a token as under [Recognised visitors](#recognised-visitors). `null` removes it.                                             |
| `lockroomChat('reset')`               | Forgets the conversation and what was filled in, including what is still being sent. Call it when your customer signs out.                                 |
| `lockroomChat('signal', name)`        | Starts a greeting that waits for this name. The name has up to 60 letters, digits, dots, dashes or underscores.                                            |
| `lockroomChat('page', { … })`         | Says which page this is, with `url` and `title`, for a site that shows different pages under the same URL. On other sites the widget detects this itself.  |
| `lockroomChat('on', event, handler)`  | Calls your function each time something happens.                                                                                                           |
| `lockroomChat('off', event, handler)` | Stops that.                                                                                                                                                |

If a call contains a mistake, the console of the browser explains it. A mistake never stops the chat or your page. After
`reset`, your agents still have the conversation. Only this browser no longer has it.

| Event          | When                                   | What your function gets                                          |
| -------------- | -------------------------------------- | ---------------------------------------------------------------- |
| `ready`        | the chat has loaded                    | `online`: whether you are open and there is room in the queue    |
| `opened`       | the chat opens                         | `by`: `visitor`, `page`, `trigger` (a greeting) or `call`        |
| `closed`       | the chat closes                        | `by`, as above                                                   |
| `started`      | a conversation begins                  | nothing                                                          |
| `message`      | there is a new message                 | `from`: `visitor`, `agent`, `bot` or `relay`; and `at`, the time |
| `unread`       | the number of unread answers changes   | `count`                                                          |
| `status`       | the status of the conversation changes | `status`: `queued`, `open`, `on_hold` or `closed`                |
| `ended`        | the conversation ends                  | `by`: `visitor`, `agent`, `silence`, or `left` (while waiting)   |
| `rated`        | the visitor gives a score              | nothing                                                          |
| `offline_sent` | the visitor leaves a message by email  | nothing                                                          |
| `greeting`     | a greeting is for your page            | `name`: the name you gave the greeting                           |

Other scripts also run on your pages. That is why an event only says **that** something happened, and never what was
said, by whom, or which score was given.

```html
<button onclick="lockroomChat('open')">Ask us</button>
<script>
  lockroomChat('on', 'unread', function (event) {
    document.title = event.count ? '(' + event.count + ') Shop' : 'Shop';
  });
</script>
```

**Content security policy.** If your website has one, allow your Lockroom server in `script-src` and in `frame-src`. If
inline scripts are not allowed, put your own calls in a file on your website. The chat needs nothing else: no
`unsafe-inline`, no `unsafe-eval` and nothing under `style-src`. Do not put a fixed `integrity` value on the script tag,
because the loader changes when Lockroom is updated.

**Browsers.** We test the chat in Chromium. Check your page in Firefox, Safari and on a phone before you put it online.

## Greetings, pages and buttons

### Greetings

Under **Customer conversations → Set-up → Proactive greetings** you decide when the widget says something first. A
visitor gets each greeting once per visit, and only if they have no chat and the chat is closed. If they dismiss one,
they do not get another one in that visit. A visit covers all tabs of their browser, and ends if they did not open a
page for half an hour. All conditions you set must be true:

- **The page.** A text that must be in the URL, and one that must not be. Lockroom looks at the whole URL, including what
  follows the question mark.
- **Time.** The seconds on this page, and the seconds on the website. If only the part after a `?` or `#` changes, such
  as a filter or a place on the page, it counts as the same page.
- **The visitor.** How many pages they saw, whether they were here before, the language of their browser, and whether
  they use a phone. For this the browser stores a number and a time, but no pages.
- **The mouse leaves the page at the top**, on a computer. This often means that somebody is about to close the page.
- **A signal.** Your website says when, for example with `lockroomChat('signal', 'basket.abandoned')`.
- **An agent is available**. Lockroom checks this at the moment the greeting should appear.

If more than one greeting fits a page, the one you made first appears, at its own time, and the others wait for it. A
greeting that waits for a signal or for the mouse goes first if its moment comes sooner. You choose what happens then:

| Choice                    | What the visitor sees                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------------- |
| Open the chat             | The chat opens with the greeting. On a small screen the greeting is next to the button instead. |
| Show it beside the button | A small card with **Reply** and **Dismiss**. It does not cover the page or take the focus.      |
| Tell the page             | Nothing. Your page gets the event `greeting` with its name, and can do something itself.        |
| Ask another service       | What your own service answers, or nothing.                                                      |

When somebody replies, the agent sees above the conversation what the widget said. A greeting can have formatting like
any message, and a separate text for each language.

### Asking another service

With **Ask another service**, Lockroom sends your service a `POST` with `x-lockroom-event: widget.trigger`. It is signed
with the secret you chose, like an [outgoing webhook](api-guide.md#check-an-outgoing-webhooks-signature):

```json
{
  "type": "widget.trigger",
  "trigger": { "id": "019c…", "name": "Pricing help" },
  "page": "https://shop.example/pricing",
  "language": "en",
  "customerId": null
}
```

`page` does not include what follows a `?` or `#`. `customerId` is only filled in for [recognised
visitors](#recognised-visitors). Your service must answer within three seconds:

```json
{ "show": true, "message": "Free delivery today", "sender": "Shop", "open": false }
```

or `{ "show": false }`. The message can have up to 500 characters and the whole answer up to 4 KB. Every other answer
counts as a failure. Visitors then do not see a greeting, and the list says what went wrong. After ten failures in a
row, Lockroom does not call the service for five minutes. **Try it** calls it at once, with a page that does not exist. The
rules for other integrations also apply here, so you must first allow a service in your own network.

### Pages a visitor goes to

During a conversation, its agent sees under **Pages visited** which pages of your website the customer opens. The agent
sees the newest five, and can show all of them. Each opens in a new tab. Lockroom stores the title and the URL without what
follows a `?` or `#`, for the newest hundred pages per conversation, and nothing from before or after the chat. They are
deleted with the conversation, and they are included when you export a customer's data. Mention this in your privacy
statement.

### Buttons to choose from

**Ask with buttons** under the message box sends a question with two to ten answers. In the widget the customer clicks
one. Their answer appears as a message, and the button they chose is marked. An answer counts once, even if they click
in two tabs. If you edit the question, its buttons disappear.

On a messaging channel the customer gets the answers as a list with numbers. They can reply with the exact words of an
answer, or with its number if nothing else was sent to them after the question. They cannot answer a question that did
not arrive. There are no buttons by email or telephone.

## Calling a visitor on your website

An agent who is chatting with somebody on your website can start a voice or video call with them. **Voice call** and
**Video call** are at the top of the conversation. A supervisor or manager of the conversation can also call, after
joining it.

- The chat opens on the website and rings, on every page that the visitor has open. If the visitor goes to another page,
  it keeps ringing there. If a page hides the chat, the chat is shown during the call.
- The visitor chooses **Answer**, **Answer with video** or **Decline**. The call is in a separate window, so it
  continues while they look around on the website. **Back to the call** in the chat takes them back to it.
- If nobody answers, the call stops after half a minute. The conversation says that the customer did not answer, or that
  they declined.
- If the visitor is not on your website, Lockroom says so at once and does not call.

A visitor only gets access to this one call, and to nothing else in your workspace. They cannot start a call, share
their screen, add people, record or mute others. With **Hide the name** they also do not see the name of the agent in
the call. Colleagues in the call see the username of an agent whose full name is hidden from them.

The call ends when the conversation is closed, deleted, given to a colleague or put back in the queue. The colleague who
then has the conversation can call again. During a call, Lockroom does not close a conversation or put it on hold because
of silence. While the call rings, the conversation does not go to somebody else because nobody answers. If a customer on
hold answers the call, the conversation is no longer on hold.

If the agent's page reloads or their connection drops, the customer stays in the call for a minute, so that the agent
can join again.

Lockroom asks the visitor before a call is recorded, like everyone else in it. The recording is added to the conversation
as an internal note, so the visitor does not get it. It is deleted with the conversation. You cannot add a colleague to
the call directly. First invite them to the conversation. They can then join.

You need calls and a media server for this (see [Calls](calls.md)). Agents need the right to answer customers, but not
the right to start calls. You can turn this off with **Calls to customers** under **Administration → Conversation
settings**. It only works in chats on your website, and not with customers on email, messaging channels or the phone.
