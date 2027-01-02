# Livechat: routing and teams

[Documentation](README.md) › Livechat: routing

Who answers a customer, when, and what happens if nobody does. Set up agents and departments first. Everything after
that is optional. The settings that depend on time are off until you turn them on.

## Agents, departments and hours

- **Agents** are the people with the **Customer service** role, given under **Administration → Users**. Under **Customer
  conversations → Set-up → Agents** you see who is available and how many conversations each agent has. You can also set
  the maximum number of conversations and the skills of an agent. Agents do not get customers while they are away or at
  their maximum.
- **Roles.** A **Customer service manager** sets everything up and sees every conversation. A **Customer service
  supervisor** leads [units](#units-enterprise). You can change what each role may do under **Administration → Roles**.
- **Departments** are under **Customer conversations → Set-up → Departments**. For each department you choose its agents
  and whether customers can choose it. Under **Conversation routing** you choose how a customer gets to an agent: agents
  pick from the queue themselves, round robin, or the agent who is least busy. Conversations without a department follow
  **Administration → Conversation settings → Conversation routing**.
- **Business hours** apply once you tick **Only open during business hours** under **Administration → Conversation
  settings**, with the time zone next to it. Set the hours under **Set-up → Business hours**. A department can have its
  own hours. Otherwise it follows the general ones. The widget shows when a department is closed.
- **Skills.** Give agents skills, such as `billing` or a language as `lang:nl`, and give a department the skills that
  its conversations need. The widget passes the visitor's language as `lang:xx`. A skill only limits the choice if at
  least one agent in the department has it, so a customer never waits for a skill that nobody has.

## The queue

Customers who wait in the chat on your website see their place in the queue of their department. With Enterprise they
also see roughly how long it takes, if an agent is available and there have been enough conversations to calculate it
from.

- **Who gets a customer first.** First the owner of the contact, then the agent who helped them last, then the others,
  in the way the department assigns customers. If the owner is not there, somebody else helps, so a customer never waits
  for one person. You can turn the first two off with **Prefer the owner of the contact** and **Prefer the last agent**,
  under **Administration → Conversation settings**. Both must be agents of the department the customer is in. If agents
  pick from the queue, Lockroom only assigns a customer to the owner.
- **How many can wait.** If more customers are waiting than **Maximum queue length** allows, or than the department
  allows under **Customers waiting at most**, new visitors get the offline form. Only customers in the chat window
  count.
- **How many one agent can have.** Each agent has a maximum. A department can set a lower one for its own conversations.
  It also applies when a supervisor assigns or hands over a conversation.

## What works by the clock

These settings are under **Administration → Conversation settings**. All of them are off until you set them.

- **When an agent goes offline.** After **Offline after minutes without Lockroom open**, their open chats stay with them
  (the default), go back to the queue, or are closed. Nothing happens if an agent reloads the page, if the connection
  drops for a moment or if Lockroom restarts. This only applies to chats on your website. Conversations by email, telephone
  and the messaging channels stay with the agent. On a phone, an agent who closed the app counts as offline.
- **Pass on after seconds without an answer.** If the agent of a chat does not answer, it goes to somebody else, or
  waits in the queue again. The same agent does not get it again right away, unless nobody else is left. In that case
  the time doubles each time, up to an hour. After a hold the seconds start again. This also works for a bot that
  answers first and on messaging channels, but not for email and telephone.
- **Put on hold after minutes of silence.** If the last message in a conversation was yours, the conversation goes on
  hold and no longer counts towards the limit of its agent. It opens again when somebody writes. Set this time shorter
  than the next one.
- **Auto-close after minutes of silence** closes a conversation in which nobody wrote for that long, and sends the
  **Auto-close message**. This never closes the chat of a customer who is waiting, or a conversation in which somebody
  writes at the last moment.
- **Close a waiting chat after minutes away.** A chat is closed if the customer left your website before an agent
  answered. In the reports, this customer gave up.

The time in which Lockroom itself was off does not count as silence. After a start, Lockroom does not close conversations or
put them on hold because of silence for the first half hour, or for the minutes you set if those are fewer. For the
first two minutes, it also does not close chats because the customer left.

When agents come back, they see how many conversations went back to the queue, and why. The customer sees that Lockroom is
looking for a colleague, but never who was away.

## Bots that answer first

Under **Customer conversations → Set-up → First responder** you choose who replies to new
conversations before people do:

- **The answers bot**, which is built in. It uses the questions and replies that you write there, and answers if most of
  the words of one of your questions appear in what the customer wrote. If it has no reply, or the customer asks for a
  person, it says that it is finding someone. It then passes the conversation to the queue with a note that says what it
  could not answer.
- **Your own bot account** (see Integrations). It gets new conversations, receives each customer message through an
  outgoing webhook with the `livechat.message` event, answers with its token like any bot, and hands over with
  `POST /api/v1/livechat/conversations/{roomId}/handover` and a `note` for the agent.

When a bot hands over a conversation, it leaves it, and no bot answers that conversation again.

## Priorities and targets (Enterprise)

Every conversation has a priority. Lockroom comes with four: Urgent, High, Normal and Low. Under **Customer conversations →
Set-up → Priorities** you can add your own, up to twenty in total, rename them, choose a colour and put them in order.
The top one goes first in the queue. New conversations get Normal, so you can rename that one but not delete it. If you
delete another priority, its conversations get Normal. Reports keep what they counted.

Each priority can have three targets. An empty field means there is no target.

| Target              | Runs from                                       | Until                      |
| ------------------- | ----------------------------------------------- | -------------------------- |
| First answer within | the customer starts waiting for a person        | a person answers           |
| Next answer within  | the customer writes after an answer             | a person answers           |
| Resolved within     | the conversation begins, or a bot hands it over | the conversation is closed |

- A bot's answer does not end a target, and while a bot has the conversation no target runs.
- With **Business hours only**, the time of a target pauses while you are closed. A day is 24 of those hours.
- While a conversation is on hold, the time to a resolution pauses. It continues when the conversation does.
- If you change a target, current conversations follow the new one.

When 20% of the time is left, Lockroom warns the agent who has the conversation, and any colleague who was asked to help.
You can change that percentage under the priorities. If nobody has the conversation yet, Lockroom warns the agents who
could take it. They also get a warning when a target is missed, and people who may see the board of customer service see
it on their screen. Each warning comes once, even if Lockroom runs on more than one server.

If a conversation is already late when you set a target, it is shown as late, without an alert.

## When a customer needs an agent

Agents do not have to keep the queue open. Wherever they are in Lockroom, a bar at the top says when a customer is waiting,
when they get a conversation, and when a target is nearly or already missed. They can take or open the conversation from
there. The bar disappears as soon as a colleague has the customer. The number on the icon of customer conversations
counts who is waiting and who wrote something new.

- Lockroom only tells agents about a waiting customer if they are **Available**, are in the right department and can take
  another chat. They hear it once for each time the customer waits.
- When a customer writes in your own conversation, you get the same notification as for a direct message.
- If Lockroom is not in front, the alert is a notification of the computer or the phone.

Agents choose under **Settings → Notifications** which sound they hear for a waiting customer, and whether it repeats
every 20 seconds until someone takes the chat. It stops after five minutes, or when they choose **Silence**. Agents who
are Busy, have paused notifications or are in their quiet hours do not hear anything and do not get a notification.
Agents do not get email about what customers write.

## Messages left while nobody is there

If you are closed, or too many customers are already waiting, the widget shows a form. Lockroom mails what customers write
there to **Email for offline messages**, or to the customer service managers if that is empty. If you are open but
nobody is available, customers wait in the queue, because only business hours close the chat.

With **Put offline messages in the queue**, under **Administration → Conversation settings**, such a message also waits
in the queue, as an email conversation:

- The form then also asks for a department, if [your questions](livechat.md#before-a-chat) include one.
- You answer by email, which needs a mail server. If customers should be able to write back, connect a mailbox under
  **Set-up → Channels** ([Email inboxes](livechat-channels.md#email-inboxes)).
- Each message is a separate conversation that says **Left while nobody was there**. Anybody can fill in the
  email address of somebody else, so it says **Not verified** and does not change a contact you already have.

## Working together

- **Invite a colleague.** The agent of a conversation can invite up to ten colleagues, with a note. They can read all of
  it and answer the customer, but only its agent can close it, put it on hold or hand it over. The conversation is under
  **With colleagues** in their list. The invitation does not give access to other conversations. They lose access when
  they leave, when you remove them, or when the conversation closes.
- **Back to the queue.** An agent who cannot continue can give the conversation back, with a note for the next agent.
  They do not get it again right away.
- **Hand over.** To a colleague or a department, with a note if you like. The list shows who is at their maximum or away
  and which departments are closed.
- **Where a department can hand over to.** Under **Set-up → Departments** you can limit this to the departments you
  choose. Its agents can then also only hand over to colleagues in those departments. This applies to agents. It does
  not apply to people who run customer service, or to customers, who can choose any department you show.
- **Falls back to.** Another department takes over if this one is closed or full, or if nobody there is available. If
  you set minutes, it also takes over once a customer has waited that long. The customer sees who takes over. If the
  other department cannot help either, the next one in line takes over. Departments cannot fall back on each other in a
  circle. The chat on your website shows a department as open as long as a department that takes over from it is open.
  Customers do not see the name of a department that they cannot choose.
- **Deleting a department** does not delete its conversations. Its canned responses are deleted, and every department
  can then use the tags that only it used. Lockroom tells you this before you confirm.

Supervisors can join a conversation from **Customer conversations → Monitoring → Watch**, and leave it in the same way.
Inviting, giving back and handing over are three permissions, under **Administration → Roles**.

### Canned responses

In a customer conversation, type `!` and a shortcut, a word of the text or a tag, and choose the response.

- **For whom.** For everyone. With Enterprise also for one department or only for yourself. Every agent can find the
  page under **Customer conversations → Canned responses**. Nobody sees somebody else's personal responses. To add one
  for others, you need the permission **Manage shared canned responses**, which managers and supervisors have. Once
  there are units, supervisors can only add them for the departments they lead.
- **Placeholders.** `{{name}}`, `{{first_name}}`, `{{email}}`, `{{phone}}`, `{{agent}}`, `{{department}}` and your own
  contact fields, such as `{{field.city}}`, are filled in for the current conversation. In the chat on your website,
  Lockroom only fills in the details of a contact if it is certain that the visitor is that contact. A placeholder without
  a value stays visible, and Lockroom does not send the message to a customer until you fill it in.
- **Tags** of a response help you find it. They do not tag the conversation.

### Tags by department

Every department can use a tag until you choose which ones do, under **Set-up → Tags**. Agents only see the tags for the
department of the conversation and those for everyone. A conversation keeps its tags when it goes to another department.

## On hold, handed over and closed

- **On hold.** An agent can put a conversation on hold, for example to find something out. It opens again, for the same
  agent, as soon as the customer or an agent writes. **Resume** does the same without a message. After an internal note
  it stays on hold.
- **Two people at the same moment.** The first action counts. The other agent gets a message that the conversation
  changed or is closed, and sees its current state. A closed conversation stays closed. Agents can still write notes in
  it and change its tags, but what they write there no longer reaches the customer. After closing, the customer only
  gets Lockroom's own goodbye message and the question for a score. A customer who comes back starts a new conversation.
- **Agents who stop.** If someone is deactivated or no longer has a role with **Answer customer conversations** (changed
  by an administrator, by editing the role, or by single sign-on or the directory), their open conversations go back to
  the queue. If they have no other task in customer service, they also leave the conversations they took part in. This
  happens at once. If Lockroom cannot see the change right away, it happens within about a minute while the server runs.

### Before closing (Enterprise)

A department can ask for **at least one tag**, **a closing note**, or both before one of its conversations is closed.
Turn it on under **Set-up → Departments → Edit → Before closing**. It applies to everybody who closes one, including
managers.

Customers can always leave, and Lockroom still closes conversations after a silence. Such a conversation shows **Tag
missing** or **Note missing** in the list and next to the messages, and its agent can add it later. Conversations that
were closed before you turned this on show the same.

## Units (Enterprise)

A unit is a group of departments with its own supervisors, for example for a country or a brand. Make units under
**Customer conversations → Set-up → Units**. Give the unit a name, tick its departments, and tick who leads it. A
department can be in one unit at most. Anyone with the role **Customer service supervisor** can lead one or more units.

Without units, every agent can open every customer conversation. Once there is a unit:

- **Managers** see and do everything, as before.
- **Supervisors** see the conversations, the board, the reports and the agents of the departments they lead. There they
  can do what the agent of a conversation can: hand it over, put it on hold or close it. If somebody with that role does
  not lead a unit yet, Lockroom tells them so.
- **Agents** see the conversations of every department in the units their own departments are in, their own
  conversations, and those a colleague invited them to.
- **Conversations without a department** can be opened by everyone in customer service. Only managers
  lead them.
- **A department in no unit** is seen by its own agents and by managers.

This applies everywhere: in lists, searches, files, exports, notifications, contacts and answers from the assistant. A
conversation belongs to the unit of the department it was in last, so after a handover to another unit it is no longer
visible here. People who joined to watch then leave it. People who were invited stay.

- People who may read one of the conversations of a **contact** can open the contact, and only see those conversations.
  Everyone in customer service can open a contact without conversations. Only a manager can delete a contact who also
  has conversations in another unit.
- **Deleting a department** leaves its conversations without one, so everyone in customer service can open them again.
  If you do not want that, first move or [delete](livechat-customers.md#deleting-conversations-and-customers) them.
- **When the licence ends** the units stay as they are, so nobody suddenly sees more. You can still remove supervisors
  and delete units. You need a licence to make new ones.

## Asking an outside service

Another system can decide who gets a customer, for example your own planning or customer database. Enter its URL under
**Set-up → Ask an outside service**, and how many seconds it has to answer, from 1 to 10. Lockroom shows the signing secret
once, so copy it then. If you make a new one, the old one stops working. **Try it** sends a made-up customer.

Lockroom asks each time a customer starts waiting: at the start, after a bot, and when a conversation goes back to the
queue or to another department. It does not ask while a bot has the customer or a telephone rings. The question is a
`POST` with `X-Lockroom-Event: livechat.route`, signed like an [outgoing
webhook](api-guide.md#check-an-outgoing-webhooks-signature):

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

`reason` is `new`, `bot_handover`, `given_back`, `handed_over`, `unanswered`, `agent_offline` or `fallback`. `agents`
are those of the department, or all agents if there is no department. The first message is cut off after 500 characters.
Phone numbers (a customer whom you only know by phone number has no name here), [own
fields](livechat-customers.md#own-fields), IP addresses, later messages and files are not sent.

Answer with status 200 and any of these, or with `{}` to leave it to Lockroom:

```json
{ "agent": "nina", "department": "Sales", "priority": "high", "tags": ["quote"] }
```

- `agent` is a username or an id. The agent must be available and below their limit, which always applies. The rules
  about [handing over between departments](#working-together) do not apply.
- `department` is a name or an id. Without an agent, the rules of that department decide. If a department already fell back to another one for this customer, it does not get them again.
- `priority` is the key of a priority, and needs Enterprise. `tags` must be in your list and are added to the existing
  ones.

Lockroom ignores the parts it cannot use and applies the rest. The line under the form says which part it ignored. Until
there is an answer, Lockroom does not assign the customer. An agent can still take them, and then the answer no longer
counts. If the answer is late or an error, your own rules decide at once. After three of those in a row, managers see
that the service does not answer. Lockroom keeps asking. The rules for other integrations also apply here, so you must
first allow a service in your own network.

## Phone calls (Enterprise)

If you connect a telephone exchange, a department can have a phone number. Calls to it ring for its available agents and
become conversations. See [Telephony](telephony.md#customer-service-by-telephone).
