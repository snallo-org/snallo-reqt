# No notification in Firefox on Android

version: v0.3.5 and v0.3.6

## What happens

Notifications are on in Firefox on Android. When someone else writes a snall, no notification comes.

## What should happen

- A notification comes some seconds after the snall, see Feature: notifyNewSnall.

## How to reproduce it

1. Turn on notifications in Firefox on Android.
2. Let someone else write a snall in one of your channels, and do not read it.

## Discussion

- Found by the founder on 2027-01-02, just after the deploy of v0.3.5.
- Cause: what the server sent was empty. That is allowed by the standard, and Mozilla takes it and sends it on. But Firefox on Android wants to decrypt everything it gets, and throws away a
  message that has nothing to decrypt: `PushPayload` in `components/push/src/internal/crypto.rs` in https://github.com/mozilla/application-services gives an error without a body.
- Found by reading the source code. It has not been seen in the log of a phone.
- Tests: they use Chrome on a computer, where empty messages work, and an imitated push service. An agent has sent both an empty and an encrypted message by way of the real service of Mozilla,
  and both arrived. That does not show what Firefox on Android does with them.
- Corrected in 33d4b76, which is v0.3.6: what is sent is one word that is always the same, and encrypted. To be closed when the founder has got a notification on the phone.
- With v0.3.6 the founder got a notification in Firefox on Ubuntu, but still not on Android. The server had no keys from the phone, although v0.3.6 had been opened there.
- Cause, probably: Firefox on Android does not tell which key of the server an address was made for (`appServerKey = null` in `WebPushEngineIntegration.kt`). Then the web client took the address
  for one with another key, removed it and asked for a new one, each time it was opened. It seems to stop somewhere there on the phone, before the keys are sent. Exactly where is not known.
- Corrected in cca1831, which is v0.3.7: the web client remembers the key itself, and keeps the address. The tests now also imitate a web browser that does not tell its key.
- Seen by the founder with v0.3.7 on 2027-01-02: the server got the keys of the phone when snallo was opened, and a notification came with snallo closed and the phone locked for a while before.
- It was late: the snalls were written from 21:39:05 to 21:40:02, and the notification says 21:42. In Firefox on Ubuntu it had already come. Probable cause: snallo asks for high urgency, but Mozilla does not
  pass that on to Google (`send` in `autoendpoint/src/routers/fcm/client.rs` in https://github.com/mozilla-services/autopush-rs gives no priority), and then Android may wait while the phone is not used.
