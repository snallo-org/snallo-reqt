# snallo is black after the back button on Android

version: v0.3.7

## What happens

After a press on the back button of the phone, snallo is black when it is opened from its icon on the home screen. It works again only when all apps have been closed.

## What should happen

- snallo is shown as usual when it is opened again.

## How to reproduce it

Not known for sure. What the founder did:

1. Open snallo from the icon on the home screen, installed by Firefox on Android.
2. Press the back button of the phone.
3. Open snallo from the icon again.

## Discussion

- Found by the founder on 2027-01-02, just after the deploy of v0.3.7. It is not known if it happened in earlier versions too.
- The cause is not known. To be tried: does it happen each time, and does it also happen when one has gone to another channel first, so that there is somewhere to go back to?
