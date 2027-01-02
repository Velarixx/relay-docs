# Livechat: monitoring and reports

[Documentation](README.md) › Livechat: reports

People who run customer service have three pages under **Customer conversations** at the side: **Monitoring** for the
current situation, **Conversations** for all current and past conversations, and **Reports** for the figures. Managers
see everything there. A **Customer service supervisor** sees what belongs to the
[units](livechat-routing.md#units-enterprise) they lead.

## Monitoring (Enterprise)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/customer-board-dark.png" />
  <img src="images/customer-board-light.png" alt="Monitoring: how many customers wait, are being helped and are on hold, with the departments and the agents below" width="860" />
</picture>

**Monitoring** shows the current situation, for all departments or for one. You see how many customers are waiting and
how long the first of them has waited, how many conversations are open and on hold, how many agents are available, and
how many conversations have missed a target. Below that are all departments, and all agents with how much of their limit
is in use. Under **Administration → Conversation settings** you choose what happens **When an agent goes offline**. An
agent who is set to available but does not have Lockroom open is then shown as **Offline** and does not get customers. If
you keep **Keep their conversations**, Lockroom does not check who has it open. A manager can set an agent to available or
away here.

An agent can [hide their status](user-guide.md#privacy) from you. If Lockroom checks who has it open, you then see that
agent as **Offline** here, and the report of availability counts them as offline today. The report shows the days before
today in full.

The list below shows the first 200 conversations, with waiting customers at the top. Choose an agent's name to see only
theirs. **Watch** shows the messages as they are written, including internal notes. A supervisor can join from there.

The numbers update automatically. If the page cannot reach the server, it says from when the numbers are.

## All conversations

**Conversations** is one list of all current and past conversations. You can search in the customer's name,
email address and phone number, in the subject of an email, and in the messages:

- Lockroom looks for whole words. A conversation must contain all of them, but not in the same place. For example, you can
  combine the customer's name with a word from any message. At least one word must have three letters or digits.
  Otherwise Lockroom only searches names, email addresses, phone numbers and subjects.
- Words between quotes must follow each other.
- Lockroom also finds messages between colleagues, and the row then says **in an internal note**.

Filter by status, department, agent, channel and period. Under **More filters** are the tag, the score, the outcome,
with Enterprise the priority, and your [own fields](livechat-customers.md#own-fields) of conversations. The filters are
in the URL of the page, so you can send a colleague the same list. What you searched for is not in the URL, because it
is often the name of a customer.

The outcome comes from the figures of the reports. Once those are deleted ([What is kept of
agents](#what-is-kept-of-agents)), you can no longer find a conversation by its outcome, and the outcome is empty in the
export.

Choose a row to read the conversation. If your role allows it, you can join the conversation, hand it over, or delete it
once it is closed. With Enterprise, **Export** saves the list as you see it as a CSV file, with at most 50,000
conversations. For this you also need the right **See customer service reports**.

## Reports

**Reports** shows how many conversations there were, how many an agent answered, how fast, and what customers thought.
You can choose the last 7, 30 or 90 days, the last 12 months or your own period of at most 25 months. Every edition
shows this per agent and per department. Enterprise adds:

- the same per channel, tag, priority and hour of the day
- the time to each next answer, the targets that were met, and the customers who gave up
- how long agents were available, and how much of that time they had a customer
- a count of only the hours in which you were open
- an export of the table that is shown

How Lockroom calculates the numbers:

- A conversation belongs to the day on which it **started**, in the time zone of your business hours. Current
  conversations also count, and so do conversations that were deleted later.
- A department gets the conversations it had **last**. An agent gets all the conversations they had, so the total of all
  agents can be higher than the number of conversations. A conversation with two tags counts under both.
- The time to a first answer only includes conversations that a customer began.
- The time to close does not include the time on hold, or conversations that nobody answered.
- A customer who gave up and got an answer later counts as given up and as answered.
- Customers who only leave the page count as given up if **Administration → Conversation settings → Close a waiting chat
  after minutes away** is set. Otherwise their chat keeps waiting.
- Lockroom counts next answers, business hours, targets and availability since the upgrade that added them. If a period
  starts before that, the page shows the date.

Deleted agents are counted together as **Former agents**.

### What is counted

Lockroom records figures during each conversation: how long the customer waited for the first and for each next answer, how
long the conversation was on hold and how long it took, who had it and how it ended. It records waiting times twice: the
actual time, and the time within the business hours of the department (its own hours, or otherwise those of the
workspace).

- Only the answer of a **person** counts as the first answer. An answer from a bot does not, and the wait begins when
  the bot hands over.
- A customer **gave up** if they left, stopped writing or hung up before a person answered. Calling them back later does
  not change that. If an agent closes a conversation without an answer, for example spam, it is counted separately.
- An answer counts for the agent who has the conversation, even if a colleague wrote it.

### What is kept of agents

Reports about agents and their availability show how people work. In many countries they are therefore personal data
that a works council has a say in. Use the right **See customer service reports** to decide who sees them. Under
**Customer conversations → Set-up → How long figures are kept** you set after how many months they are deleted. Lockroom
keeps them until you set this. You cannot get deleted figures back. The reports of that time stay empty, even for
conversations that still exist. Every export is in the audit log.

## Satisfaction

When a conversation closes, Lockroom asks the customer for a score from 1 to 5 and a comment. It does this in the widget,
or with a message on email and messaging channels. There, a reply within a week that starts with a number counts as the
score. Agents see the score on the conversation. **Customer conversations → Reports** shows the average, also per agent
and department. You can turn this off with **Administration → Conversation settings → Satisfaction score**. **Language
for messages to customers** sets the language of the question on email and channels.
