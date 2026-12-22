# 7. Push notifications

## In short

VYBE uses standard **Web Push**, which reaches a phone or computer even when the app is closed. The interesting part is **who sends it: the database**. When a notification, message or call is added, a trigger tells a small edge function, which looks up the person's devices and sends the push. No screen has to remember to notify anyone, and a browser can't fake one.

## The whole path

```mermaid
sequenceDiagram
  participant B as Browser
  participant SW as Service worker
  participant DB as Postgres
  participant F as Push function
  participant PS as Browser's push service
  Note over B,F: Once per device
  B->>PS: subscribe
  B->>DB: remember this device for me
  Note over B,F: Every time something happens
  DB->>DB: message, call or notification added
  DB->>F: trigger: send a push for this
  F->>DB: load what happened and who to tell
  F->>PS: encrypted push for each device
  PS->>SW: deliver
  SW->>SW: show the notification
```

1. **Turning it on.** The browser asks for permission and gives the app a subscription, a private address for that device. It's saved against the signed-in person. If someone else signs in on the same device, it moves to them, so the last person's messages stop appearing there.
2. **Something happens.** The trigger sends only "a message was added, here's its id". The push function loads the details itself, so nothing sensitive depends on what the caller claims.
3. **If pushing fails, the message still goes through.** The trigger swallows its own errors. A broken push service must never stop people chatting.
4. **Clean-up.** When a push service says a device is gone, the device is forgotten.

## Ringing for a call

A call needs more than one notification. It has to start ringing, and it has to **stop**:

```mermaid
flowchart LR
  Start["Call starts"] --> Ring["Push: ring, with Accept and Decline"]
  Ring --> Accept["Accept: open the app and answer"]
  Ring --> Decline["Decline: works from the lock screen"]
  Ring --> Other["Answered elsewhere, or the caller gave up"]
  Accept --> Stop["Push: stop ringing on every device"]
  Decline --> Stop
  Other --> Stop
```

- The ring expires after 45 seconds, so a phone that was switched off doesn't ring for an old call.
- Declining works without opening the app. The ring carries a signed one-call token, so only a device that was actually rung can decline it.
- When the call is answered, declined or ended, a second push takes the ringing notification down on every device.

## Lessons

- **Send ids, not content**, between internal parts. The receiver loads the truth itself.
- **Pushes are allowed to fail. Messages aren't.** Keep the two apart.
- **Stopping is half the feature.** A phone that keeps ringing after you've answered on your laptop feels broken.
- **Browsers replace subscriptions now and then.** The app quietly checks its own each time it starts.
