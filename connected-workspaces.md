# Connected workspaces

[Documentation](README.md) › Connected workspaces

You can connect two Lockroom servers so that they can share rooms (Enterprise, on both servers). Under **Administration →
Connected workspaces**, one admin makes an invitation code and gives it to the other server's admin, who pastes it under
**Connect with a code**. The code works once, for 24 hours. Both sides then see the other's workspace name and URL.
**Check** shows whether the other server answers, and both sides can choose **End connection** at any time.

To share a room, pick it and the workspace under **Shared rooms** and choose **Share**. The other server's admin sees
the offer there and chooses **Accept**. This makes a private room on their side, with them as its owner, and they can
invite their own people as usual. The room's recent messages are included. To share a private room, an administrator
must be its owner or moderator. If they no longer are when the other side accepts, the offer has expired and they have
to make a new one. From then on messages and thread replies appear on both sides as they are sent, and people from the
other side have their workspace's name next to theirs. Edits, deletions and reactions also appear on both sides. People
can only change their own messages. Files posted in the room are copied to the other server, within that server's own
size limit.

The rules of the room apply to people from the other side in the same way as to members who are not moderators: who may
post, reply or react, and whether it is read-only or broadcast. Once the room is archived, they can no longer post,
edit, delete and react. While a room is shared, it cannot move into a closed team, get a higher classification level or
have an access policy, because Lockroom cannot check the people on the other side.

The server that shared the room decides the order of the messages. A message from the other side goes to this server
first and then appears for everyone, so both sides always show the same messages in the same order. If that server
cannot be reached, people on the other side see that they should try again later, and nothing is lost. If the other
server was down, it gets the waiting messages when it is back, in order and once. Each side keeps its own members,
permissions, data-loss rules, retention and audit log. The servers only exchange the messages of the shared room and the
names of the people who wrote them (usernames, if full names are hidden), and never email addresses or member lists.
People from the other side do not have an account on your server. They cannot sign in, are not listed under People and
do not use a seat.

When one side ends the connection, every shared room stays on both servers as an ordinary room with all messages so far.
The room says that it is no longer shared, and the servers do not exchange anything more. If you connect again, you can
share a room again. The other side then gets a new room for it. A retention policy only removes old messages on its own
server.

Servers talk to each other directly over HTTPS at their public URLs, so each must be able to reach the other. Every
request between them is signed with the sending server's own key, and is only accepted once and within a few minutes.
Lockroom refuses a server that is not connected, or whose connection has ended. To connect a server on a private network,
add its host to **Administration → General → Internal hosts integrations may call**.
