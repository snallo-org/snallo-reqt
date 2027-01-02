# snallo is black after the back button on Android

version: v0.3.7

## What happens

After a press on the back button of the phone, snallo is black when it is opened from its icon on the home screen. It works again only when all apps have been closed.

## What should happen

- snallo is shown as usual when it is opened again.

## How to reproduce it

1. Open snallo from the icon on the home screen, installed by Firefox on Android.
2. Press the back button of the phone once, without going anywhere first.
3. Open snallo from the icon again.

## Discussion

- Found by the founder on 2027-01-02, just after the deploy of v0.3.7. It is not known if it happened in earlier versions too.
- The founder tried again the same evening: it is black at once after the back button, and still black when snallo is opened from the icon again, also after more than a minute.
- Cause: a bug in Firefox on Android, which happens with every installed web app: https://bugzilla.mozilla.org/show_bug.cgi?id=2079243. Firefox closes the page but not its window, and the icon then
  leads to the same empty window. It is corrected in Firefox 164, and Mozilla has verified it on a phone from Samsung.
- snallo does not add anything to go back to when it is opened. There is now a test of that in `WebClientSuite`.
- Until then: leave snallo with the home button. If it is black, close all apps and open snallo again.
- To be closed when the founder has Firefox 164 and has seen that the back button closes snallo.
