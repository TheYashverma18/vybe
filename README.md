# How VYBE works

VYBE is a social app: stories, photo and video posts, short text posts ("tweets"), chats, voice and video calls, push notifications, and two-player games you can play inside a chat. It runs at [vybe.college](https://www.vybe.college).

This repository explains the **architecture**: how the pieces fit together, what happens when you tap a button, and why it was built this way. **It contains no source code.** VYBE's code is private.

## The big picture

```mermaid
flowchart LR
  subgraph Device["Phone or browser"]
    UI["React app"]
    SW["Service worker"]
  end
  subgraph Worker["Cloudflare Worker"]
    SSR["Server rendering"]
    FN["Server functions"]
    API["API routes"]
  end
  subgraph Supabase["Supabase"]
    AUTH["Auth"]
    DB[("Postgres with row-level security")]
    RT["Realtime"]
    FILES["File storage"]
    EDGE["Edge functions"]
  end
  UI -- "reads and writes as the signed-in user" --> DB
  UI -- "live updates" --> RT
  UI -- "photos, video, voice notes" --> FILES
  UI -- "work that needs a secret key" --> FN
  UI --> AUTH
  FN --> DB
  API -- "short-lived relay logins" --> TURN["Call relay"]
  DB -- "triggers call out" --> EDGE
  EDGE -- "push notifications" --> SW
```

Five ideas explain most of VYBE:

1. **The browser talks to the database directly.** Every table has row-level security, so the database itself decides what each signed-in person may read or change. Most features need no server code at all.
2. **Work that needs a secret key runs on a Cloudflare Worker.** Signing in by username, rate limits, AI captions, music search, place search and call relay logins are small server functions.
3. **Live updates are database changes.** New messages, read ticks, incoming calls, notifications and game moves all reach the app the same way.
4. **The database starts side effects itself.** Triggers keep counters right, create notifications and send pushes. The app can't forget to, and nobody can fake them.
5. **Calls are peer to peer.** Setup messages travel as database rows. Audio and video go straight between devices, or through a relay when a network blocks that.

## Read more

| Page | What you'll learn |
| --- | --- |
| [1. Architecture](docs/01-architecture.md) | The parts, how a page loads, how server functions work, live updates, working offline |
| [2. Data and security](docs/02-data-and-security.md) | How the data is organised, and how the database protects it |
| [3. Accounts](docs/03-accounts.md) | Sign-up with an emailed code, login by username, slowing down guessing |
| [4. Feed, posts, stories and tweets](docs/04-feed-posts-stories-tweets.md) | Publishing, privacy levels, counters and the feed |
| [5. Chats](docs/05-chats.md) | Sending a message, read ticks, message requests, media |
| [6. Calls](docs/06-calls.md) | One-to-one and group calls, ringing, relays, call quality |
| [7. Push notifications](docs/07-push-notifications.md) | How a database change becomes a notification on a locked phone |
| [8. Games, music and maps](docs/08-games-music-maps.md) | In-chat games, music clips, maps, weather, GIFs, AI captions |
| [9. Android and hosting](docs/09-android-and-hosting.md) | The Android app, and where everything runs |

New here? Read pages 1 and 2 first. Everything else builds on them.

## Built with

| Layer | Tools |
| --- | --- |
| Web app | React 19, TanStack Start, Router and Query, Tailwind CSS 4, shadcn/ui, Vite |
| Server | Cloudflare Workers |
| Backend | Supabase: Postgres, Auth, Storage, Realtime, Edge Functions |
| Calls | WebRTC, with a Cloudflare relay |
| Notifications | Web Push and a service worker |
| Mobile | Capacitor (Android) |

## A few words used throughout

- **Row-level security**: rules attached to a database table that decide, row by row, what the signed-in person may read, add, change or delete.
- **Trigger**: something the database does by itself when a row is added or changed, such as "when someone likes a post, add 1 to its like count and notify the author".
- **Realtime**: Supabase's feature that sends database changes to connected apps as they happen.
- **Server function**: a function the app calls like any other, but that runs on the server, where secret keys live.
- **Service worker**: a small script the browser keeps running for an app, even when its page is closed. It shows push notifications.

## Copyright

Copyright (c) 2026 Yash Verma. All rights reserved. You're welcome to read these pages and link to them. Copying, republishing or reusing the text and diagrams needs written permission. See [LICENSE](LICENSE).
