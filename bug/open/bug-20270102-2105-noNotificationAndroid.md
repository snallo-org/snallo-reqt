# No notification in Firefox on Android

version: v0.3.5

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
