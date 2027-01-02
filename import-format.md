# Importing data

[Documentation](README.md) › Importing data

Lockroom can import people, teams, rooms and their history from other systems. Admins find the importers under
**Administration → Import**:

- **People from a CSV file**: one row per person, with at least the columns `username` and
  `email`; `displayName` and `roles` are optional.
- **A Mattermost bulk export**: the `.jsonl` file, or a `.zip` with the `.jsonl` file and the attachments.
- **A Slack export**: the `.zip` Slack makes of a workspace.
- **The Lockroom import format**, described below, for anything else.

You can **try every import first**. Tick _Only check what would happen_, and Lockroom reports what it would create and what
it would skip, and why, without changing anything. Run it again without the tick to import.

If an import stops halfway, because the server restarted or the connection dropped, you can run it again with the same
file. Lockroom remembers what it already imported and continues with the rest. If you run a finished import again,
nothing is created twice. Imports are for admins who may manage both people and rooms, and are recorded in the audit
log. When the licence has no free seats left, an import stops making new accounts and reports those people as skipped.

The person who runs the import becomes an owner of every channel and private room it makes, because the files do not
say who owns them. Everybody in a room sees them in the list of members. When everything is in place, make somebody
else the owner and leave the rooms that are not yours.

What imports do not do:

- People do not get any messages about the import. New people get an account without a password. They can choose one
  with **Forgot password?**, or sign in through single sign-on. If somebody's email address is already in Lockroom, they
  are matched to that account.
- Nobody becomes an admin through an import, whatever role the other system gave them.
- Imported history counts as read, and does not cause notifications.
- A room is skipped if its team follows a [permission scheme](admin-guide.md#permission-schemes) that does not let you
  make rooms there. The report says so. Let an owner or moderator of the team run the import, or change the scheme
  first.

## The Lockroom import format

The format is [JSON Lines](https://jsonlines.org): one JSON object per line, each a _record_.
Upload a `.jsonl` file, or a `.zip` with the `.jsonl` file and the files the records attach.

Records refer to each other by ids that you choose, such as the ids of the system you export from. They only have to be
unique per kind of record within one import, and Lockroom never shows them. A record may only refer to records above it, so
put people first, then teams, rooms and messages, and each reply after the message it answers.

| Record    | Fields                                                                                                                                                                                                                                                                                                          |
| --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `user`    | `id`, `username`, `email` (optional; matches an existing account), `displayName`, `deactivated` (a person who left: kept as author, cannot sign in), `bot`                                                                                                                                                      |
| `team`    | `id`, `name`, `description`, `members` (user ids)                                                                                                                                                                                                                                                               |
| `room`    | `id`, `kind` (`channel` anyone may join, `private`, or `direct` for messages between people), `name` (not for `direct`), `topic`, `team` (a team id), `members` (user ids), `archived`                                                                                                                          |
| `message` | `id`, `room`, `author`, `at` (date and time with its offset, such as `2024-03-01T09:30:00Z`), `text` (Markdown), `thread` (the id of the message it answers), `reactions` (a list of `{ "emoji": "thumbsup", "by": [user ids] }`; an emoji or its short name), `files` (a list of `{ "name", "path", "type" }`) |

If a name is already in use, Lockroom changes it. A second room called `general` becomes `general-2`. Files must be of a
type the workspace allows (**Administration → Messages and files**). If Lockroom cannot use something, it reports the line
and the reason, and imports the rest.

## Worked example

A small team moving from another system: two people, a team with one channel, a direct message, and a short history with
a thread, a reaction and a file. The file `notes.txt` is in the `.zip` under `files/`.

```jsonl
{"type":"user","id":"u1","username":"ada","email":"ada@example.com","displayName":"Ada Lovelace"}
{"type":"user","id":"u2","username":"charles","email":"charles@example.com","displayName":"Charles Babbage"}
{"type":"team","id":"t1","name":"Engine","members":["u1","u2"]}
{"type":"room","id":"r1","kind":"channel","name":"engine-design","topic":"The analytical engine","team":"t1","members":["u1","u2"]}
{"type":"room","id":"d1","kind":"direct","members":["u1","u2"]}
{"type":"message","id":"m1","room":"r1","author":"u2","at":"1843-07-10T09:00:00Z","text":"The **mill** is ready for testing."}
{"type":"message","id":"m2","room":"r1","author":"u1","at":"1843-07-10T09:05:00Z","text":"Notes attached.","thread":"m1","reactions":[{"emoji":"thumbsup","by":["u2"]}],"files":[{"name":"notes.txt","path":"files/notes.txt"}]}
{"type":"message","id":"m3","room":"d1","author":"u1","at":"1843-07-10T10:00:00Z","text":"Lunch?"}
```

If you try this file first, the report says it would create 2 people, 1 team, 2 rooms, 3 messages, 1 reaction and 1
file, and nothing changes. After the import, `#engine-design` is in the _Engine_ team with Ada's reply in the thread
under Charles's message, and Ada and Charles have their direct message. If you run the same file again, the report says
that all eight records were already imported.
