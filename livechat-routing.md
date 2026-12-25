# Livechat: routing and teams

[Documentation](README.md) › Livechat: routing

Who answers a customer, when, and what happens when nobody does. Set up agents and departments first; everything after that
is optional, and what works by the clock is off until you turn it on.

## Agents, departments and hours

- **Agents** are the people with the **Customer service** role, given under **Administration → Users**. Under
  **Customer conversations → Set-up → Agents** you see who is available, how many conversations each of them has, and
  set how many they can have at most, and their skills. An agent gets no customer while they are away or have no room.
- **Roles.** A **Customer service manager** sets everything up and sees every conversation. A **Customer service
  supervisor** leads [units](#units-enterprise). What each may do can be changed under **Administration → Roles**.
- **Departments** are under **Customer conversations → Set-up → Departments**. Of each you choose its agents, whether
  customers can choose it, and under **Conversation routing** how a customer gets to somebody: agents pick from the queue
  themselves, round robin, or whoever is least busy. Conversations without a department follow **Administration →
  Conversation settings → Conversation routing**.
- **Business hours** apply once you tick **Only open during business hours** under **Administration → Conversation
  settings**, with the time zone beside it. The hours themselves are under **Set-up → Business hours**. A department can
  have hours of its own; without them it follows the general ones. The widget shows a closed department as closed.
- **Skills.** Give agents skills, such as `billing` or a language as `lang:nl`, and a department the skills its
  conversations need. The widget passes the visitor's language as `lang:xx`. A skill only narrows the choice when at
  least one agent in the department has it, so a customer never waits for a skill nobody was given.

## The queue

A customer who waits in the chat on your website sees their place in the queue, counted within their department. With
Enterprise they also see roughly how long it takes, once there have been conversations to calculate it from and as long
as an agent is available.

- **Who gets a customer first.** The owner of the contact, then the agent who helped them last, then the
  others as the department assigns. When the owner is not there, somebody else helps; the customer never waits for one
  person. **Prefer the owner of the contact** and **Prefer the last agent**, under **Administration → Conversation
  settings**, turn the first two off. Both have to be agents of the department the customer is in. Where agents pick
  from the queue, only the owner is given a customer.
- **How many can wait.** When more customers wait than **Maximum queue length** allows, or than the department allows
  under **Customers waiting at most**, new visitors get the offline form. Only customers in the chat window are counted.
- **How many one agent can have.** Each agent has a maximum. A department can set a lower one for its own conversations;
  a supervisor who assigns or hands over a conversation is held to that as well.

## What works by the clock

These settings are under **Administration → Conversation settings**. All of them are off until you set them.

- **When an agent goes offline.** After **Offline after minutes without Relay open**, their open chats stay with
  them (the default), go back to the queue, or are closed. Reloading the page or a connection that drops
  for a moment does nothing, and neither does a restart of Relay. It counts only for chats on your
  website: email, telephone and the messaging channels stay. On a phone, an app that is closed counts as
  offline.
- **Pass on after seconds without an answer.** A chat whose agent has not answered goes to somebody else, or waits in
  the queue again. It is not offered to the same agent again straight away, unless nobody else is left; then it takes
  twice as long each time, up to an hour. After a hold the seconds begin again. This works for a bot that answers first
  as well, and on messaging channels, but not for email and telephone.
- **Put on hold after minutes of silence.** A conversation whose last message was yours goes on hold, and no longer
  counts for the limit of its agent. It opens again when somebody writes. Set it shorter than the next one.
- **Auto-close after minutes of silence** closes a conversation in which nobody wrote for that long, and sends the
  **Auto-close message**. Waiting customers are never closed this way, nor is a conversation in which somebody writes at
  the last moment.
- **Close a waiting chat after minutes away.** A chat is closed when the customer has left your website before an agent
  answered. It is counted as given up.

The time in which Relay itself was off is nobody's silence. After a start, a conversation is not closed or put on hold for
silence for the first half hour, or for the minutes you set when those are fewer, and no chat is closed as left for two
minutes.

An agent who comes back sees how many conversations went back to the queue, and why. The customer reads
that Relay is looking for a colleague, and never who was away.

## Bots that answer first

Under **Customer conversations → Set-up → First responder** you choose who replies to new
conversations before people do:

- **The answers bot**, built in: it answers from the questions and replies you write there,
  when most of the words of one of your questions appear in what the customer wrote. When it has
  no reply, or the customer asks for a person, it says it is finding someone and hands the
  conversation to the queue with a note saying what it could not answer.
- **A bot account of your own** (see Integrations): it holds new conversations, hears each
  customer message through an outgoing webhook with the `livechat.message` event, answers with
  its token like any bot, and hands over with
  `POST /api/v1/livechat/conversations/{roomId}/handover` and a `note` for the agent.

A bot that hands a conversation over leaves it, and no bot answers that conversation again.

## Priorities and targets (Enterprise)

Every conversation has a priority. Relay brings four: Urgent, High, Normal and Low. Under **Customer
conversations → Set-up → Priorities** you add your own, up to twenty in all, rename them, choose a colour and put them in
order: the top one goes first in the queue. New conversations get Normal, which is why that one can be
renamed and not deleted. When you delete another, its conversations get Normal; reports keep what they
counted.

Each priority can have three targets. An empty field means there is no target.

| Target              | Runs from                                       | Until                      |
| ------------------- | ----------------------------------------------- | -------------------------- |
| First answer within | the customer waits for a person                 | a person answers           |
| Next answer within  | the customer writes after an answer             | a person answers           |
| Resolved within     | the conversation begins, or a bot hands it over | the conversation is closed |

- A bot's answer does not end a target, and while a bot has the conversation no target runs.
- With **Business hours only** a target stands still while you are closed. A day is 24 of those hours.
- On hold, the time to a resolution stands still. It goes on when the conversation does.
- When you change a target, conversations that are going on follow the new one.

The agent who has the conversation, and any colleague who was asked to help, are warned when 20% of the
time is left. You can change that percentage under the priorities. A conversation nobody has yet warns
the agents who could take it. Once a target is missed, they hear that too, and whoever may see the board
of customer service sees it on their screen. Each warning comes once, also when Relay runs on more than
one server.

What was already late at the moment you set a target is shown as late, without an alert.

## When a customer needs an agent

An agent does not have to keep the queue open. Wherever they are in Relay, a bar at the top says when a
customer waits, when a conversation is given to them, and when a target is nearly or already missed.
From there they take or open the conversation. The bar goes away as soon as a colleague has the
customer. The number on the icon of customer conversations counts who waits and who wrote something new.

- A waiting customer is told only to agents who are **Available**, who are in the right department and
  who have room for another chat. They hear it once for each time the customer waits.
- What a customer writes in your own conversation is told as a direct message.
- When Relay is not in front, the alert comes as a notification of the computer or the phone.

Agents choose under **Settings → Notifications** which sound a waiting customer makes, and whether it
repeats every 20 seconds until someone takes the chat. It stops after five minutes, or with **Silence**.
Somebody who is Busy, has paused notifications or is in their quiet hours hears nothing and gets no
notification. Agents get no email about what customers write.

## Messages left while nobody is there

When you are closed, or too many customers wait already, the widget offers a form. Relay mails what customers write
there to **Email for offline messages**, or to the customer service managers when that is empty. While you are open and
nobody is available, customers wait in the queue: business hours are what closes the chat.

With **Put offline messages in the queue**, under **Administration → Conversation settings**, such a message also waits
in the queue, as an email conversation:

- The form then asks for a department too, when [your questions](livechat.md#before-a-chat) include one.
- You answer by email. That takes a mail server. For customers to write back, connect a mailbox under
  **Set-up → Channels** ([Email inboxes](livechat-channels.md#email-inboxes)).
- Each message is a conversation of its own, and says **Left while nobody was there**. Anybody can fill in the
  email address of somebody else, so it says **Not verified** and changes nothing in a contact you have already.

## Working together

- **Invite a colleague.** The agent of a conversation can ask up to ten colleagues into it, with a note. They
  read all of it and answer the customer, but closing, holding and handing over stay with its agent. The
  conversation is under **With colleagues** in their list. They see no other conversation by it, and lose this
  one when they leave, when you remove them, or when it closes.
- **Back to the queue.** An agent who cannot go on gives the conversation back, with a note for whoever takes it.
  It is not offered to them again straight away.
- **Hand over.** To a colleague or a department, with a note if you like. The list says who is full or away and
  which departments are closed.
- **Where a department can hand over to.** Under **Set-up → Departments** you limit this to the departments you
  choose; its agents can then also hand over only to colleagues in those. It holds for agents, not for whoever
  runs customer service, and not for the customer, who can choose any department you show.
- **Falls back to.** Another department takes over when this one is closed or full, or when nobody there is
  available; and, if you set minutes, when a customer has waited that long. The customer reads who goes on
  with them. If the other department cannot help either, the next in line does. Departments cannot fall back
  on each other in a circle. The chat on your website shows a department as open as long as one that takes over
  from it is open. A department that customers cannot choose is not named to them.
- **Deleting a department** leaves its conversations. Its canned responses go with it, and tags that only it used are
  for every department after that. Relay says so before you confirm.

Supervisors can join a conversation from **Customer conversations → Monitoring → Watch**, and leave it in the same way.
Who can invite, give back and hand over are three permissions, under **Administration → Roles**.

### Canned responses

Type `!` and a shortcut, a word of the text or a tag in a customer conversation, and choose the response.

- **For whom.** For everyone; with Enterprise also for one department or only for yourself. Every agent finds
  the page under **Customer conversations → Canned responses**. Nobody sees the personal ones of somebody else.
  Adding one for others takes the permission **Manage shared canned responses**, which managers and supervisors have.
  Once there are units, a supervisor adds them only for the departments they lead.
- **Placeholders.** `{{name}}`, `{{first_name}}`, `{{email}}`, `{{phone}}`, `{{agent}}`, `{{department}}` and
  your own contact fields, such as `{{field.city}}`, are filled in for the conversation in front of you. On your website, the
  details of a contact are filled in only when the visitor is surely that contact. What has
  no value stays visible, and Relay does not send the message to a customer until you filled it in.
- **Tags** of a response help you find it. They do not tag the conversation.

### Tags by department

A tag is for every department until you choose which ones use it, under **Set-up → Tags**. Agents are offered only
the tags of the department of the conversation and those for everyone. A conversation keeps the tags it has when
it goes to another department.

## On hold, handed over and closed

- **On hold.** An agent puts a conversation on hold while finding something out. It opens again, for
  the same agent, as soon as the customer or an agent writes; **Resume** does the same without a
  message. Internal notes leave it on hold.
- **Two people at the same moment.** The first one has their way. The other is told that the
  conversation changed or is closed, and sees how it stands now. A conversation that is closed stays
  closed: agents can still write notes in it and change its tags, but what they
  write there no longer reaches the customer. Only Relay's own farewell and the question for a score come
  after it. A customer who comes back starts a new conversation.
- **Agents who stop.** When someone is deactivated or no longer has a role with **Answer customer conversations**
  (changed by an administrator, by editing the role, or by single sign-on or the directory), their
  open conversations go back to the queue. Whoever has no task left in customer service also leaves
  the conversations they took part in. This happens at once, and where the cause was outside Relay's sight
  within about a minute, as long as the server runs.

### Before closing (Enterprise)

A department can ask for **at least one tag**, **a closing note**, or both before one of its conversations
is closed. Turn it on under **Set-up → Departments → Edit → Before closing**. It holds for everybody who closes
one, managers included.

Customers can always leave, and Relay still closes conversations after a silence. Such a conversation shows
**Tag missing** or **Note missing** in the list and beside the messages, and its agent can add it later. The
same shows for conversations that were closed before you turned it on.

## Units (Enterprise)

A unit is a group of departments with supervisors of its own, such as a country or a brand. Make them under
**Customer conversations → Set-up → Units**: give the unit a name, tick its departments, and tick who leads
it. A department is in one unit at most. Anyone with the role **Customer service supervisor** can lead a unit, or
several.

Without units nothing changes: every agent can open every customer conversation. From the first unit on:

- **Managers** see and do everything, as before.
- **Supervisors** see the conversations, the board, the reports and the agents of the departments they lead.
  There they can do what the agent of a conversation can: hand it over, put it on hold, close it. Somebody
  with that role who leads no unit reads that none has been given to them yet.
- **Agents** see the conversations of every department in the units their own departments are in, their own
  conversations, and those a colleague invited them to.
- **Conversations without a department** can be opened by everyone in customer service. Only managers
  lead them.
- **A department in no unit** is seen by its own agents and by managers.

This holds everywhere: in lists, searches, files, exports, notifications, contacts and what the assistant
tells. A conversation belongs to the unit of the department it was in last, so handing it over to another
unit takes it out of sight here. Whoever joined to watch leaves it then; whoever was invited stays.

- A **contact** can be opened by whoever may read one of their conversations, and shows only those. One
  without any conversation can be opened by everyone in customer service. Only a manager can delete a contact who
  also has conversations of another unit.
- **Deleting a department** leaves its conversations without one, so everyone in customer service can open
  them again. Move or [delete](livechat-customers.md#deleting-conversations-and-customers) them first if that must not be.
- **When the licence ends** the units stay as they are, so nobody suddenly sees more. You can still take
  supervisors off and delete units; new ones need a licence.

## Asking an outside service

Another system can say who gets a customer, for example your own planning or customer database. Enter its
URL under **Set-up → Ask an outside service**, and how many seconds it has, from 1 to 10. Relay shows the signing secret
once. **Try it** sends a made-up customer.

Relay asks each time a customer comes to wait: at the start, after a bot, and when a conversation goes back
to the queue or on to another department. It does not ask while a bot has the customer or a telephone rings.
The question is a `POST` with `X-Relay-Event: livechat.route`, signed like an
[outgoing webhook](api-guide.md#check-an-outgoing-webhooks-signature):

```json
{
  "event": "livechat.route",
  "id": "019c…",
  "reason": "new",
  "conversation": {
    "channel": "widget",
    "department": { "id": "019c…", "name": "Sales" },
    "tags": [],
    "priority": "normal",
    "skills": ["lang:nl"],
    "pageUrl": "https://shop.example/pricing",
    "waitingSince": "2027-01-15T10:00:00.000Z",
    "firstMessage": "Do you ship to Belgium?"
  },
  "customer": {
    "contactId": "019c…",
    "name": "Mia",
    "email": "mia@shop.example",
    "owner": null,
    "returning": true
  },
  "agents": [{ "id": "019c…", "username": "nina", "open": 2, "ready": true }]
}
```

`reason` is `new`, `bot_handover`, `given_back`, `handed_over`, `unanswered`, `agent_offline` or `fallback`.
`agents` are those of the department, or all of them when there is none. The first message is cut off after 500
characters. Phone numbers (a customer known only by theirs has no name here), [own fields](livechat-customers.md#own-fields), IP addresses, later messages and files are not sent.

Answer with status 200 and any of these, or with `{}` to leave it to Relay:

```json
{ "agent": "nina", "department": "Sales", "priority": "high", "tags": ["quote"] }
```

- `agent` is a username or an id. They must be available and have room; a limit always holds. The rules
  about [handing over between departments](#working-together) do not.
- `department` is a name or an id. Without an agent, the rules of that department go on from there. One that
  this customer fell back from already does not get them again.
- `priority` is the key of a priority, and needs Enterprise. `tags` come from your list and are added to
  those there are.

What Relay cannot use is left out and the rest holds; the line under the form says which part. Until there is an
answer nobody is given the customer, but an agent can take them, and then the answer no longer counts. When
the answer is late or an error, your own rules decide at once. After three of those in a row managers see that the
service does not answer; Relay keeps asking. Relay calls only what other integrations may call too: a
service in your own network has to be allowed first.

## Phone calls (Enterprise)

With a telephone exchange connected, a department can have a phone number. Calls to it ring its available
agents and become conversations: see [Telephony](telephony.md#customer-service-by-telephone).
