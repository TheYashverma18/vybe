# 6. Calls

## In short

Voice and video calls use **WebRTC**: audio and video travel directly between the two devices. First the devices have to swap setup messages: an offer, an answer, and the network addresses they can be reached on. That swap is called **signalling**, and VYBE does it through the database. A call is a row, each setup message is a row, and both sides listen for them live. There's no separate signalling server to run.

When a direct connection is impossible, because of strict office Wi-Fi or some mobile networks, the call goes through a **relay**. The app gets a short-lived relay login from the server, so no permanent relay password ever reaches the browser.

## Follow one action: a one-to-one call

```mermaid
sequenceDiagram
  participant A as Caller
  participant W as Worker
  participant DB as Postgres
  participant B as Callee
  A->>A: ask for microphone and camera
  A->>DB: start a call
  DB->>DB: not calling yourself, nobody is busy
  DB-->>B: live: incoming call
  DB-->>B: push: ring the phone
  A->>W: relay login, please
  W-->>A: login valid for one hour
  A->>DB: offer
  B->>B: accept, ask for microphone
  B->>DB: anything I missed?
  B->>DB: answer
  DB-->>A: live: answer
  A->>DB: network addresses
  B->>DB: network addresses
  A-->>B: audio and video, direct or through the relay
```

1. **Permission first.** The app asks for the microphone before starting the call, so nobody's phone rings for a call that can't happen.
2. **The database decides who's busy.** Two people calling each other at the same moment is a race. One place has to settle it, and the database can.
3. **Ringing** reaches an open app through the live channel, and a closed one through a push notification with Accept and Decline buttons.
4. **Catching up.** The callee asks for any setup messages sent before they started listening. Repeats are ignored.
5. **Connected.** Both sides keep sending a heartbeat, so a crashed phone doesn't leave a call open forever.

## The life of a call

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> calling: I call
  calling --> ringing: their device rings
  idle --> incoming: someone calls me
  ringing --> connecting: they accept
  incoming --> connecting: I accept
  connecting --> connected
  connected --> reconnecting: network drops
  reconnecting --> connected
  ringing --> timed_out: no answer in 30 seconds
  incoming --> missed: I never picked up
  ringing --> rejected: they decline
  calling --> cancelled: I hang up first
  calling --> busy: they're in another call
  connected --> ended: someone hangs up
  reconnecting --> ended: could not recover
```

One part of the app owns this state, and every screen only reads it. That's how a call keeps going while you browse the feed, with a small floating bar to bring it back.

## Inside the calling engine

| Part | Job |
| --- | --- |
| Conductor | Owns the state above and tells the others what to do |
| Signalling | Sends and receives setup messages, and replays missed ones |
| Connection | Wraps the WebRTC connection itself |
| Media | Microphone and camera: get, mute, switch, release |
| Relay logins | Fetches them, keeps them in memory, renews them early |
| Video quality | Turns video up or down as the network changes |
| Tab coordinator | Makes sure only one browser tab controls a call |
| Diagnostics | Records a short quality summary after each call |

## Group calls

```mermaid
flowchart LR
  A["Person A"] <--> B["Person B"]
  A <--> C["Person C"]
  A <--> D["Person D"]
  B <--> C
  B <--> D
  C <--> D
```

Everyone connects to everyone else. That's called a mesh. It needs no media server and works well for small groups, though each extra person adds work for every device.

In every pair, both sides need to agree on who makes the offer. VYBE compares the two people's ids and the lower one always goes first. No discussion needed, and no two offers crossing in the air. Hosts can invite, lock the room, change roles, remove people and end the call for everyone.

## Keeping calls clear

While video is on, the app checks the connection every few seconds. After two bad readings in a row it lowers video quality, and after a steady good spell it raises it again. **Audio is never touched**: a call with frozen video is better than one you can't hear.

A voice call can become a video call halfway through. One side asks, the other accepts, and the camera is added without interrupting the sound.

## Lessons

- **Listen, then catch up.** Without step 4, an offer sent a moment too early is lost, and the call never connects.
- **Test on mobile data.** Calls between two home networks often work without a relay, which hides the problem until real people try.
- **Two open tabs will both answer the phone** unless something stops them.
