# Livechat: contacts and campaigns

[Documentation](README.md) › Livechat: contacts

What Lockroom knows about your customers, how to keep it up to date and how to delete it, and how to write to many
customers at once if they agreed to that.

## Contacts

Under **Customer conversations → Contacts** you find everyone who wrote to you, called you or was added. You can search
by name, email or phone number, sort by name or by when somebody was last seen, or only show blocked contacts.

- **New contact** adds a customer who has not written yet. An email address can only belong to one contact. If another
  one has it, Lockroom says so and opens that one for you. A contact you add counts as known, so they can start a chat
  where only known contacts can.
- **Owner**, on the contact and next to the conversation, is the agent who gets that customer's new conversations first.
  Agents can become the owner of a customer without one, and stop being the owner of their own customers. People who
  manage contacts can choose any agent. If an owner is away or at their maximum, somebody else gets the conversation
  that time.
- **Verified** means that the customer confirmed the email address with a code. If the email address changes, it is no
  longer verified.
- **Merge a duplicate** adds a second contact of the same customer to this one. Conversations, phone calls, accounts on
  messaging channels and consent move over. If details differ, this contact keeps its own. A contact has one
  email address, one phone number and one customer ID, so Lockroom puts a second one in the notes and nothing is lost. A block
  stays. If the block is on an email address or customer ID that would only be left in the notes, Lockroom refuses to
  merge. In that case, open the blocked contact and merge the other one into it. Merging is recorded in the audit log
  and cannot be undone.

### Own fields

