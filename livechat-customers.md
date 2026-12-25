# Livechat: contacts and campaigns

[Documentation](README.md) › Livechat: contacts

What Relay knows of your customers, how to keep it right and how to get rid of it, and how to write to many of them at
once when they agreed to that.

## Contacts

Under **Customer conversations → Contacts** is everyone who wrote to you, called you or was added. Search by name, email
or phone number, sort on the name or on when somebody was last seen, or show only who is blocked.

- **New contact** adds a customer who did not write yet. An email address belongs to one contact: when
  another one has it, Relay says so and opens that one for you. Whoever you add counts as known, so they
  can start a chat where only known contacts can.
- **Owner**, on the contact and beside the conversation, is the agent who gets that customer's new
  conversations first. An agent can take a customer nobody has and let go of their own. Whoever manages
  contacts can choose any agent. An owner who is away or full is passed over that time.
- **Verified** means that the customer confirmed the email address with a code. Another email address
  takes that away.
- **Merge a duplicate** folds a second contact of the same customer into this one. Conversations, phone
  calls, accounts on messaging channels and consent move over. The kept contact's own details win. A contact has one
  email address, one phone number and one customer ID, so a second one goes into the notes, where nothing is lost.
  A block stays. When the block is on an email address or customer ID that would only be left in the notes,
  Relay refuses: open the blocked contact and merge the other one into it. Merging is
  recorded in the audit log and cannot be undone.

### Own fields

