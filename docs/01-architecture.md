# 1. Architecture

## In short

VYBE is one web app. The same code draws pages on a Cloudflare Worker and then runs in the browser. Supabase is the whole backend: Postgres for data, Auth for accounts, Storage for files, Realtime for live updates, and two small edge functions.

The key decision: **the browser talks to the database directly**, using the signed-in person's own token. There is no hand-written API in between for everyday reads and writes. Security lives in the database as row-level rules (see [Data and security](02-data-and-security.md)). Most features come down to "add a row" or "read some rows", and a bug on a screen can't show you rows the database refuses to hand over.

Work that needs a secret runs on the Worker as **server functions**: signing in by username, rate limits, AI captions, music and place search, and call relay logins.

## The parts

```mermaid
flowchart TB
  subgraph Browser["Browser or Android app"]
    Pages["Screens"]
    Data["Data layer"]
    Calling["Calling engine"]
    Queue["Offline queue"]
    SW["Service worker"]
  end
  subgraph Worker["Cloudflare Worker"]
    SSR["Server rendering"]
    SF["Server functions"]
    Routes["API routes"]
  end
  subgraph Supabase["Supabase"]
    PG[("Postgres + row-level security")]
    RT["Realtime"]
    Storage["File storage"]
    Auth["Auth"]
    Edge["Edge functions"]
  end
  Pages --> Data
  Data --> PG
  Data --> Storage
  Data --> Auth
  Data --> Queue --> PG
  RT --> Pages
  Calling --> PG
  Data -- "secret-key work" --> SF
  Calling -- "relay logins" --> Routes
  SF --> PG
  PG -- "triggers" --> Edge
  Edge -- "Web Push" --> SW
```

| Part | Job |
| --- | --- |
| Screens | What you see. One per address. |
| Data layer | One small set of functions per feature: messages, posts, stories, games and so on |
| Calling engine | Voice and video calls. Kept apart from the screens so a call survives moving between pages. |
| Offline queue | Holds actions that must not be lost until the connection is back |
| Service worker | Shows push notifications, handles their buttons, and caches files |
| Server rendering | Sends a ready-drawn first page, and an error page instead of a blank screen if something crashes |
| Server functions | Anything that needs a secret key |
| Edge functions | One sends push notifications. The other serves a separate admin dashboard. |

## Follow one action: opening the feed

```mermaid
sequenceDiagram
  participant B as Browser
  participant W as Cloudflare Worker
  participant S as Supabase
  B->>W: open the home page
  W-->>B: page and app code
  Note over B: React takes over the page
  B->>B: restore the saved session
  B->>S: ask for posts, with my token
  S->>S: keep only posts I may see
  S-->>B: posts
  B->>S: subscribe to new posts
  S-->>B: new posts as they are published
```

1. The Worker sends a drawn page with the app's code.
2. The browser restores the saved session and keeps its token fresh.
3. The feed asks the database for posts. The request carries the person's token, so the database knows who is asking and filters by privacy, blocks and follows.
4. The result is cached. Data counts as fresh for 30 seconds, and failed reads are retried with growing pauses.
5. The page subscribes to changes, so new posts show up without a refresh.

## Follow one action: asking for an AI caption

```mermaid
sequenceDiagram
  participant B as Browser
  participant W as Worker
  participant G as AI model
  B->>W: write me a caption, with my token
  W->>W: is this a real, signed-in person?
  W->>G: request with the secret key
  G-->>W: caption
  W-->>B: caption
```

The browser calls the function as if it were local. The framework turns that into a request to the Worker, and shared code attaches the person's token on the way out and checks it on the way in. The secret key never leaves the server.

Sign-in functions are the exception. They run before anyone is signed in, so rate limits protect them instead (see [Accounts](03-accounts.md)).

## Live updates

The app opens a live channel wherever it needs fresh data, narrowed to the rows that matter:

| Where | Listens for |
| --- | --- |
| An open chat | Messages and read positions in that chat |
| The chat list | Changes that reorder chats or update unread counts |
| Everywhere in the app | Incoming messages, notifications and calls |
| During a call | Setup and control messages for that call |
| An open game | Moves, and whether the other player is there |
| The feed | New posts and tweets from other people |

Live updates obey the same row-level rules as normal reads: you only receive changes to rows you're allowed to see.

## Working offline

Likes, saves, follows, reposts and sent messages go through a queue kept on the device. Each kind of action has one function that does the real write, used for the first try and for every retry. Opposites such as like and unlike collapse into the latest one, so quick double taps never fight each other. When the connection returns, the queue empties itself.

## Lessons

- **Live updates don't replay the past.** A live channel only shows what happens after you join it, so each screen also loads the current data.
- **The public key really is public.** Any browser app that talks to its database ships a key everyone can see. It only names the project. The row-level rules are what protect the data.
- **Give every build an id.** The service worker is registered with it, so each release replaces the old worker instead of leaving people on stale files.
