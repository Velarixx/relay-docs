# Relay user guide

[Documentation](README.md) › User guide

Relay is your organisation's chat: channels for teams and topics, private rooms, direct
messages, calls, and the chat window customers use on your website.

## Finding your way

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/chat-dark.png" />
  <img src="images/chat-light.png" alt="Relay with the bar at the top, the areas and the room list at the left, and a channel in the middle" width="860" />
</picture>

</div>

Every page of Relay is laid out the same way:

- **The bar at the top** has the search field in the middle. At the right are **People**, the
  bell for **Activity**, and your picture. Your picture opens your own menu: your status and
  availability, your profile, **Settings**, the theme, the keyboard shortcuts, help and signing
  out.
- **The areas** are the icons at the far left: **Chat**, and when you may use them **Customer
  conversations**, **Workflows** and **Administration**. An area that is not yours to use is not
  shown.
- **The room list** is beside the areas: **Threads**, **Drafts** and **Saved** at the top, then
  your rooms in sections.
- **The room** you opened fills the middle: its name and actions at the top, the messages, and
  the message box at the bottom.
- **One panel** opens at the right when you ask for it: a thread, the room's details, or a
  customer's details. Opening another one replaces it; the cross closes it.

Pictures in this guide follow your device: light by day, dark when your device is set to dark.

## Getting started

