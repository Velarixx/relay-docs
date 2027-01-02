# Data-loss rules

[Documentation](README.md) › Data-loss rules

Enterprise workspaces can stop sensitive text from being shared in messages, under
**Administration → Data-loss rules**.

A rule has a name, a pattern and an action:

- **Block the message**: the message is not sent. The sender sees which rule stopped it.
- **Mask what matched**: the message is sent with the matching text replaced by dots.

Patterns are regular expressions and do not distinguish between capitals and small letters. The page has ready-made
patterns for card numbers, IBAN bank accounts and email addresses as a starting point. Lockroom refuses patterns with
nested repetition, such as `(a+)+`, because checking a message could then take a very long time.

## What is checked

- New messages and edits in channels, private rooms, direct messages and threads.
- Forwarded messages, even if the rule is newer than the message.
- The names of files that people send. A rule that blocks stops the file, and asks the sender to give it another name. A
  rule that masks replaces the matching part of the name with dots. In the names of files that come by email, from a
  messaging channel or from a connected workspace, both kinds of rules replace it. See [File names](#file-names).
- Messages from livechat customers. Lockroom can't refuse customer emails, so blocking rules mask them instead.
- Messages from integrations and bots are not checked.
- The server can't read messages in end-to-end encrypted rooms, so they are not checked.

The audit log records every block and mask (`dlp.blocked`, `dlp.masked`) with the rule's name and the room, but without
the message text. It also records when rules are added, changed and removed.

A rule also finds text with invisible characters in it, and letters and digits in another form, such as full-width
ones. Masking does not change the rest of the message.

## File names

Cameras and phones often name photos after the date and time, such as `20261231123045.jpg` or `1767225600000.jpg`, which
looks like a card number. In the name of a file, 13 to 19 digits in a row, with or without spaces and other signs
between them, therefore only count if:

- their check digit is right, as it is in every card number, and
- they don't begin with a date (year, month and day) and aren't a time in milliseconds.

This applies to every rule, including your own. Fewer or more digits, and matches with letters in them, always count.
All matches in the text of a message also count.

## Without a licence

If the licence expires or no longer includes data-loss rules, the rules stop applying. Lockroom keeps them for when the
licence is renewed.
