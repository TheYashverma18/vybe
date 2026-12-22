# 5. Chats

## In short

A chat has members, and each member has a role and a "read up to here" time. Sending a message is **one new row, added straight from the browser**. The database checks that the sender is in the chat. Then the live channel delivers the message to everyone who has the app open, and a trigger sends a push notification to the members' devices.

Read ticks work the same way in reverse: the reader records how far they've read, and the sender's screen updates live.

## Follow one action: sending a message

```mermaid
sequenceDiagram
  participant A as Sender
  participant DB as Postgres
  participant B as Receiver
  A->>DB: add a message
  DB->>DB: rule: it's from me, and I'm in this chat
  DB->>DB: triggers: move chat to the top, queue a push
  DB-->>B: live: new message
  alt chat is open and visible
    B->>DB: read up to here
  else app is open in the background
    B->>DB: delivered
  end
  DB-->>A: live: delivered or read
```

If the sender is offline, the message waits in the offline queue and goes out when the connection returns.

## Read ticks

Messages move from **sent** to **delivered** to **read**. Ticks are easy to get wrong, so three mechanisms back each other up:

1. **A "read up to here" time per member.** Everything older counts as read, even if something else was missed.
2. **A receipt per message per reader.** Adding one makes the database mark the message as read.
3. **A database function that does the same update** with its own membership check, in case the first two didn't go through.

The reader's browser never edits the sender's message. It isn't allowed to. It writes its own receipt, and the database updates the status.

## Starting a chat

- **Direct chats** are reused: the app first looks for an existing chat with exactly the two of you.
- **Group chats** make their creator an admin. Only the creator and admins can add people, and only admins can change roles.
- **Message requests**: a message from someone you don't follow can land in a separate Requests list until you accept, depending on your settings. The database makes that decision when the chat starts.

```mermaid
flowchart LR
  New["Someone starts a chat with me"] --> Q{"Do I follow them, or accept messages from everyone?"}
  Q -- yes --> Main["Main chat list"]
  Q -- no --> Req["Requests"]
  Req -- "I accept" --> Main
```

## What a message can be

Text, photos, videos, files, voice notes, a shared post, a game invitation, a story mention, or a system notice such as "created the group". They all share one list, so replies, ordering and live delivery work the same for each. Chat files are stored under the chat's id, and only its members can open them.

## Reactions, pins and deleting

- **Delete for me** hides the message for one person and leaves it for everyone else.
- **Delete for everyone** clears the content and leaves a "deleted" marker, so the conversation still makes sense.

## Lessons

- **Mark as read only when the chat is visible.** Otherwise a background tab shows read ticks for messages nobody saw.
- **Never let one person's app edit another person's message**, even for something as small as a tick.
- **A single "read up to here" time beats thousands of receipts** when something goes missing.