- **Sign in** with the username or email and password you chose, with a [passkey](#passkeys), or
  with your organisation's single sign-on button. If your admin requires it, you also set up
  two-factor sign-in with a passkey, an authenticator app or email codes.
- **Your settings** are in the menu under your picture, under **Settings**: your name and
  picture, language (English, Nederlands, Deutsch, Français or Español), notifications and
  more; see [Your settings](#your-settings). **Theme**, in the same menu, is light, dark, a
  high-contrast version of either, or **Match system**.
- **Your status**: **Set a status…** in that menu sets a short status with an emoji, and
  **Availability** chooses automatic, away, busy or appear offline. Relay marks you away by
  itself when you are idle. The statuses you used last, and those your workspace suggests, are one
  click away in the same window.

## Rooms

- **Channels** are open to everyone in the workspace. **Browse channels**, under the plus
  above the room list, lists them all with their members and topic and marks the ones you
  are in. Open one to read it first, or choose **Join**. **Archived** shows the channels that
  are no longer in use; they can still be read.
- **Channels anyone can read**: your admins can open a channel to people without an account. A line
  in the room tells you so; what you write there, with your name, can be read outside.
- **Private rooms** are for invited members only. Their owners and moderators add people. To let somebody
  else do so, an owner makes them a moderator under **Members**; they can then also remove and mute
  people and change settings, but not make others moderator. Everybody else reads there whom to ask.
  A link into the room stops working when whoever made it is no longer its owner or moderator. An owner can let a private room be found:
  others then see its name and topic under **Browse channels** and choose **Ask to join**.
  The owners and moderators see the request above the messages and let the person in or not.
- **Channels with a password** can be found by everyone; reading and joining take the
  password. Its members can tell you what it is.
- **Direct messages** are between two people or a small group. Anyone in a group message can
  turn it into a private room under **Room details**. **Notes to yourself**, under
  **New message**, is a place only you can see.
- **Teams** group rooms together; joining a team can add you to its rooms. In **Room
  settings** an owner moves a room into a team, or turns the room itself into one. A private room that
  everyone in the team joins takes in the whole team at once; later only people whom an owner or
  moderator of the team brings in.
- **A channel can become private.** Look at its owners and moderators first, because they let people in
  from then on; Relay names them. Bots and guests lose that role, and the team no longer joins by itself.
- **Closed teams** are found by their own members only, and so are the rooms in them. When you leave
  one, you leave its rooms too: hand over the rooms that you alone own first. A room that moves into
  a closed team comes out again only by the hand of an administrator.
- **Manage team**, on the page of a team you own or moderate, shows its people, invitations and
  rooms. If your administrator lets you, you invite people there by email or with a link. Whoever
  gets an invitation makes an account with it, or chooses **I already have an account** and **Join
  team**. After you remove somebody from the team, look whether a link that they know still works.
- **Rooms with an access policy** let in only people who fit what your administrators ask, such as a
  department. Ask one of them when you miss a room, or left one without doing anything yourself.
- **Discussions** split a topic off from a room or a message into its own room.
- **Broadcast rooms** are for announcements: only owners and moderators post; others reply
  in threads.

The room list groups your rooms into sections (favourites, channels, private rooms, direct
messages and sections of your own) under **Threads**, **Drafts** and **Saved**. Click a
section's name to fold it; a folded section shows how many of its rooms are unread. The three
buttons above the list are **Show unread only**, **Create or join** (the plus: a new room, a
direct message, or **Browse channels**) and **Room list options**, which sorts the list by
recent activity or by name. The menu at the end of a room's line adds it to your favourites
or moves it to a section of your own. **Hide from the list** in the same menu takes a room out of
sight until something new is said in it; search still finds it.

The top of a room shows its name, the bell for your own notifications in that room, and its
topic. Beside them are at most five actions: start a call, pinned messages, members, room
details and **More**. Everything else you can do with the room is under **More**: threads,
discussions, saved messages, files, a video call, a meeting, a bookmark, the room's settings
and leaving it. On a narrow window the actions move into **More** so that the name stays
whole; on a phone the top of a room is the way back, the name and **More**.

- **Room details** open beside the messages, with tabs: **About** (topic, description, how
  long messages are kept, who made the room and when), **Members**, **Pinned** and **Files**.
  Files lists everything shared in the room, newest first, and finds a file by its name. A
  thread opens in the same place, so one panel is open at a time.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/room-details-dark.png" />
  <img src="images/room-details-light.png" alt="A channel with its room details open at the right: About, Members, Pinned and Files" width="860" />
</picture>

</div>

- **Bookmarks**: a bar at the top of a room keeps links, files and messages. It appears with
  the first bookmark, which a moderator adds with **More → Add a bookmark** or **Add to
  bookmark bar** in a message's menu; **Edit bookmarks** names and orders them.
- **Room settings** are a page of the room details, for the room's moderators, in sections:
  **General** (name, topic, description, announcement), **Permissions**, **Notifications** and
  **Danger zone** (archive and delete, for owners).
- **Who may do what**: under **Permissions**, moderators choose who may post, reply in threads,
  react and add people, and under **Notifications** who may mention everyone: everyone,
  everyone but guests, or moderators only. If you may not post, the message box says why.
- **Groups** such as `@design` are listed under **People**, on the **Groups** tab. Mentioning a group notifies its
  members in that room, and **Add** in a room's member list can add a whole group.

## Messages

- Write in the box at the bottom and press **Enter** to send; **Shift+Enter** starts a new
  line. The bar above the text formats what you have selected: **bold**, _italic_,
  strikethrough, hidden text, code, link, list, task list and quote. You can also type it:
  `**bold**`, `_italic_`, `` `code` ``, code blocks with three backticks, lists, links, and
  `$math$`.
- **Tables** are typed with bars: a line `| Who | Hours |`, under it `|---|---|`, then a line
  for each row. **Tasks** are `- [ ] to do` and `- [x] done`; edit the message to tick one.
- **Hidden text** goes between double bars, `||like this||`. It shows once someone presses it,
  and stays hidden in notifications and email.
- **Pictures** from the web stand in the text with `![what it shows](https://…)`. Your server
  fetches them, so the site they are on does not learn who read your message.
- **`#name`** links to the room of that name for people who may see it. Any other `#word` is a
  hashtag: press it to find every message with it.
- **Times** written as `<2026-12-24T15:00Z>` show to each reader in their own time zone.
- A block of code has a button that **copies** it.
- The formatting **shows while you type**; the eye at the end of the bar previews the message as
  others will see it.
- Typing `#` suggests your rooms, as `@` suggests people. Name someone who is not in the room
  and you are offered to add them. Naming `@all` or `@here` in a room of more than 20 members
  asks first.
- Text too long for one message is sent as a text file. In a direct message a line above
  the box says when the other person gets no notifications right now.
- **Quote part of a message**: select the words, then choose **Quote selected words** in the
  message's menu.

- Under the text are the icons to **attach** files, add an **emoji**, **mention** someone and
  **record** a voice or video message.
- **Mention** someone with `@name`; `@here` reaches people who are online, `@all` the whole
  room.
- Point at a message (or focus it with the keyboard) and four icons appear: **react**, **reply
  in a thread**, **save** and **More**. More is in groups: **Reply and share** (quote, reply
  privately, start a discussion, forward, copy a link), **Remember** (remind me, pin, add to
  the bookmark bar, mark unread), **Change** (edit, translate) and, last, delete.
- **Reactions**: point at one to see who gave it; **See who reacted** in the message's menu
  lists everyone. The emoji list starts with the ones you used last, and keeps the skin tone
  you choose, on all your devices. **Settings → Display** can put your last three emoji beside
  every message, to react in one click.
- **Previews of links** in your own messages can be folded or removed, for everyone.
- **Threads** keep an answer with its question. **Reply in a thread** opens the thread beside
  the room; the message then shows how many replies it has, and that line opens the thread
  again.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/thread-dark.png" />
  <img src="images/thread-light.png" alt="A thread open beside the room, with the question and its two replies" width="860" />
</picture>

</div>

- When several people join or leave one after the other, the room shows it as one line; click
  the line to see each of them.
- **Files**: drag them in, paste them, or use the paperclip. The button beside it attaches files
  with a **description** each, which is read out to people who cannot see the picture. You can
  also record a voice message.
- **Open a file in Relay**: pictures open large, with the ones around them a step away; PDF,
  text, code and the text of office documents open in a viewer. A message with more files has
  **Download all**.
- **Sounds and voice messages keep playing** in a bar at the bottom while you read elsewhere,
  at the speed you choose.
- **Public link**: where your admin allows it, a file's options make a link that opens it
  without an account, and take it back again.
- Your server takes the place and the camera out of the pictures you send, unless your admin
  chose to keep them.
- **A window of its own**: **Open in a new window**, in a room's **More** menu, on a thread and
  on a search, shows only that beside the rest of your work.
- **Out of office**: in **Set a status…**, choose **Out of office** and the day you are back.
  Anyone who sends you a direct message meanwhile gets one automatic notice.
- **Your profile** can show fields your admin added, such as job title or office
  (**Settings → Profile**).
- **Send later**: the arrow beside **Send** has **Send later…**, where you choose the day and
  time, and whether it **repeats**: every day, weekday, week or month, at the same hour on your
  clock. A message sent later goes out without priority or other options.
- **Set a reminder**, in the same menu or by typing `/remind`, brings back a text of your own at the
  time you choose, once or repeating: for yourself, in **Notes to yourself**, or for everyone in the
  room. **Activity → Reminders** lists what is coming up, to change or delete.
- **Create a poll**, in the same menu, asks the room a question with up to twelve options. Choose
  whether people may give several answers, whether the poll is anonymous and when it ends. In an
  anonymous poll nobody can see who chose what, your admins included.
- **Share where you are**, in the same menu, finds your position when you press the button, shows it to
  you, and sends it as coordinates once you agree. Where your workspace chose a map, a link opens it.
- **Drafts** are kept until you send them and follow you to every device where you are signed in;
  drafts of encrypted rooms and of customer conversations stay on the device. **Drafts** above your
  rooms lists them, with your scheduled messages; **Threads** lists every thread you follow and what
  is unread in it.
- **Message options**: one button beside **Send** holds the priority (**Important** or
  **Urgent**), asking people to **acknowledge** the message and, on Enterprise, burn after
  reading. The button shows what is set, and the next message starts with nothing set. You
  see who has acknowledged; urgent messages remind those who have not a few times. Sending
  urgent messages needs permission.
- **A reply for everyone**: in a thread, tick **Also send to the room** and your reply is
  shown in the room as well, marked **Replied in a thread**. That needs the right to post in
  the room, and it is not offered in customer conversations.
- **Forward** a message (from its menu) to other rooms or people, with a note. The copy links
  back to the original. Members-only rooms allow it only when their moderators turn on
  **Allow forwarding**; encrypted rooms never.
- **Move to another room** (Enterprise), in the menu of a message, takes it with all its replies to
  another room. It is for the room's moderators, who must also be allowed to post in the other room.
  A line stays behind that says so.
- **Links to messages** show a preview of that message to everyone who may read it, and
  nothing to those who may not.
- **Video messages**: the clapperboard icon records a clip of up to two minutes from your camera or
  your screen.
- **Slash commands**: type `/` as the first thing in a message and the commands you can use
  in that room are listed, each with what it does. The arrow keys and **Enter** choose one;
  keep typing to narrow the list. Built in are `/invite`, `/leave`, `/mute`, `/topic`,
  `/status`, `/away` (said once more, it takes it back), `/call` and `/shortcuts`, which lists the
  keyboard shortcuts. Commands your admin installed are in the same list.

### End-to-end encryption

Private rooms and direct messages can be encrypted end to end, so only members can read them.
You set a passphrase once; keep it safe, because it is the only way to read encrypted history
on a new device. Search and link previews are not available in encrypted rooms. Calls are, and
their sound and picture are encrypted end to end as well.

## Finding things

- **Ctrl+K** (⌘K on Mac) puts the cursor in the search field at the top. It lists the rooms
  you used last and, as you type, the rooms and people that match: pick one with the arrow
  keys and Enter. Rooms show how much is unread in them; a person you have not written to
  yet is marked **New message**, and choosing them starts the direct message. Enter on its
  own searches the messages for what you typed.
- **People**, the icon next to the bell, lists everyone with their picture, role and status.
  Type a name, a username or something from a profile, such as a department. Click a person
  for their profile card, with **Message** and **Call**.
- **Search** finds messages across the rooms you can read, and files by their name or by what
  they say. Each result shows the room, the sender, the date and the words that matched;
  click it to go to the message in its room.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/search-dark.png" />
  <img src="images/search-light.png" alt="The search page with the words that matched marked in each result" width="860" />
</picture>

</div>

- **Filters** narrow a search. Type them among the words, or choose **Add filter**:
  `from:` and a username, `in:` and a room name (in double quotes when the name has spaces),
  `has:file`, `has:link`, `is:pinned`, `is:saved`, and `on:`, `before:` or `after:` a date such
  as `2026-01-31`, or `during:` a month such as `2026-01`. Each filter shows as a chip under the
  box; the cross on it takes it away. The URL of the page holds the whole
  search, so you can keep it or pass it on.
- **Exact words** go between double quotes: `"budget plan"`. A minus leaves a word out:
  `budget -draft`.
- **Jump to date**, in a room's **More** menu, goes to the first message of a day.
- **Ask** on the search page (when your workspace has the assistant) answers a question from
  what was said in the rooms you can read, and lists the messages and files it used, each a
  link. Encrypted rooms are never used; when nothing fits, it says so.
- **AI agents** your admins set up answer when you mention them (for example `@helper`) in a
  room they serve. They reply in a thread and can only find or do what you could yourself.
- **Ctrl+/** lists every keyboard shortcut. Everything in Relay works with the keyboard; the
  first Tab on any page offers **Skip to content**.

## Notifications

- The bell at the top opens **Activity**: everything you were notified of, newest first, with
  tabs for **All**, **Mentions**, **Thread replies** and **Reminders**. Calls you missed are in
  it too. What you have not read yet carries a dot; opening one takes you to the message, and
  **Mark all as read** clears the rest. The number on the bell is how much is unread.
- **Saved** in the list on the left shows the messages you saved in every room, the last
  saved first. Open one to go to it in its room, or take it off the list there.
- **Settings → Notifications** is where you say what you hear of: every message, only mentions or
  nothing, apart for channels, private rooms and direct messages, and apart for this computer,
  your phone and email. What you choose in the menu of one room goes before that.
- **Keywords** are words that alert you like a mention, wherever you can read along. They are
  marked in the messages. Text in encrypted rooms is not searched for them.
- **Notification sound** offers a few sounds, and those your workspace added.
- **Pause notifications**, in the menu under your picture, keeps Relay quiet for half an hour, an
  hour, two hours or until tomorrow morning. **Do not disturb** does the same every day during
  the hours you set. What arrives meanwhile waits under the bell.
- What you have not read is emailed after a short while, unless you turn that off. Where your
  workspace allows it, you can answer such an email: your answer is posted in the room, or in the
  thread, that it was about.
- Nothing arrives? **Send a test notification** in the same settings, and Relay says what stands
  in the way, such as a browser that blocks notifications or a pause you forgot.
- Relay installs as an app on your phone or computer from the browser's menu.

## On a phone

On a phone, or in a narrow window, Relay shows one thing at a time:

- **The list comes first.** The areas are at the bottom of the screen, the room list fills the
  rest. Tap a room to open it; the arrow at the top left goes back to the list.
- **Panels are screens.** A thread, room details and a customer's details each fill the screen,
  with the way back at the top.
- **Actions are under More.** The top of a room keeps the way back, the room's name and
  **More**, which holds calls, pinned messages, members, room details and the rest.
- **Tap a message** to see its four icons: react, reply in a thread, save and **More**.
- **Settings and Administration** start with their list of sections; each section has a way
  back to it.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/phone-list-dark.png" />
  <img src="images/phone-list-light.png" alt="The room list on a phone, with the areas at the bottom" width="280" />
</picture>
&nbsp;&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/phone-room-dark.png" />
  <img src="images/phone-room-light.png" alt="A channel on a phone, with the way back, its name and More at the top" width="280" />
</picture>

</div>

## The mobile apps

Relay for Android and for iPhone and iPad is the same Relay you know from the browser, in an
app of its own.

- **First start.** The app asks for your server address, for example `chat.example.com`.
  Your administrator can tell you what it is. The app checks that a Relay server answers there
  and remembers it. To use another server, choose **Connect to a different server** on the
  sign-in page. If your organisation manages your device, the server address may already be filled in.
- **Signing in** works as in the browser, including two-step sign-in and your organisation's
  single sign-on. For a passkey, or a provider that does not work in the app, use
  [a code from your browser](#sign-in-the-app-with-a-code).
- **Notifications.** The app asks once whether it may notify you. After that, mentions, direct
  messages and incoming calls reach your phone while the app is closed. Tapping a notification
  opens that message, and the app's icon shows how much is unread. Do not disturb and your
  per-room choices apply here too. Your administrator decides how much of a message a
  notification shows; text from encrypted rooms is never shown.
- **Sharing.** Choose **Share** in another app and pick Relay to post text, a link or files in
  a room you choose.
- **Photos and calls.** The paperclip offers your camera and photo library, and voice and video
  calls work as in the browser. The app asks for the camera and microphone the first time.
- **App lock.** Under **Settings → Devices**, switch on **Ask for fingerprint, face or passcode
  when opening the app**. Your workspace may require it.
- **Your devices.** **Settings → Devices** lists everywhere you are signed in, the app on each
  phone included. Sign a device out there if you lose it; its notifications stop too.

## Calls

Start a voice or video call in any room, or call someone directly. You can mute, turn your
camera on or off and share your screen. To call one person, open their profile card and choose
**Call**. Typing `/call` in the message box starts the room's call too, or joins the one going on;
`/call video` does so with your camera on.

To bring someone in during a call, open **Participants** and choose **Add people**. They are called
on all their devices. You can also call someone who is not in the room, if you may add people to it:
they join this call only, and see nothing of the room, its messages or its files. In an encrypted
room only members can be called. **Copy link to this call**, there and under **More** in the room,
gives a link that takes members of the room to the call, or starts one; it always lets you check your
camera and sound first. Whoever was called and is not there yet stands under **Participants** as
**Invited, not here yet**; a host can take that back with **Withdraw invitation**.

In a call between two users in a direct message, **Hold** silences both sides and turns your camera and
shared screen off; the other reads that you put them on hold. **Resume** goes on, with your camera on if it
was. To pass the call on to a colleague, add them under **Participants** and leave.

Everyone picks their own **Layout** at the top of the call: **Grid** shows all as big as each
other, **Speaker** shows whoever speaks in the large, and **Pinned** keeps one picture there. Pin
someone with the button on their picture. A screen that someone shares is pinned by itself, unless
you pinned something else; unpin it and it stays small. Nobody else sees what you choose. With more
people than fit you scroll to the rest, and whoever speaks moves into view.

Sharing a screen can bring its sound along. Turn it on where your browser asks what to share; not
every browser offers it for a window or a whole screen, and Relay tells you when you share the
picture alone. You do not hear your own sound twice.

These keys work during a call, on every page of Relay and in the call's own window. On a Mac, press
Option for Alt; there they do not work while you type, because Option types characters of its own.

| Keys             | What they do                                  |
| ---------------- | --------------------------------------------- |
| Alt+M            | Mute or unmute                                |
| Alt+V            | Turn your camera on or off                    |
| Alt+S            | Share your screen, or stop                    |
| Alt+H            | Raise or lower your hand                      |
| Alt+L, twice     | Leave the call                                |
| Alt+T, held down | Be heard, when you turned on **Hold to talk** |

Under **Devices** in the call, and in **Settings → Devices**, you choose for this device:

- **Hold to talk.** You are muted, also when you join, until you hold Space in the call, Alt+T
  anywhere in Relay, or the button. Let go, or go to another window, and you are muted again.
- **Remind me when I talk while muted.** On from the start. To notice it, your microphone stays open
  on your own device while you are muted; nothing is sent. Turn it off and muting closes the
  microphone, unless you hold to talk, which needs it open.

Before you go in you see your own camera and a bar that moves when your microphone hears you.
Nobody sees or hears you yet. Choose your camera, microphone and speaker, play a test sound, and:

- **Blur my background** hides the room behind you. If blur cannot start, your camera stays off
  until you choose to go without.
- **Noise suppression** is Standard, done by your browser. Strong also takes out typing and
  traffic and asks more of your computer. Off sends everything, which suits music.

If your browser blocks the camera or microphone you can join without, and Relay says how to allow
it. **Skip this next time** takes you straight into calls on this device; bring the check back in
**Settings → Devices**. If you are in another call, Relay always asks first, because you leave
that one. Answering a call that rings always goes straight in. During a call the
same choices are under **Devices**.

An incoming call rings with a sound; choose another one, or none, under
**Settings → Notifications**.

If you are in the call on another device, choose **Join here too**, with microphone and sound off
at first so nothing echoes, or **Move the call here**.

The call shrinks to a small tile when you open another room or page, or when you choose **Make
the call smaller**; you keep hearing everyone. Drag the tile to another corner, or use **Move to
the next corner**. On a phone it is a bar above the page. **Back to the call** makes it large
again. **Own window** moves the call to a window of its own; close that window and the tile is
back. If the page reloads during a call, Relay offers to let you rejoin.

**Thread** opens the thread of the call beside it, for links, files and notes; the number on it is
what you have not seen yet. The room shows one line for the call, with **Join** while it is going
on and afterwards how long it took. The thread stays under that line, so you can read on and reply
later. In **Own window** the thread opens in the room instead. Guests from outside do not see it.

A call can be recorded, where your workspace has that. Everyone in it is asked first, and you are
only recorded if you choose **Agree**. With **Listen only** you still hear and see the others, but
your microphone, camera and screen are off until the recording stops or you agree after all.
**Recording** at the top of the call shows that it is on. If you ask for the recording yourself, you
see what everyone answered and can still cancel. The recording appears in the room afterwards.

A call you missed is also under **Activity** until you open it or look at **Calls**.

A ring and a small sound wave show who is speaking. Icons beside a name show a microphone or
camera that is off, and a second device of the same person.

**Participants** lists who is in the call and who is host. If you are the host or a moderator of
the room, the button beside a name mutes that person, stops their sharing, lowers their hand,
makes them host or removes them, and **Mute everyone** does what it says; everyone can unmute
themselves again.

### Phone calls

If your administrator gave you an extension number (Enterprise), phone calls to that number ring in Relay
on every device you are signed in on, also when Relay is closed on your phone. Click **Answer** or
**Decline**. During the call you can mute yourself, choose another microphone under **Devices**, and make
the call smaller to go on working. **Continue here** on another device moves the call there.

If you are in a call already, or have turned on do not disturb, a phone call shows as a bar without a sound.
Answering it puts the phone call you are in on hold, and leaves a call of Relay itself. Phone calls you
missed are under **Calls**, with the number.

**To call someone**, open **Telephone** in the list on the left. Type a name or a number, or use the keys,
and press Enter. Colleagues with an extension number are called within Relay, which costs nothing: that is a
call of Relay, with **Hold** but without **Transfer** (see above for passing it on). For
numbers outside your organization you need a permission from your administrator. **Phone** on someone's
profile calls their extension number, and **Call again** under **Calls** a number from before.

**The phone book** is the second tab there: numbers that everyone shares, with a company and a note. When
one of them calls you, you see the name. Administrators add and change numbers, or import a CSV file with a
name, a number, a company and a note on each line; Relay says which lines were wrong and why. Agents of
livechat also see the names of their contacts.

**Phone links** on a page or in another program can open in Relay: under **Settings → Devices**, click
**Open phone links in Relay** and allow it in your browser. Relay Desktop and the installed web app are
chosen for them in the default apps of your computer. A link only fills in the number; Relay calls it when you
click **Call**.

During a phone call:

- **Hold** silences both sides, and the other hears music. **Resume** goes on. If you answer or make
  another call the first one goes on hold by itself, and waits in a bar at the top. Close Relay with
  someone on hold, and the call ends after half a minute.
- **Keypad** sends keys, for a menu that is read out or a PIN. While it is open, the keys of your keyboard
  work too.
- **Transfer** hands the call to a colleague or a number. The caller hears music until they answer; if they
  do not, the call comes back to you. With **Ask first** you talk to your colleague in a call of Relay,
  where the caller hears nothing, and then click **Transfer to** in the bar at the top.
- **Add number** calls one more number into the call. This is also how to speak to someone outside before
  you leave them with the caller: everybody hears each other.

### Calls in another service

Your workspace or a room can hold its calls in another meeting service, such as BigBlueButton or Jitsi
Meet. You start, answer and join them in the same way, and the service then opens in a window of its own.
If your browser stops that window, click **Open** with the name of the service in the bar above the messages. Choose your camera and
microphone in the window of the service. When you are done, click **Leave call** in Relay too, because
Relay cannot see that you closed the window.

### Meetings

**Schedule a meeting**, under **More** in a room, plans a call there: a title, when it starts, how
long it takes and whether it repeats. The room gets a card with **Join** and **Add to calendar**,
and a reminder ten minutes before. **Meetings**, under **More** too, lists what is still to come.
In encrypted rooms and direct messages you can start a call, but not plan a meeting.

Whoever planned a meeting and the moderators of the room see more on the card. **Change** and
**Cancel meeting** ask, for a meeting that repeats, whether you mean one date or all of them.

**Invite by email** is part of planning, and **Invite** on the card does it later. The mail has the
date on the reader's own clock, a link to join and a calendar file, and another one follows when
something changes. Before you send, Relay says how many emails go out. You can invite:

- **Everyone here**, or some members of the room.
- **Others, who are not in this room.** Pick colleagues by name, and type the email addresses of
  anyone else, with commas in between: `Dana Smith <dana@example.com>` gives a name along. They
  need no account. Each gets a link of their own, and waits until someone in the room lets them in.
  They join the call, and see nothing of the room.

**Invite** also shows who was invited. The cross behind a name withdraws the invitation: that
person gets an email, and a link of their own stops working at once, also for someone who is in the call.

Whoever asks to join appears at the top of the room and in the call, with **Let in** and **Turn
away**. Under the name you see who the invitation was for: if that is someone else, the link was
passed on.

**Guest link** on the card makes one link for everyone you give it to, for when you do not know who
will come. Those guests type their own name and wait in the same way. **Withdraw link** ends it, and
takes them out of the call.

**Joining by phone** (Enterprise), a tick box in the same dialog, is there if your administrator set up a phone
number for meetings. The card and the invitations then show that number with a PIN. Callers can join from 10
minutes before the start, without being let in, so give the PIN only to who should be there. In the call you
see the last digits of their number. The host can mute, unmute and remove them, and while the call is recorded
presses **They agreed** after asking them aloud.

If you were invited to a meeting of a room you are not in, open the link in the mail and choose
**Ask to join**. You can do so from any browser. Sign in first if you have an account, so the others
see that it is you. You are let in for one date, from half an hour before the start; for the next
one, use the same link again. If you were let in early and closed the page, open the link again when
it is time and ask once more.

## Workflows

A workflow is a checklist a team works through together in a room: stages of tasks, each with
someone responsible and, if you like, a time it is due by. People allowed to make
templates (admins, by default) create, change, export and import them in the **Workflows**
area; everyone else starts and follows a run in its room.

Start a run from a template with **Workflows** at the top of a room, by typing
`/workflow start <template name>`, or by writing one of the template's keywords in a message.
Other systems can start one through the template's webhook URL. Starting one in a new room
makes a private room for it.

Everyone in the room sees the checklist and works through it: tick tasks off, change who does
them, and comment on them; everyone else sees it happen at once. A task can run a slash command
or call a webhook when it is ticked off. The person who started the run owns it: if the template
asks for status updates, they are reminded to post one, and it goes to the room and to any rooms
that follow the run. Finishing the run posts a summary, and its timeline keeps who did what, and
when. A run in a private room is seen only by that room's members; another room that follows it hears
from it only while somebody who had it follow is in the private room. A task there does not run
`/invite` or a command of an extension: somebody types it.

With an enterprise licence, people who manage workflows get **Reports** on the Workflows page:
every run with how long it and each of its stages took, and how many tasks ran late, filtered by
template and dates. A run's timeline can be downloaded as a PDF or CSV file from there, or from
the timeline under its checklist by anyone who can read the room.

## Customer conversations (for support agents)

If you answer customers, **Customer conversations** is an area of its own, opened with the
headset icon. It has three parts:

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/customers-dark.png" />
  <img src="images/customers-light.png" alt="Customer conversations: who is waiting and your own conversations at the side, the conversation in the middle, the customer beside it" width="860" />
</picture>

</div>

- **At the side**, who is waiting (a queue for each department), the conversations you are handling with the number
  of unread messages, and under **With colleagues** those you help with. Below them are the pages of the area:
  **Contacts** and **Canned responses** for everyone, and depending on your role **Monitoring**, **Conversations**,
  **Campaigns**, **Reports** and **Set-up**.
- **In the middle**, the conversation. **Take** moves a waiting customer to your own
  conversations and opens it.
- **Beside it**, the customer: who they are, what they asked before, which pages of your website they went to, and
  everything you can do with the conversation.

Wherever you are in Relay, a bar at the top says when a customer waits, when a conversation is given to you and when an
answer is nearly due, with **Take** or **Open**. **Silence** stops the sound. Choose that sound under **Settings →
Notifications**.

What you do most, from the first word to the last:

- **Answer.** Write as in any room. Type `!` for a canned response; what is known of the customer is filled in, and what
  is not known you fill in first. **Ask with buttons** sends a question with two to ten answers to press.
- **Say something to colleagues only.** Tick **Internal note**, or answer in a thread. The customer sees neither, on any
  channel.
- **Ask a colleague along.** **Invite a colleague** lets somebody read and answer with you. The conversation stays yours,
  and they are out of it once it closes.
- **Pass it on.** **Hand over** gives it to a colleague or a department; **Back to the queue** to whoever takes it next.
  Add a note for them.
- **Put it on hold** while you find something out. It opens again by itself when the customer or you write; an internal
  note leaves it on hold.
- **Write in another language** (Enterprise). With **Translate this conversation** the customer reads each answer in
  their language, and you read what they got under your own words. When the translation fails nothing is sent: choose
  **Try again** or **Send as written**.
- **Call the customer.** **Call** or **Video call** at the top rings in the chat, for as long as they are on your
  website. When you hand the conversation over, the call ends.
- **Check who it is.** **Not verified** means that anybody can have typed that name and email address. **Ask for a code**
  mails them a code to type in the chat.
- **Keep somebody out.** **Block** ends their conversations and keeps new ones from starting. Only colleagues read why.
- **Send the transcript** by email, or print it, under **Transcript**. The customer gets no internal notes.
- **Close it**, with a tag and a note for colleagues where your department asks for them.

An answer by email or on a messaging channel can fail to arrive. The conversation then says **Not delivered** and why,
with **Send again** when that can help. On some channels you can answer only for a while after the customer last wrote:
the message box says until when.

**You can also write first.** Open somebody under **Contacts** and choose **Start a conversation**. As the **Owner** of a
contact you get their new conversations first, as long as you are available.

If you were away, Relay may have given your conversations to somebody else; it says how many, and why, when you are back.

Customers can phone too, if your administrator gave your department a phone number (Enterprise). A call rings
for every agent who is available, and is for whoever answers first. The conversation opens under it: what you
write there is a note that only agents see. While you are on the phone, put the customer on hold or transfer them
in the call itself; you close the conversation after the call. A missed call stays in the queue
with **Call back**. To phone a customer yourself, use **Call** in the conversation or under **Contacts**.

The **Available** switch at the top of the list says whether new conversations may be handed to
you; it is in view on every screen of the area. On a phone the list is the first screen, a
conversation the second, and the customer's details open from the **More** menu.

## Your settings

**Settings**, in the menu under your picture, has a list of sections at the side:

- **Profile**: your picture, name and username, and the fields your admin added.
- **Notifications**: what you hear of and where, keywords, the sound, a pause, and hours in which
  Relay stays quiet; see [Notifications](#notifications).
- **Display**: how Relay looks and reads; see [Theme and display](#theme-and-display). Your
  language, time zone and time format are here as well. Every time you read or type in Relay is on
  the clock of that time zone. The time zone starts as the one your
  browser is in; to change it, type a city and choose it from the list. The time format is a 12
  or 24 hour clock, or what is usual for your language.
- **Security**: [how you sign in](#how-you-sign-in), your password, [passkeys](#passkeys),
  two-factor sign-in and the passphrase for encrypted rooms.
- **Devices**: every browser and app you are signed in with, named by browser and system. Sign out
  the ones you no longer use. Here you also make [a code for the app](#sign-in-the-app-with-a-code).
- **Advanced**: personal access tokens for scripts, accounts linked through extensions, a
  download of your own data, and deleting your account.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/settings-dark.png" />
  <img src="images/settings-light.png" alt="Settings with its sections at the side and Display open" width="860" />
</picture>

</div>

### How you sign in

**Settings → Security** shows your **Ways to sign in**. **Connect** adds the sign-in of your
organisation or another provider, and **Disconnect** takes one away. The last one has no such
button, because you could not get in any more. Relay sends you an email about each change. In the
desktop and mobile apps, open Relay in a browser to connect one.

When your password is going to end, a line in Relay says so from 14 days before. On the day itself,
and after an administrator gave you a password, you first **Choose a new password**. After too many
wrong attempts signing in can be locked for a while: wait, choose a new password with **Forgot
password?**, or ask an administrator.

Your organisation can turn passwords off, or move you to another way of signing in. You then get an
email that says how you sign in from now on. Nothing changes until you do.

### When a room or a file does not open

A room with a lock in your list opens only from certain places. Relay says which: connect to the
network of your organisation, or choose **Confirm this device** and open the link in the email. A
file with a lock can be limited to some people. Your administrator can say who.

### Passkeys

With a passkey you sign in with your fingerprint, face or PIN, or with a security key. Nobody can
guess it, and a false page cannot ask for it.

- **To add one**, open **Settings → Security** in a browser and choose **Add a passkey**. Your
  browser asks where to keep it. Keep the recovery codes that you get with the first one: when you
  lose your device, each takes the place of the second step once, after your password. If you have
  no password, choose one with **Forgot password?** first. You can have 20 passkeys.
- **To sign in**, choose **Sign in with a passkey**. When you use your password instead, Relay also
  asks for a second step from then on.
- **Second step only** beside a passkey means that it does not check who you are, such as a key you
  only touch. You use it after your password.
- **To make such a passkey enough by itself**, use it on the sign-in page and then sign in within 15
  minutes in another full way, with a second step if you have one. That works when the passkey checked
  who you are, and you get an email about it. When that email or a page names a passkey that is not
  yours, remove it under **Settings → Security** and change your password.
- **Remove my password** lets you go on without one. It needs a passkey that signs you in, and
  another way back: a second such passkey, a provider, or a recovery code. **Email me a password
  link** gives you a password again.
- **When you remove a passkey** in Relay, remove it from your device or password manager too.

### Confirm that it is you

Before an important change, such as a new access token, Relay asks you to confirm that it is you:
with your password, a passkey, a code, or by signing in at your provider again. Close the window and
nothing has changed. After you confirm, you are not asked again for a while. **Sign out and sign in
again** always works too, and brings you back to the same page. In the desktop and mobile apps,
signing in at a provider leaves the page, so what you had filled in is gone.

### Sign in the app with a code

Passkeys and some providers do not work in the desktop and mobile apps. Sign in to Relay in a
browser instead, open **Settings → Devices**, and choose **Make a code** under **Sign in the app**.
In the app, choose **Sign in with a code** and type it.

The code works once, for two minutes. Whoever types it is signed in as you, so give it to nobody.
Never use a code that somebody sent you: you would be in their account. The app shows whose account
it is; when it is not yours, choose **This is not me**.

### Theme and display

What you choose here is kept on your account, so every device you sign in on follows.

- **Theme**: light, dark, or a high-contrast version of either. **Match system** follows your
  device, for contrast as well. **Workspace default** is what your admin chose; your team may
  have a theme of its own.
- **A theme of your own**: start from one of the four and choose an accent and a tint for the
  surfaces. The page shows it while you choose. When a colour makes text hard to read, Relay
  says which. For an accent it offers the nearest one that works; for a tint, choose one closer
  to the background of the theme you started from. Save the theme as a file to give it to a
  colleague, who loads it on the same page.
- **Spacing**: comfortable, or compact to fit more messages on the screen.
- **Text size**: small, normal, large or larger.
- **Motion**: reduced leaves out movement on the page. Relay does this by itself when your
  device asks for it.
- **Send messages with**: Enter, or Ctrl+Enter when you often write several lines.
- **Names**: the full name, the username or both.
- **Pictures and previews** can start folded, and typed smileys such as :-) can become emoji.

## If you are a guest

A guest is someone from outside the organisation who was let into one or a few rooms. As a
guest you see those rooms and nothing else: the room list, the rooms' messages, threads and
files, your own **Activity**, **Saved** and **Settings**. There is no list of everyone in the
workspace, no **Browse channels** and no other area; you talk with people in the rooms you
share with them. What you may do in a room (post, react, add files) is decided by its
moderators; when you may not post, the message box says why.
