# Text in all languages, and emojis

type: design

## Proposal

Text is UTF-8 everywhere (`Design: utf8Everywhere`). That is not enough for text to look and behave the same on Windows,
macOS, Linux and phones. Investigate and decide:

1. **The same letter in two ways.** The letter `å` can be one character, or `a` followed by a ring. They look the same but
   are not equal, which breaks searching and comparing. Proposed: the server converts all text to the form NFC.
2. **Languages.** Chinese, Arabic and other writing systems should work in messages. Is anything needed in the clients, such
   as fonts, or support for text from right to left?
3. **Length.** The limit for a message counts UTF-16 units, so one emoji can count as 2 or many more. Is that good enough?
4. **Invisible and misleading characters.** Some characters are invisible or change the direction of text, and some letters
   from different alphabets look the same. They can be used to pretend to be someone else. Proposed: stricter rules
   for names than for messages.
5. **File names.** They differ between platforms. Proposed: the server uses only its own identifiers in file names,
   never text from Snallians. (Built: a channel is stored in a file named after its identifier.)
6. **Emojis.** Idea: snallo has its own approved emojis, written as names between colons, for example `:snallo:`, to limit
   the work with emojis. To decide: what happens with the ordinary emojis that people type on their phones?
   They are ordinary characters in Unicode. Letting them through takes no work, while stopping them requires a list that is
   kept up to date.
7. **Line breaks.** Windows and other systems write them differently. Proposed: always `\n`.

## Why

Snallians should be able to write their names and their language, and trust that others see the same thing.
Helps `Goal: stayInTouch` and `Goal: easyToJoin`.

## Discussion
