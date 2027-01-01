# What is behind a box scrolls when the user drags the box on an iPhone

version: v0.2.5, the web client on an iPhone

## What happens

The settings are open, and all of them fit on the screen. If the user tries to scroll anyway, the box stays where it is, but the snalls that can be seen
behind it are scrolled.

## What should happen

- What is behind a box stays where it is.
- A box that is higher than the screen can still be scrolled.

## How to reproduce it

1. Open snallo on an iPhone, in a channel with many snalls, and tap the gear.
2. Drag up or down in the settings.

## Discussion

- Found by the founder on a real iPhone, 2027-01-01. A small matter of looks: everything works.
- Probable cause: `overscroll-behavior: contain` on the box only helps when there is something to scroll in the box itself. Otherwise Safari scrolls what is behind.
- Correction, built for v0.2.6: the web browser is told not to scroll when one finger moves in a place where nothing can be scrolled (`Dialog.scala`).
  It is for all boxes. The test `scrollBehindBox` looks at the event, since Chrome does not scroll what is behind.
- Tried by the founder on an iPhone with v0.2.6, 2027-01-01: it works in the settings, and a high box (the list of places) can be scrolled.
