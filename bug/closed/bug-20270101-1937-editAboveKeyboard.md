# The box for editing a snall is partly outside the screen on an iPhone

version: v0.2.2, the web client on an iPhone

## What happens

When a Snallian edits a snall, the keyboard takes about a third of the screen. There is an empty space between the button Save and the
keyboard, and the upper part of the box is outside the screen, so the text cannot be seen in full. It is possible to drag down the part
above the keyboard, and then both the text and Save are visible.

## What should happen

- The whole box is visible above the keyboard from the start, without dragging.

## How to reproduce it

1. Open snallo on an iPhone.
2. Choose ⋮ on a snall of your own, and then Edit.

## Discussion

- Found by the founder on a real iPhone, 2027-01-01. It only happened the first time: when the same snall was edited again, there was no empty space.
  So it may depend on what comes first, that the keyboard opens or that Safari moves the page. Load the page again before each try.
- Not tried yet: the box for writing in a channel, such as /snallian/userid/me, with the keyboard open. Try it together with the correction.
- Probable cause, from reading the code and not tried: the box is in the middle of what is visible (`.notice`, with the height `--visible-height`), but
  Safari also moves the page up when the text box gets the focus. `followKeyboard` in `Main.scala` of the web client scrolls back when the visible part
  changes its size (`resize`), and not when it is moved afterwards (`scroll`, and `offsetTop` of `visualViewport`).
- Other boxes with a field have the same arrangement, such as the one for a mail address, and so may have the same problem.
- Chrome without a window has no keyboard, so a test there can only imitate it. The correction has to be tried on an iPhone.

## Decision

Fixed in v0.2.3, 2027-01-01. Boxes now follow `offsetTop` of `visualViewport`. Tried by the founder on a real iPhone: the whole box is visible when a snall is
edited, the field for writing in a channel is above the keyboard, and the page fills the screen when the keyboard is closed. In the settings the field for the mail
address had to be scrolled to on a small phone. From v0.2.4 it is moved into view when the keyboard opens.
