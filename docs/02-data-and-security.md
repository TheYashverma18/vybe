# 2. Data and security

## In short

All of VYBE's data lives in one Postgres database. Since the browser queries it directly (see [Architecture](01-architecture.md)), **the database is the security boundary**. Every table has row-level security switched on, and its rules spell out who can read and write which rows.

It's a sizeable database: about 66 tables, 100 functions, 50 triggers and 200 security rules.

## How the data is organised

```mermaid
flowchart LR
  People["People: profiles, follows, close friends, blocks"]
  Posts["Posts: posts, likes, comments, saves"]
  Stories["Stories: stories, views, audiences, highlights"]
  Tweets["Tweets: tweets, attachments, likes, replies"]
  Chats["Chats: conversations, members, messages, receipts"]
  Calls["Calls: calls, call events, group rooms"]
  Games["Games: sessions, scores"]
  Notes["Notifications: in-app and push devices"]
  People --> Posts
  People --> Stories
  People --> Tweets
  People --> Chats
  Chats --> Calls
  Chats --> Games
  Posts --> Notes
  Stories --> Notes
  Tweets --> Notes
  Chats --> Notes
  Calls --> Notes
```

Each person has one profile, and its id is the same as their account id. Everything a person owns points back to that one id, which keeps the security rules simple: most start with "is this row mine?"

## How the rules read

A rule is a condition on a row. In words, the one for reading posts is:

```mermaid
flowchart TB
  Q["Can I see this post?"] --> Mine{"Is it mine?"}
  Mine -- yes --> Show["Show it"]
  Mine -- no --> Hidden{"Draft, archived, or either of us blocked the other?"}
  Hidden -- yes --> Hide["Hide it"]
  Hidden -- no --> Who{"Who is it for?"}
  Who -- "everyone" --> Show
  Who -- "followers" --> F{"Do I follow them?"}
  Who -- "close friends" --> C{"Am I on their list?"}
  F -- yes --> Show
  F -- no --> Hide
  C -- yes --> Show
  C -- no --> Hide
```

The database runs this check for every row of every request. "Me" is whoever the signed token says is asking, not something the app claims. That's what makes it safe for the browser to talk to the database.

Questions that many rules share, such as "is this person in this chat?" or "has either person blocked the other?", live in small helper functions, so there's one answer everywhere.

A second layer sits on top: permissions. Rules decide which rows; permissions decide whether a kind of visitor may touch the table at all. Signed-out visitors can't read chats, messages, stories, calls or notifications. Push keys and sign-in records are readable only by server code.

## Follow one action: liking a post

```mermaid
sequenceDiagram
  participant B as Browser
  participant L as Likes
  participant P as Post
  participant N as Notifications
  participant D as Author's phone
  B->>L: add a like, as me
  L->>L: rule: you can only like as yourself
  L->>P: trigger: add 1 to the like count
  L->>N: trigger: notify the author
  N->>D: trigger: send a push
```

The browser adds one row. The database does the rest, so counts, notifications and pushes can't be skipped or faked by the app.

## What triggers do

| Kind | Examples |
| --- | --- |
| Counters | Like, comment, view and repost counts |
| Notifications | Likes, comments, follows, tags, story mentions |
| Pushes | New notifications, messages and calls |
| Rules | Refuse a call to someone who's busy, or too many pinned posts |
| Guards | Stop people changing fields they shouldn't, such as their own role in a group chat |
| Accounts | Create a profile for each new account |

## Files

Photos, videos and voice notes live in storage buckets. A file's path starts with the id of the person or chat it belongs to, and the storage rules check that first part.

| Files | Who can open them |
| --- | --- |
| Profile photos and banners | Anyone |
| Post media | People who can see the post |
| Story media | People who can see the story, and anyone for highlights |
| Chat media | Members of that chat |

Private files have no permanent link. The app asks for a short-lived signed link, and only gets one if the rules allow it.

## Lessons

- **Security rules ship with the table, not after it.** A table without them is open to anyone with the public key.
- **Don't let a rule read its own table.** "You can see members of chats you're a member of" loops forever if written directly. A helper function breaks the loop.
- **Let the database count.** Counters kept by the app drift. Counters kept by triggers don't.
- **Guard the update, not only the insert.** It's easy to check who may join a chat and forget to check what they may change afterwards.
