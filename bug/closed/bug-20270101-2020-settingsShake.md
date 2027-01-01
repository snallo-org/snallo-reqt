# The settings shake when the user drags them on an iPhone

version: v0.2.4, the web client on an iPhone

## What happens

All of the settings fit on the screen. If the user tries to scroll anyway, the box moves quickly up and down a few pixels, as if the screen was shaking.

## What should happen

- The box stays where it is, or moves smoothly as other pages do on an iPhone.

## How to reproduce it

1. Open snallo on an iPhone, and tap the gear.
2. Drag up or down in the settings.

## Discussion

- Found by the founder on a real iPhone, 2027-01-01. A small matter of looks: everything works.
- Probable cause, from reading the code: since v0.2.3 (see bug-20270101-1937-editAboveKeyboard.md) a box follows `offsetTop` of `visualViewport`, and the page is scrolled
  back to the top each time it changes. That is needed when the keyboard is open. But Safari also changes `offsetTop` when a page is dragged past its end,
  and moves the page back by itself, so then both of them move it at the same time.
- Correction, built for v0.2.5: the box only follows when the focus is in a field where the user writes. The test `settingsShake` imitates it in Chrome.
- It has to be tried on an iPhone: drag in the settings, and also edit a snall, write in a channel and write a mail address, which should work as in v0.2.4.
- Tried by the founder on an iPhone with v0.2.5, 2027-01-01: the box does not shake any more. Editing a snall and writing in a channel work as before. Writing a mail address is not tried, but it uses the same code.
- What is behind the box could still be scrolled, see bug-20270101-2125-scrollBehindBox.md.