Under **Customer conversations → Set-up → Fields**, managers add fields for every contact, such as a
customer number, or for every conversation, such as an order number: text, a number, a date or a choice from
a list. Agents fill in those of a contact on the contact page and those of a conversation in the panel
beside it, and a visitor can be asked for either [before a chat](livechat.md#before-a-chat). They are checked against their kind.
What a visitor answers never replaces what a contact already has: agents see it as a line in the
conversation, and save it on the contact with one press.

### Importing and exporting

**Import** and **Export** are for managers and for every role with the right
**Import, export and delete contacts**.

An import takes a CSV file with the names of the columns in the first line, at most 5,000 contacts and 5 MB. Commas and
semicolons both work. Relay recognises the columns by their names, and you can correct that: name, email,
phone, notes, customer ID, owner (the username of an agent) and your own fields. Before anything happens
you see how many contacts are new, how many are updated and which lines are skipped, with the reason. You
can download the skipped lines, correct them and import that file.

- A line updates the contact with the same customer ID, and otherwise the one with the same email address.
- An empty cell leaves what the contact has. Notes are added below the notes that are there.
- An import verifies no email address, lifts no block and records no consent for campaigns. Whoever is in it counts as
  known from then on.
- A quote (`"`) that never closes would hide the lines after it, so Relay refuses such a file and names the line.

An export has the contacts that the list shows, so search or filter first for a part of them. To give one customer what you
keep of them, choose **Download data** in the menu on their contact: a JSON file with their details,
their conversations and what was said. Internal notes, closing notes and the names of agents that you hide from
customers are left out unless you ask for the notes.

### Blocking a customer

**Block** in the panel about the customer, or on their contact, ends their conversations and keeps new ones
from starting, on every channel except the telephone. The customer is not told why: the window only says
that chat is not available, and a message on another channel gets no answer. Agents see the reason that was
given, and that a caller is blocked.

A visitor of your website who never proved their email address may have typed somebody else's. Relay then
blocks their browser, and the email address only when you ask for that as well. **Unblock** is in the same place.
Unblocking a contact does not let in a stranger who only typed that customer's email address: unblock that
conversation itself.

## Deleting conversations and customers

Deleting is for good, and Relay asks first. It takes the right **Delete closed
customer conversations**, and for a contact **Import, export and delete contacts**. Managers have both.

- **One conversation:** once it is closed, choose **Delete conversation** in the panel about the customer.
- **Several:** select them on the page of the contact, at most 100 at once.
- **A customer:** choose **Delete contact** in the menu on their contact. Their conversations on every
  channel go with it, open ones too, and so do the messages they left while nobody was there. With more
  than 50 conversations this goes on in the background.

Messages, internal notes, files and call recordings go for everyone, also from search and from the log of
webhook deliveries. What the reports count stays, without a name. Of a phone call it stays that there was
one and how long it took, without the name or number. What an extension keeps of a customer itself, and what other
systems got through a webhook or a channel, stays there: remove it in that system. The audit log says who deleted what, without the
name of the customer. Of somebody who is blocked, Relay keeps the blocked email address or number,
because the block would not work without it.

**A legal hold always wins.** A conversation is kept when there is a hold on the conversation itself, on
the customer or on anybody who wrote in it, and a contact is kept as a whole when one of its conversations
is. Retention is the other way around: it says when messages go at the latest, so it never stops you from
deleting sooner.

### Customers who delete their own data

Once a chat on your website has ended, its menu has **Delete my data**. The customer confirms it, and the browser is new.
Turn this off under **Set-up → Customers and their data**; it is on in every workspace.

- Of a customer who confirmed their email address, or who is signed in on your website, everything goes on
  every channel, with their contact.
- Of anyone else the chats of that browser go. A contact goes with them only when it was made by those chats
  and nobody else uses it: anyone can type an email address, also that of another customer.
- Under a legal hold nothing goes. The customer reads that a colleague will handle it, and the agents see in the
  conversation that it was asked. The customer is not told about the hold.
- Somebody who is blocked cannot delete the block away: they read the same, and an agent decides what to delete.

What has left Relay cannot be called back: emails that were sent, webhooks that were delivered,
compliance exports that were made, and what your own AI model or another service received. Backups keep it until they
expire. A message somebody left while nobody was there is only found by its email address, so it
goes with a contact and not with an unconfirmed browser.

## Consent and campaigns (Enterprise)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/customer-campaign-dark.png" />
  <img src="images/customer-campaign-light.png" alt="The draft of a campaign: its channel, which contacts it is for, and how many people get it or are left out" width="860" />
</picture>

A campaign is one message to many customers who agreed to get it: by email, SMS, an approved WhatsApp template, or a
channel of an extension that says it takes campaigns. Telegram, Messenger and Instagram refuse messages that nobody
asked for, so campaigns do not go there. Relay does not track who opens a message or follows a link in it.

### What a customer agreed to

On the page of a contact, **Agreed to be contacted** says for each way whether they agreed, and since when. Any agent
can write it down with **Record consent**: on which channel, when, how, and the exact words they agreed to. **Show
proof** lists everything that was ever recorded, with who did it. **Withdraw** ends it at once, also for a campaign
that is being sent.

- Consent is for one email address or number. When a contact gets another one, also from an import, that has no consent
  yet, and the consent for the old one ends. Of a contact with several, a campaign uses the first.
- Records are never changed; a newer one overrules. What counts is the date on which somebody agreed or stopped, not
  the date on which it was typed in.
- Whoever unsubscribed by themselves stays out until somebody records a later consent and says where the proof is.
- The privacy notice of the widget is no consent, and neither is an import. After an import, **Record consent for all
  of these** writes down one agreement for everybody in the file. **Record consent** on the page
  **Contacts** does the same for every contact that the list finds. Both pass over whoever unsubscribed by themselves.

### Making a campaign

**Campaigns** in the side list is there for whoever has the permission **Make and send campaigns**, which customer
service managers have. A campaign is saved while you type and stays a draft until you start it.

1. **Who**: the channel, and either filters (contact fields, language, a tag, when somebody was last seen) or
   contacts you choose one by one. Relay says how many people get it and why others do not.
2. **What**: the message, with placeholders such as `{{first_name}}` and `{{field.city}}`. Somebody of whom such a
   value is not known is left out. The preview shows the message as a real customer gets it, and **Send me a test**
   sends it to you, at most ten times an hour.
3. **When**: at once or at a moment you choose, on which days and between which hours in the time zone of your business
   hours, and how many a minute (at most 300).
4. **Answers go to**: a department, one agent, or the normal routing.

Under every campaign email Relay puts who you are and your postal address, and a link to unsubscribe. Without that
text no campaign goes by email, and neither does it without a mail server. A text message ends with "Reply STOP to unsubscribe."

One campaign goes to at most 10,000 people, and to each email address or number once, even when several contacts share
it. Consent, blocks and changed details are looked at again in the moment before each message goes. When a server
stops halfway, a message of which nobody knows whether it left is not sent again: it is counted as **Not delivered**.

You can pause a campaign and continue it, or stop it for good. It pauses by itself when twenty messages in a row are
refused, when its channel is turned off, when there is no mail server for it any more, when the service no longer
approves its template, or when the licence ends. It
goes on only when somebody presses **Continue**.

### Unsubscribing

- **By email**: the link opens a page with one button. Opening the page changes nothing, because programs that check
  mail open every link. The unsubscribe button of a mail program works as well.
- **By SMS, WhatsApp and extensions**: a message that is only one of these words: stop, stopp, unsubscribe, afmelden,
  abmelden, arrêt, désabonner, baja. The customer gets one line back and no conversation starts. From somebody who
  never got or agreed to a campaign it is a message like any other.
- **At WhatsApp itself**, when a customer turns off marketing messages of your number.

It works without a licence, long after the campaign, and also when the contact was deleted: of those only a
fingerprint of the email address or number is kept, to keep them out.

### Answers and figures

An answer within the days you chose starts an ordinary conversation, or joins the one that is open, and shows the
agents what was sent. Automatic replies do not count. The figures of a campaign say how many messages were sent,
delivered, refused and answered, how many people unsubscribed, and what became of the conversations. **Download CSV**
has a line for every person. SMS and email do not report whether a message arrived.
