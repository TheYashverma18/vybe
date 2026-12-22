# 9. Android and hosting

## In short

VYBE ships as two halves. The **web app** runs on Cloudflare Workers, close to whoever is using it. The **backend** is a Supabase project. The Android app is the same web app inside a native shell, so there is one app to build, not two.

## Where everything runs

```mermaid
flowchart LR
  Phone["Android app"] --> CW
  Web["Browser"] --> CW["Cloudflare Worker: pages and server functions"]
  Phone --> SB
  Web --> SB["Supabase: database, files, live updates"]
  SB --> EF["Edge functions: push and admin"]
  CW --> SB
  CW --> Ext["Music, maps, GIFs, AI"]
```

| Piece | Runs on | Why |
| --- | --- | --- |
| Pages and server functions | Cloudflare Workers | Starts instantly, runs near the user, nothing to keep switched on |
| Data, accounts, files, live updates | Supabase | One system with one set of security rules |
| Push sending | Supabase edge function | Sits next to the database that triggers it |
| Admin service | Supabase edge function | Separate sign-in and separate limits from the main app |

A push to the code repository builds and releases the web app automatically. Edge functions and database changes are released separately and on purpose, because they're harder to undo.

## Public settings and secrets

Settings come in two kinds, and mixing them up is one of the easiest ways to leak a key:

- **Public settings** are baked into the app when it's built. Anyone can read them in their browser.
- **Secrets** are read by the server on each request, and never reach the browser.

## The Android app

```mermaid
flowchart LR
  subgraph App["Android app"]
    Shell["Native shell"] --> View["VYBE, running in a web view"]
    View <--> Native["Native features, such as the contact picker"]
  end
  View --> Site["The live site"]
```

The shell is made with Capacitor. VYBE draws its pages on a server, so the shell loads the live site rather than a bundled copy. Most updates therefore reach Android as soon as the website is released, without a new store version. Native code loads only on Android, so the website never carries it.

There's one trade-off today: Android's web view doesn't support Web Push, so push notifications work in the browser but not inside the Android app yet.

## Lessons

- **One codebase, two apps.** Every fix reaches both.
- **Keep the native shell thin.** The less it does, the less often it needs a store release.
- **Release the risky parts by hand.** Automatic releases are great for pages and wrong for database changes.
