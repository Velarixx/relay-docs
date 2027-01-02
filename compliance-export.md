# Compliance export format

[Documentation](README.md) › Compliance export format

Lockroom Enterprise can export a room, or everything that certain people wrote, for legal or compliance review
(**Administration → Exports**). The result is one UTF-8 JSON file. The audit log records every export request and every
download.

## Top level

| Field        | Type              | Meaning                                                                                         |
| ------------ | ----------------- | ----------------------------------------------------------------------------------------------- |
| `format`     | string            | Always `relay-compliance-export`.                                                               |
| `version`    | number            | Format version, currently `1`.                                                                  |
| `exportedAt` | ISO 8601 string   | When the file was made.                                                                         |
| `exportedBy` | user id or `null` | Who asked for it.                                                                               |
| `scope`      | `rooms`/`users`   | Whether whole rooms or chosen people's messages were exported.                                  |
| `filters`    | object            | `ids` exported, and the optional `from` / `to` period.                                          |
| `users`      | array             | Everyone who appears in the export (see below).                                                 |
| `rooms`      | array             | Each room involved, with its messages (see below).                                              |
| `marking`    | object            | `text`: the [workspace marking](admin-guide.md#workspace-marking). Left out when there is none. |

## Users

`id`, `username`, `displayName`, `email` (may be `null`), `type` (`member`, `guest`, `bot`, `visitor`) and `active`.
`displayName` is the full name, even if the workspace hides full names from users.

## Rooms

`id`, `type` (`channel`, `private`, `dm`, `team`, `discussion`, `livechat`), `name`,
`encrypted`, `createdAt`, `members` (`userId`, `role`) and `messages`.

With `scope: users`, a room only contains the messages of the chosen people.

## Messages

| Field                                | Meaning                                                                                      |
| ------------------------------------ | -------------------------------------------------------------------------------------------- |
| `id`, `seq`                          | The message and its position in the room.                                                    |
| `authorId`                           | The writer (`null` for system messages).                                                     |
| `kind`                               | `user` or `system`; `systemType` names system events.                                        |
| `body`                               | The text (Markdown source). Empty for encrypted messages.                                    |
| `sentToCustomer`                     | Livechat: what the customer got instead of `body`, if it was translated: `language`, `body`. |
| `ciphertext`                         | Encrypted rooms only: the text as stored, which Lockroom cannot read.                        |
| `internal`                           | Livechat: a note between agents that the customer never saw.                                 |
| `threadRootId`                       | Set on thread replies.                                                                       |
| `createdAt`, `editedAt`, `deletedAt` | When it was written, last edited, deleted.                                                   |
| `revisions`                          | Earlier versions, oldest first: `body`, `ciphertext`, `replacedAt`.                          |
| `attachments`                        | Files: `id`, `name`, `mime`, `size` in bytes and `sha256` checksum.                          |

If a message was deleted while under legal hold, the export has the text from that moment. Attached files are listed by
checksum. Their contents are not part of the JSON file.

## Scheduled exports

Under **Administration → Exports → Scheduled exports**, you can set up an export that runs automatically, daily or
weekly, for certain rooms, certain people, or everything. Each run covers the time since the last one that arrived, one
day or week at a time. If runs failed or Lockroom was not running, the next run catches up with several exports, the oldest
first. If an export fails, Lockroom tries it again at the next run, and the later ones wait for it, so check one that keeps
failing. If a run was interrupted because its server stopped, it runs again after six hours. Every period begins two
minutes before the last one ended, so a message can be in two runs, with the same `id`. Lockroom writes the export to the
storage bucket (under `exports/<date>-<id>/`) or to a folder on an SFTP server, in one of three formats:

- **JSON**: `export.json`, the format above.
- **CSV**: `messages.csv`, one row per message (UTF-8 with a byte-order mark, so spreadsheet programs read accents
  correctly). Encrypted messages are marked, not decrypted. If a spreadsheet would read a cell as a formula, the cell
  begins with a `'`. The JSON format has every text unchanged.
- **EML**: one mail file per message, `<room id>-<seq>.eml`, with the author as sender, the
  room as recipient, the time as date and thread replies linked with `In-Reply-To`.

Next to the files is `manifest.json`:

```json
{
  "format": "relay-compliance-export-manifest",
  "version": 1,
  "exportId": "…",
  "createdAt": "2026-11-25T02:00:00.000Z",
  "scope": "rooms",
  "exportFormat": "csv",
  "period": { "from": "2026-11-24T02:00:00.000Z", "to": "2026-11-25T02:00:00.000Z" },
  "files": [{ "name": "messages.csv", "size": 18342, "sha256": "…" }]
}
```

The list of exports shows every run and its outcome. If a run went to the storage bucket, **Download** gives you a
`.zip` with all its files. If a run could not reach its destination, the list says why. Lockroom stores the SFTP password
encrypted and never shows it again.

With a [workspace marking](admin-guide.md#workspace-marking), `manifest.json` has the same `marking` as the export,
`messages.csv` has it in a last column `workspace_marking`, and each mail file in a header `X-Relay-Marking`. An export
has the marking from the moment it was made. With more than one server, that can be the marking from up to ten seconds
before.

Lockroom checks the SFTP server by its host key. Enter the fingerprint as `ssh-keygen -lf` prints it (`SHA256:…`), or leave
it empty. The first connection then records the key, and the schedule shows it. Every later run must get the same key.
If the server has another key, Lockroom does not send anything, and the export fails with "host key mismatch". If you
change the server, Lockroom forgets the recorded key.