Under **Customer conversations → Set-up → Fields**, managers add fields for every contact, such as a customer number, or
for every conversation, such as an order number: text, a number, a date or a choice from a list. Agents fill in the
fields of a contact on the contact page and the fields of a conversation in the panel next to it. You can also ask a
visitor for both [before a chat](livechat.md#before-a-chat). Lockroom checks that an answer fits the kind of field. An
answer from a visitor never replaces what a contact already has. Agents see it as a line in the conversation, and can
save it on the contact with one click.

### Importing and exporting

**Import** and **Export** are for managers and for roles with the right **Import, export and delete contacts**.

To import contacts, you need a CSV file with the names of the columns in the first line, at most 5,000 contacts and 5
MB. Commas and semicolons both work. Lockroom recognises the columns by their names, and you can correct that: name, email,
phone, notes, customer ID, owner (the username of an agent) and your own fields. Before the import starts, you see how
many contacts are new, how many are updated and which lines are skipped, with the reason. You can download the skipped
lines, correct them and import that file.

- A line updates the contact with the same customer ID, or otherwise the one with the same email address.
- An empty cell does not change the contact. New notes are added below the existing ones.
- An import does not verify email addresses, remove blocks or record consent for campaigns. Everybody in it counts as
  known from then on.
- If a quote (`"`) is never closed, it would hide the lines after it. Lockroom refuses such a file and names the line.

An export contains the contacts that the list shows, so first search or filter if you only need some of them. To give
one customer the data you have about them, choose **Download data** in the menu on their contact. You get a JSON file
with their details, their conversations and the messages. Internal notes, closing notes and the names of agents that you
hide from customers are not included, unless you ask for the notes.

### Blocking a customer

**Block** in the panel about the customer, or on their contact, ends their conversations and prevents new ones, on every
channel except the telephone. Lockroom does not tell the customer why. The window only says that chat is not available, and
a message on another channel does not get an answer. Agents see the reason that was given, and see that a caller is
blocked.

A visitor of your website who never confirmed their email address may have typed somebody else's. Lockroom then blocks
their browser, and only blocks the email address if you ask for that too. **Unblock** is in the same place. If you
unblock a contact, this does not unblock a stranger who only typed that customer's email address. For that, unblock the
conversation itself.

## Deleting conversations and customers

You cannot undo deleting, so Lockroom asks first. You need the right **Delete closed customer conversations**, and for a
contact **Import, export and delete contacts**. Managers have both.

- **One conversation:** once it is closed, choose **Delete conversation** in the panel about the customer.
- **Several:** select them on the page of the contact, at most 100 at once.
- **A customer:** choose **Delete contact** in the menu on their contact. This also deletes their conversations on every
  channel, including open ones, and the messages they left while nobody was there. If there are more than 50
  conversations, this continues in the background.

Messages, internal notes, files and call recordings are deleted for everyone, also from search and from the log of
webhook deliveries. The figures in the reports stay, without a name. For a phone call, Lockroom only keeps that there was
one and how long it took, without the name or number. Data that an extension itself stores about a customer, and data
that other systems got through a webhook or a channel, is not deleted. Delete it in that system. The audit log says who
deleted what, without the name of the customer. If somebody is blocked, Lockroom keeps the blocked email address or number,
because the block would not work without it.

**A legal hold always goes first.** Lockroom keeps a conversation if there is a hold on the conversation itself, on the
customer or on anybody who wrote in it. It keeps the whole contact if it keeps one of its conversations. Retention is
different. It says when messages are deleted at the latest, so it never stops you from deleting sooner.

### Customers who delete their own data

Once a chat on your website has ended, its menu has **Delete my data**. After the customer confirms, Lockroom no longer
recognises the browser. This is on by default. You can turn it off under **Set-up → Customers and their data**.

- If the customer confirmed their email address, or is signed in on your website, Lockroom deletes everything on every
  channel, including their contact.
- For anyone else, Lockroom deletes the chats of that browser. It only deletes the contact if those chats made it and
  nobody else uses it, because anyone can type an email address, including that of another customer.
- Under a legal hold, Lockroom does not delete anything. The customer sees that a colleague will handle it, and the agents
  see in the conversation that the customer asked for it. Lockroom does not tell the customer about the hold.
- Somebody who is blocked cannot remove the block this way. They see the same message, and an agent decides what to
  delete.

Lockroom cannot delete data that has already left it: emails that were sent, webhooks that were delivered, compliance
exports that were made, and what your own AI model or another service received. Backups keep the data until they expire.
Lockroom can only find a message that somebody left while nobody was there by its email address. It is therefore deleted
with a contact, but not with an unconfirmed browser.

## Consent and campaigns (Enterprise)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/customer-campaign-dark.png" />
  <img src="images/customer-campaign-light.png" alt="The draft of a campaign: its channel, which contacts it is for, and how many people get it or are left out" width="860" />
</picture>

A campaign is one message to many customers who agreed to get it: by email, SMS, an approved WhatsApp template, or a
channel of an extension that supports campaigns. Telegram, Messenger and Instagram refuse messages that nobody asked
for, so you cannot send campaigns there. Lockroom does not track who opens a message or follows a link in it.

### What a customer agreed to

On the page of a contact, **Agreed to be contacted** says for each channel whether they agreed, and since when. Any
agent can record this with **Record consent**: on which channel, when, how, and the exact words they agreed to. **Show
proof** lists everything that was ever recorded, and who did it. **Withdraw** ends the consent at once, even for a
campaign that is being sent.

- Consent is for one email address or number. If a contact gets a new one, also from an import, there is no consent for
  it yet, and the consent for the old one ends. If a contact has more than one, a campaign uses the first.
- Records never change, and a newer one replaces an older one. What counts is the date on which somebody agreed or
  stopped, not the date on which it was typed in.
- People who unsubscribed themselves do not get campaigns until somebody records a later consent and says where the
  proof is.
- The privacy notice of the widget does not count as consent, and neither does an import. After an import, **Record
  consent for all of these** records one agreement for everybody in the file. **Record consent** on the page
  **Contacts** does the same for every contact in the list. Both skip people who unsubscribed themselves.

### Making a campaign

**Campaigns** in the side list is for people with the permission **Make and send campaigns**, which customer service
managers have. Lockroom saves a campaign while you type, and it stays a draft until you start it.

1. **Who**: the channel, and either filters (contact fields, language, a tag, when somebody was last seen) or contacts
   you choose one by one. Lockroom shows how many people get it and why others do not.
2. **What**: the message, with placeholders such as `{{first_name}}` and `{{field.city}}`. If such a value is not known
   for somebody, they do not get the message. The preview shows the message as a real customer gets it, and **Send me a
   test** sends it to you, at most ten times an hour.
3. **When**: at once or at a moment you choose. You also choose the days, the hours in the time zone of your business
   hours, and how many a minute (at most 300).
4. **Answers go to**: a department, one agent, or the normal routing.

Lockroom adds who you are, your postal address and a link to unsubscribe to every campaign email. Without that text, or
without a mail server, you cannot send a campaign by email. A text message ends with "Reply STOP to unsubscribe."

One campaign goes to at most 10,000 people, and to each email address or number once, even if several contacts share it.
Lockroom checks consent, blocks and changed details again right before it sends each message. If a server stops halfway and
it is not certain whether a message was sent, Lockroom does not send it again and counts it as **Not delivered**.

You can pause a campaign and continue it, or stop it permanently. It pauses automatically if twenty messages in a row
are refused, if its channel is turned off, if there is no mail server for it any more, if the service no longer approves
its template, or if the licence ends. It only continues when somebody chooses **Continue**.

### Unsubscribing

- **By email**: the link opens a page with one button. Opening the page does not unsubscribe anybody yet, because
  programs that check mail open every link. The unsubscribe button of a mail program also works.
- **By SMS, WhatsApp and extensions**: a message with only one of these words: stop, stopp, unsubscribe, afmelden,
  abmelden, arrêt, désabonner, baja. The customer gets one line back and no conversation starts. If somebody never got
  or agreed to a campaign, it is a normal message.
- **In WhatsApp itself**, if a customer turns off marketing messages from your number.

Unsubscribing works without a licence, long after the campaign, and even if the contact was deleted. For deleted
contacts, Lockroom only keeps a fingerprint of the email address or number, so that they do not get campaigns again.

### Answers and figures

An answer within the number of days you chose starts a normal conversation, or is added to one that is open, and shows
the agents what was sent. Automatic replies do not count. The figures of a campaign show how many messages were sent,
delivered, refused and answered, how many people unsubscribed, and how the conversations ended. **Download CSV** has a
line for every person. SMS and email do not report whether a message arrived.
