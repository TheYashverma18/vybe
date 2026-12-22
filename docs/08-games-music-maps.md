# 8. Games, music, maps and extras

## In short

These features reuse the same building blocks as the rest of the app: rows in Postgres, live updates, and server functions for anything that needs a secret key. Each outside service is optional. If one is unavailable, its feature steps aside and the rest of the app carries on.

## Games

Six two-player games can be played inside a chat: chess, tic-tac-toe, Ludo, Connect Four, Reversi, and Dots and Boxes.

A game is **one row**: who's playing, whose turn it is, the whole board, and how it stands. A move updates that row, and the other player's screen follows.

```mermaid
sequenceDiagram
  participant A as Player A
  participant DB as Postgres
  participant B as Player B
  A->>DB: new game, waiting
  A->>DB: invitation message in the chat
  DB-->>B: live: invitation card
  B->>DB: accept
  DB-->>A: live: game on
  loop each move
    A->>DB: new board, B's turn
    DB-->>B: live: new board
    B->>DB: new board, A's turn
    DB-->>A: live: new board
  end
  A->>DB: finished
  DB-->>B: live: result
```

Because the board is stored whole, closing the app loses nothing: open the game again and it's exactly where you left it. A second live channel shows whether the other player has the game open. Finished games can be replayed, wins and losses are counted, and a rematch is one tap.

## Music on posts and stories

```mermaid
flowchart LR
  UI["Search and pick a clip"] --> S["Server function"]
  S --> Cat["Music catalogue: find the song"]
  S --> Pre["Preview service: 30 seconds of audio"]
  Cat --> UI
  Pre --> UI
```

Songs are searched in Spotify's catalogue. Spotify often has no preview audio for a track, so the app finds a matching 30-second preview from iTunes. People choose which part to use and balance the music against the video's own sound.

## Maps, weather, GIFs and AI captions

| Feature | How it works |
| --- | --- |
| Picking a place | An interactive map in the browser, with place search on the server |
| Shared locations in chat | A map picture fetched through the server, so the map key stays private |
| Weather sticker | The device's location, asked for once, and a free weather service |
| GIFs | Searched through the server |
| AI captions | Writes or improves a caption and suggests hashtags. Signed-in people only. |

## Lessons

- **Store the whole board, not only the moves.** Rejoining a game becomes "read one row".
- **A game invitation is just a message.** It gets delivery, push notifications and history for free.
- **Plan for each outside service to vanish.** An optional extra should never take the app down with it.
