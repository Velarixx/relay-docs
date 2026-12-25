# Livechat: monitoring and reports

[Documentation](README.md) › Livechat: reports

Whoever runs customer service has three pages for it, under **Customer conversations** at the side: **Monitoring** for
this moment, **Conversations** for each conversation there is or was, and **Reports** for the figures. Managers have
all three. A **Customer service supervisor** sees in them what belongs to the [units](livechat-routing.md#units-enterprise)
they lead.

## Monitoring (Enterprise)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/customer-board-dark.png" />
  <img src="images/customer-board-light.png" alt="Monitoring: how many customers wait, are being helped and are on hold, with the departments and the agents below" width="860" />
</picture>

**Monitoring** shows how it stands at this moment, for all departments or for one: how many customers
wait and how long the first of them has, how many conversations are open and on hold, how many agents are
available, and how many conversations have missed a target. Under it is every department, and every agent
with how much of their limit is taken. When you chose under **Administration → Conversation settings** what
happens **When an agent goes offline**, an agent who says they are available but has no Relay open is shown as
**Offline**: they get no customers. As long as that is **Keep their conversations**, Relay does not look at who has it
open. A manager can set an agent to available or away here.

The list below holds the first 200 conversations, those who wait on top. Choose an agent's name to see only
theirs. **Watch** shows what is said as it happens, internal notes included, and is where a supervisor joins.

The numbers renew by themselves. When the server cannot be reached the page says of when they are.

## All conversations

**Conversations** is one list of every conversation there is or was. Searching looks at the customer's name,
email address and phone number, at the subject of an email, and at what was said:

- Words are found whole. A conversation has to have all of them, but not in one place: the customer's name and
  a word of any message find it together. One word of at least three letters or digits is needed; without it only
  names, email addresses, phone numbers and subjects are searched.
- Words between quotes have to follow each other.
- What was only said between colleagues is found too, and the row says **in an internal note**.

Filter by status, department, agent, channel and period. Under **More filters** are the tag, the score, the outcome, with
Enterprise the priority, and your [own fields](livechat-customers.md#own-fields) of conversations. The filters are in the URL of
the page, so a colleague can be sent the same list; what you searched for is not, because it is often the
name of a customer.

The outcome comes from the figures of the reports. Once those are deleted, see
[What is kept of agents](#what-is-kept-of-agents), a conversation is no longer found by its outcome, and the
outcome is empty in the export.

A row opens the conversation to read. From there you can join it, hand it over, or delete it once it has
closed, as far as your role allows. With Enterprise, **Export** gives the list as you see it as a CSV file,
with at most 50,000 conversations. That also needs the right **See customer service reports**.

## Reports

**Reports** tells how many conversations there were, how many an agent answered, how fast, and what
customers thought, over the last 7, 30 or 90 days, the last 12 months or a period of your own of at most 25
months. Every edition has this per agent and per department. Enterprise adds:

- the same per channel, tag, priority and hour of the day
- the time to each next answer, the targets that were met, and the customers who gave up
- how long agents were available, and how much of that time they had a customer
- counting only the hours in which you were open
- an export of the table that is shown

How each number comes about:

- A conversation belongs to the day on which it **started**, in the time zone of your business hours. One that
  still goes on counts too, and so does one that was deleted since.
- Under a department are the conversations it had **last**. Under an agent are all those they had, so agents
  together can have more than there were. A conversation with two tags counts under both.
- The time to a first answer is only of conversations that a customer began.
- The time to close leaves out the time on hold, and conversations that nobody answered.
- A customer who gave up and got an answer later counts as given up and as answered.
- Customers who only leave the page count as given up when **Administration → Conversation settings → Close a
  waiting chat after minutes away** is set. Until then their chat goes on waiting.
- Next answers, business hours, targets and availability are counted since the upgrade that brought them; the
  page gives the date when a period begins before it.

Agents who were deleted are counted together as **Former agents**.

### What is counted

Relay keeps figures of each conversation as it happens: how long the customer waited for the first and
for each next answer, how long the conversation was on hold and how long it took, who had it and how it
ended. Waiting times are kept twice: by the clock, and within the business hours of the department (its
own, else those of the workspace).

- Only a **person's** answer counts as the first answer. What a bot says does not, and the wait begins
  when the bot hands over.
- A customer **gave up** when they left or fell silent, or hung up, before a person answered. Calling
  them back later does not change that. A conversation an agent closes without an answer, such as spam,
  is counted apart.
- An answer counts for the agent who has the conversation, also when a colleague wrote it.

### What is kept of agents

Reports per agent and their availability say how people work, so in many countries they are personal data
that a works council has a say in. Decide who sees them with the right **See customer service reports**, and
under **Customer conversations → Set-up → How long figures are kept** after how many months they are deleted.
Until you do, they are kept. What is deleted does not come back: the reports of that time stay empty, also of
conversations that are still there. Every export is in the audit log.

## Satisfaction

When a conversation closes, the customer is asked for a score from 1 to 5 and a comment: in the
widget, or with a message on email and messaging channels, where a reply starting with a number
is taken as the score (within a week). Scores appear on the conversation for agents and in
**Customer conversations → Reports**, on average and per agent and department. Switch it off with
**Administration → Conversation settings → Satisfaction score**; **Language for messages to customers**
sets the language of the question on email and channels.
