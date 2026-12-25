# Livechat: the chat on your website

[Documentation](README.md) › Livechat

Livechat brings customers into Relay: from a chat window on your website, by email, and with
Enterprise from WhatsApp, text messages, Telegram, Messenger and Instagram. Agents answer them in the
app their team chats in. How agents work is in the
[user guide](user-guide.md#customer-conversations-for-support-agents).

## In which order

Each step works without the ones after it. Everything has a place in one of five guides:

| Step                                                                             | Where it is described                                   |
| -------------------------------------------------------------------------------- | ------------------------------------------------------- |
| 1. Put the chat on your website, and choose what it asks and how it looks        | this guide                                              |
| 2. Say who answers: agents, departments, business hours and who gets a customer  | [Routing and teams](livechat-routing.md)                |
| 3. Connect email inboxes and messaging channels, and see what customers are sent | [Channels and inboxes](livechat-channels.md)            |
| 4. Keep contacts, delete what a customer wants deleted, and send campaigns       | [Contacts and campaigns](livechat-customers.md)         |
| 5. Follow what happens: the board, the list, reports and scores                  | [Monitoring and reports](livechat-reports.md)           |
| Other systems that follow along                                                  | [API guide](api-guide.md#customer-conversation-events)  |
| Phone calls (Enterprise)                                                         | [Telephony](telephony.md#customer-service-by-telephone) |

Two places hold the settings. **Administration → Conversation settings** is for administrators: the widget,
the time zone and everything that works by the clock. **Customer conversations → Set-up** is for customer service
managers: departments, channels, tags and the rest.

## The chat window on your website

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/website-chat-dark.png" />
  <img src="images/website-chat-light.png" alt="The chat open on the website of a made-up agency, with a question of a customer and the answer of an agent" width="860" />
</picture>

1. Under **Administration → Conversation settings**, tick **Turn on the customer chat widget** and list the sites
   that may show it under **Websites that may show the widget**, for example `https://www.example.com`, with a
   comma between two. Other sites cannot frame it.
2. Give the people who answer the **Customer service** role, under **Administration → Users**.
3. Put this line on every page that should offer the chat, before `</body>`. Under **Customer conversations → Set-up →
   Chat on your website** it stands ready to copy, with the URL of your own Relay:

   ```html
   <script src="https://chat.example.com/widget/loader.js" async></script>
   ```

Open one of those pages and send a message: it waits under **Customer conversations** until somebody takes it.

When you are closed, or too many customers wait already, the window offers a form for a message instead: see
[Messages left while nobody is there](livechat-routing.md#messages-left-while-nobody-is-there). From one IP address
20 chats can begin in an hour; `RATE_LIMIT_CHATS_PER_IP` changes that, for an office where many people share one.

## Before a chat

Under **Customer conversations → Set-up → Before a chat** you choose what a visitor goes through before the chat
begins. Nothing changes there until you change it.

- **Questions before a chat.** Name, email, phone, department and message can each be required, optional or not asked,
  in the order you choose. Your own [fields](livechat-customers.md#own-fields) can be asked too. With no questions at
  all, the first message begins the chat, and agents see a name such as "Visitor 4821". Without the message
  among the questions, the visitor writes it after answering them. The form for when you are closed
  asks the same, and always an email address and a message.
- **Who can start a chat.** Everyone, only whoever confirms their email address, or only contacts you know. In the
  last two a visitor proves their email address with a code by email first, unless your website
  says who they are. Somebody is known when a colleague, an import or your website made their contact, or when a person
  has answered them before. The window says the same to everybody, so nobody can find out there whose email address you
  know; a person who is not known reads in the email that a chat is not possible. This needs a mail server, unless
  your website says who its visitors are.
- **Privacy notice.** A short text with a link, for each language of the chat. It can be there to read, or
  the visitor has to agree to it. Relay keeps with the conversation when they agreed and to which words. The same
  browser is asked again only after you change the words.

What is asked in your own words, such as the name of a field, reads the same in every language.

### Codes by email

An agent can also ask for a code during a chat: **Ask for a code** in the panel about the customer. The
customer types it in the chat, and their email address counts as verified from then on, on their contact
too. A code has 6 digits, works for 10 minutes and allows 5 attempts. An email address gets at most 3 codes an
hour and 10 a day.

## Recognised visitors

When your website knows who a visitor is (they are signed in there), it can tell the widget, so
they are not asked their name and email and their conversations join one contact. Set
**Administration → Conversation settings → Identity secret** to a long random value that only your website and
Relay know. Your website then puts a token on the widget's script tag:

```html
<script src="https://chat.example.com/widget/loader.js" data-identity="TOKEN" async></script>
```

The token is `PAYLOAD.SIGNATURE`: `PAYLOAD` is the base64url of a JSON object with `id`
(the customer's id in your system), `name`, `email` and `exp` (expiry in Unix seconds, at most
seven days ahead), and `SIGNATURE` is the base64url HMAC-SHA256 of the `PAYLOAD` text with the
secret. Make it on your server for each page; never put the secret in the page. A token that is
unsigned, altered, expired or signed with another secret is ignored, and the visitor is asked
who they are as usual.

## What a visitor sees in the chat

- **Typing.** The visitor sees that an agent is writing to them, and the agent that the visitor is
  writing. Neither sees what, until it is sent. A visitor is not told of an internal note or a thread.
- **New answers.** When the chat is closed, its button counts the answers the visitor has not seen, and a
  short tone sounds, at most once in three seconds and in one tab only. An answer that the visitor reads
  at once in another tab makes no sound. **Mute sounds** in the menu of the chat (**More**) turns the tone
  off in that browser. Most browsers allow sound only after the visitor has pressed something on the page.
  An answer counts as read once the end of the chat is in view; where read receipts are on, agents
  can see that too.
- **Formatting.** Bold, slanted and struck text, lists, quotes, code, tables and links show as they do for
  agents; visitors can write them too, and pick an emoji. A link shows the website it leads to. A link whose
  words name another website than its own shows its URL in full, and only that URL can be pressed. A
  message cannot bring HTML, script, style or a picture from elsewhere into the chat or your website.
- **Who speaks.** People have their name above a message, a bot has **(Bot)** after its name, and what Relay
  itself says stands in the middle without a name.

## Leaving a chat

The menu at the top of the widget (**More**) has what a customer can do with a chat that is going on:

- **Another department.** The customer chooses a department that is open, and waits there. The agent
  who had the chat no longer has it, and whoever takes it reads in the conversation where it was moved.
  Forwarding rules are for agents: a customer may choose every department that is offered before a
  chat. It is not offered when there is no other open department.
- **Open in a window.** The chat goes on in a small window of its own, which stays when the customer
  leaves your website. The link to it works once, for five minutes, and only for the customer it was
  made for. The window forgets the customer when it is closed.
- **End chat.** The customer is asked to confirm, and the conversation is closed. The agent reads that
  the customer ended it. Tags or a summary that a department requires are never asked of a customer;
  add them afterwards if you need them.

Colleagues see a picture that a customer puts in the text of a message as a link. It is only opened
when somebody presses it, so a customer cannot find out when a message was read.

## The look of the widget

**Administration → Conversation settings** has a part **Look and texts of the widget**, with a preview:

- **Texts.** The title, the welcome line and the offline line, for each language. Customers read the
  language of their browser. An empty title uses the English one; an empty welcome or offline line uses
  the standard text in that language.
- **Position on the page.** Bottom right or bottom left. A page can ask for the other side with
  `data-position="left"` or `data-position="right"` on the script tag.
- **Logo of the widget.** A PNG, JPEG or WebP image of up to 1 MB, for all languages.
- **Name of the agent.** With **Hide the name**, customers read "Customer service" in their own language:
  in the chat, while somebody is typing, and in the transcript they ask for. The name never leaves the
  server. Bots keep their name, so that it is clear that they are no person. A name that an agent types
  in a message is not hidden.

### A style sheet of your own

**Style sheet for the widget** takes CSS that comes after Relay's own styles, up to 50,000 characters.
It chooses what to style by these names, which stay the same from one version to the next. The names of
classes do not.

| Name                               | What it is                                          |
| ---------------------------------- | --------------------------------------------------- |
| `launcher`, `count`                | The round button, and the number of new messages    |
| `panel`                            | The open widget                                     |
| `head`, `logo`, `title`            | Its top, with the logo and the title                |
| `greeting`                         | A greeting that comes by itself                     |
| `form`, `field`, `button`          | The questions before a chat, and their button       |
| `messages`                         | The list of messages                                |
| `message-visitor`, `message-agent` | One message of the customer, or of your side        |
| `composer`, `send`                 | Where the customer writes, and the button beside it |
| `menu`, `dialog`                   | The menu, and a question or form above the chat     |
| `card`, `buttons`                  | What bots and extensions show, and their buttons    |
| `call`                             | That somebody calls, and the way back to the call   |

```css
[data-part='head'] {
  background: linear-gradient(90deg, #0f172a, #1e3a5f);
}
[data-theme='dark'] [data-part='message-agent'] {
  border-radius: 6px;
}
[data-part='send']:hover {
  background: #1e3a5f;
}
```

A rule can set colours, backgrounds, borders, rounded corners, shadows, fonts, the size and spacing of
text, padding and gaps. Sizes have an upper limit, so that the chat always has room: 16px for padding and gaps,
4px for borders and 20px for text. The settings page names the first line that cannot be
used, and refuses to save it. The sheet cannot do these things:

- Load anything: `url()`, `@import` and `@font-face` are refused, so no other website learns who opens
  the chat. Fonts have to be on the customer's device.
- Move a part of the widget, take it away or put text in it. Colours are yours to choose, so check that every text
  can be read, in light and in dark.
- Style the name above a message, the mark of a bot or the privacy notice.

Visitors who ask their device for more contrast get Relay's own colours, without your style sheet. To repair a style
sheet, choose **Open without the style sheet** under the preview: that shows the widget as it is without yours.

### Light or dark

The widget looks the way your page does: it follows the `color-scheme` your styles declare, also
when your page switches while the visitor reads. If your page is dark without declaring it, say so
on the script tag with `data-theme="dark"`; `light` and `system` (follow the visitor's device) work
the same way. A visitor whose device asks for more contrast gets the high-contrast version.

## Steering the chat from your website

Your pages can open the chat, fill it in and hear what happens. The lines for that are under **Customer
conversations → Set-up → Chat on your website**, with a button to copy them:

```html
<script>
  window.relayChat =
    window.relayChat ||
    function () {
      (window.relayChat.q = window.relayChat.q || []).push(arguments);
    };
</script>
<script src="https://chat.example.com/widget/loader.js" async></script>
```

The first part keeps what your page asks until the chat is there. A website that only has the script tag
keeps working, and does not need it.

| Call                               | What it does                                                                                                                                               |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `relayChat('open')`                | Opens the chat. After a press on your page, the visitor goes on typing in it.                                                                              |
| `relayChat('close')`               | Closes it.                                                                                                                                                 |
| `relayChat('toggle')`              | Opens it when it is closed, and the other way round.                                                                                                       |
| `relayChat('hide')`                | Takes the chat and its button off the page, until `show`. Greetings wait; answers count and sound.                                                         |
| `relayChat('show')`                | Puts it back.                                                                                                                                              |
| `relayChat('fill', { … })`         | Fills in `name`, `email`, `phone`, `department` (its name), `message`, or your own fields by key under `fields`. What the visitor typed is never replaced. |
| `relayChat('identify', token)`     | Says who the visitor is, with a token as under [Recognised visitors](#recognised-visitors); `null` takes it back.                                          |
| `relayChat('reset')`               | Forgets the conversation and what was filled in, also what is on its way. Call it when your customer signs out.                                            |
| `relayChat('signal', name)`        | Tells a greeting that waits for this name that its moment is there: up to 60 letters, digits, dots, dashes or underscores.                                 |
| `relayChat('page', { … })`         | Says which page this is, with `url` and `title`, for a site that shows another page under the same URL. Everywhere else the widget sees it itself.         |
| `relayChat('on', event, handler)`  | Calls your function each time something happens.                                                                                                           |
| `relayChat('off', event, handler)` | Stops that.                                                                                                                                                |

A mistake in a call is explained in the console of the browser, and never stops the chat or your page.
After `reset` the conversation itself stays with your agents; only this browser no longer has it.

| Event          | When                                  | What your function gets                                          |
| -------------- | ------------------------------------- | ---------------------------------------------------------------- |
| `ready`        | the chat is there                     | `online`: whether you are open and there is room in the queue    |
| `opened`       | the chat opens                        | `by`: `visitor`, `page`, `trigger` (a greeting) or `call`        |
| `closed`       | the chat closes                       | `by`, as above                                                   |
| `started`      | a conversation begins                 | nothing                                                          |
| `message`      | there is a new message                | `from`: `visitor`, `agent`, `bot` or `relay`; and `at`, the time |
| `unread`       | the number of unread answers changes  | `count`                                                          |
| `status`       | the conversation moves on             | `status`: `queued`, `open`, `on_hold` or `closed`                |
| `ended`        | the conversation ends                 | `by`: `visitor`, `agent`, `silence`, or `left` (while waiting)   |
| `rated`        | the visitor gives a score             | nothing                                                          |
| `offline_sent` | the visitor leaves a message by email | nothing                                                          |
| `greeting`     | a greeting is for your page           | `name`: the name you gave the greeting                           |

Other scripts run on your pages as well, so an event says **that** something happened, and never what was
said, by whom, or which score was given.

```html
<button onclick="relayChat('open')">Ask us</button>
<script>
  relayChat('on', 'unread', function (event) {
    document.title = event.count ? '(' + event.count + ') Shop' : 'Shop';
  });
</script>
```

**Content security policy.** Where your website has one, allow your Relay server in `script-src` and in
`frame-src`; put your own calls in a file of your website when inline scripts are not allowed. The chat
needs nothing else: no `unsafe-inline`, no `unsafe-eval` and nothing under `style-src`. Do not put a fixed
`integrity` value on the script tag: the loader changes when Relay is updated.

**Browsers.** Relay's tests run the chat in Chromium. Look at your page in Firefox, Safari and on a phone before you
put it online.

## Greetings, pages and buttons

### Greetings

Under **Customer conversations → Set-up → Proactive greetings** you decide when the widget says something
first. A greeting is given once per visit, and only while the visitor has no chat and the chat is closed.
A visitor who dismisses one gets no other in that visit. A visit covers every tab of their browser, and ends
when they went to no page for half an hour. Everything you set has to hold:

- **The page.** A piece of the URL that has to be in it, and one that must not be. The URL counts with
  everything in it, also what follows the question mark.
- **Time.** The seconds on this page, and the seconds on the website. What only changes behind a `?` or `#`, such
  as a filter or a place on the page, is the same page.
- **The visitor.** How many pages they saw, whether they were here before, the language of their browser, and
  whether they use a phone. For this the browser keeps a number and a time, and no pages.
- **The mouse leaves the page at the top**, on a computer: often somebody about to close it.
- **A signal.** Your website says when, for example with `relayChat('signal', 'basket.abandoned')`.
- **An agent is available**, asked at the moment the greeting is due.

Of the greetings that fit a page, the one you made first is given, at its own time; the others wait for it. One
that waits for a signal or for the mouse goes first when it is due sooner. What happens then is your choice:

| Choice                    | What the visitor sees                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| Open the chat             | The chat opens with the greeting. On a small screen it stands beside the button instead. |
| Show it beside the button | A small card with **Reply** and **Dismiss**. The page stays free, and keeps the focus.   |
| Tell the page             | Nothing. Your page gets the event `greeting` with its name, to do something of its own.  |
| Ask another service       | What your own service answers, or nothing.                                               |

When somebody replies, the agent reads above the conversation what the widget said. A greeting can have
formatting like any message, and words of its own for each language.

### Asking another service

With **Ask another service**, Relay sends your service a `POST` with `x-relay-event: widget.trigger`. It is signed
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

`page` comes without what follows a `?` or `#`. `customerId` is there for
[recognised visitors](#recognised-visitors) only. Your service answers within three seconds:

```json
{ "show": true, "message": "Free delivery today", "sender": "Shop", "open": false }
```

or `{ "show": false }`. The message has up to 500 characters and the whole answer up to 4 KB. Every other
answer counts as a failure: visitors see no greeting, and the list says what went wrong. After ten failures
in a row Relay leaves the service alone for five minutes. **Try it** asks it at once, about a page that
does not exist. Relay calls only what other integrations may call too: a service in your own
network has to be allowed first.

### Pages a visitor goes to

While a conversation goes on, its agent sees under **Pages visited** which pages of your website the customer
goes to. The newest five are shown, and all of them when the agent asks. Each opens in a new tab. Relay
keeps the title and the URL without what follows a `?` or `#`, the newest hundred per
conversation, and nothing of before or after the chat. They go when the conversation is deleted, and they are
in a customer's data when you export it. Say so in your privacy statement.

### Buttons to choose from

**Ask with buttons** under the message box sends a question with two to ten answers. In the widget the customer
presses one. Their answer appears as a message, and the button they chose is marked. An answer counts once, also
when they press in two tabs. When you edit the question its buttons go.

On a messaging channel the customer gets the answers as a list with numbers. A reply with exactly the words of an
answer counts as a press. So does its number, as long as nothing else was sent to them after the question. A
question that did not arrive cannot be answered.
There are no buttons by email or telephone.

## Calling a visitor on your website

An agent who is chatting with somebody on your website can call them, with voice or with video. **Call**
and **Video call** are at the top of the conversation. Whoever leads the conversation can call as well,
after joining it.

- The chat opens on the website and rings, on every page of it that the visitor has open. When the
  visitor goes to another page, it rings on there. A page that hides the chat shows it for as long as
  there is a call.
- The visitor chooses **Answer**, **Answer with video** or **Decline**. The call is in a window of its own,
  so it goes on while they look around on the website. **Back to the call** in the chat takes them
  back to it.
- After half a minute without an answer the call stops. The conversation says that the customer did not answer,
  or that they declined.
- When the visitor is not on your website, Relay says so at once and calls nobody.

A visitor gets the pass of this one call and nothing else of your workspace. They cannot begin a call,
share their screen, add people, record or mute others. With **Hide the name** they do not see the name of
the agent, in the call either.

The call ends with the conversation: when it is closed, deleted, given to a colleague or put back in the
queue. The colleague who has it then can call again. During a call a conversation is not closed or put on hold for
silence, and while it rings it does not go to somebody else for want of an answer. A customer on hold who picks up is on
hold no more.

When the agent's page reloads or their network drops, the customer stays in the call for a minute, in which the agent can
join again.

A visitor is asked before a call is recorded, like everyone else in it. The recording comes in the
conversation as an internal note, so the visitor does not get it, and is deleted with the conversation.
A colleague is not added to the call: invite them to the conversation first, and they can join.

You need calls and a media server for this (see [Calls](calls.md)). Agents need the right to answer
customers, and not the right to start calls. **Calls to customers** under
**Administration → Conversation settings** turns it off. It works in chats on your website, and not with customers on email, messaging channels or the phone.
