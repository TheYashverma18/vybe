# 4. Feed, posts, stories and tweets

## In short

VYBE has three kinds of content, each with its own privacy choices:

| Kind | What it is | Who it can be for |
| --- | --- | --- |
| Post | Photos or video with a caption and optional music | Everyone, followers, or close friends |
| Story | Full-screen photo or video with stickers, lasting 24, 48 or 72 hours | Everyone, followers, close friends, or a hand-picked list |
| Tweet | Short text, optionally with media or a poll | Everyone, followers, or close friends |

Publishing follows the same pattern every time: **upload the files, then add one row**. Counters, notifications, mentions and pushes are done by the database. Who can see what is decided by the database too, not by the screens.

## The feed

```mermaid
flowchart LR
  P["Public photo and video posts"] --> M["Merge by time"]
  R["Reposts by you and people you follow"] --> M
  T["Tweets you're allowed to see"] --> M
  M --> UI["One scrolling list, newest first"]
  RT["Live updates"] --> UI
```

There is no ranking algorithm: the feed is in time order. It loads a page at a time and picks up new posts while you're looking at it. Explore and search add people, trending hashtags and discovery.

## Follow one action: publishing a post

```mermaid
sequenceDiagram
  participant B as Browser
  participant S as Private file storage
  participant P as Posts
  participant T as Triggers
  B->>S: upload files into my own folder
  B->>P: add the post
  P->>P: rule: you can only post as yourself
  P->>T: post added
  T->>T: update my post count
  T->>T: notify tagged people
```

Files go first so a post never appears with missing photos. If an upload fails, there's no half-made post to clean up. Drafts are kept separately, where only their owner can read them.

## Follow one action: posting a story

```mermaid
flowchart LR
  A["Upload photo or video"] --> B["Save stickers and drawings"]
  B --> C["Find mentions and hashtags"]
  C --> D["Add the story with its end time"]
  D --> E["Add the hand-picked audience"]
  E --> F["Add mentions, which notify people"]
```

The order of the last two steps matters. When a mention is added, the database checks whether that person may see the story before telling them about it. The audience has to be in place by then, or people would be notified about a story they can't open, or not told about one they can.

Expired stories are hidden from everyone but their owner by the read rule itself, so nothing has to run at the exact moment a story ends. Highlights keep chosen stories visible for longer. Polls, sliders, questions and countdowns each store their answers separately.

## Tweets

Tweets work like posts, with text first. Media uploads show a real progress bar, and likes, replies, reposts, bookmarks and poll votes each have their own counters and notifications.

## Comments, saves and insights

- **Comments** on posts and tweets share one data layer, so replies, likes, pinning and sorting behave the same in both places.
- **Saves** can be grouped into collections. Bookmarked tweets appear on the same page as saved posts.
- **Insights** show authors the views and shares on their own posts.
- **Blocking** works both ways: neither person sees the other's posts, because the read rule checks it.

## Lessons

- **Let the read rule handle expiry.** A clean-up job can run late. A rule that compares the time can't.
- **Order your writes around your triggers.** When one row's trigger depends on another row, the second must exist first.
- **One pattern for everything.** "Upload, then add one row" works for posts, stories, tweets and chat media alike.
