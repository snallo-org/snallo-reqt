# TESTS

System tests, and what they verify. First draft.

Tests of the server alone run automatically against a real server over the network, without the web client. They are in
[SnalloServerSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/SnalloServerSuite.scala),
with the same names as here. Tests of the web client run in a real web browser, in
[WebClientSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/WebClientSuite.scala),
[WebClientLayoutSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/WebClientLayoutSuite.scala) and
[WebClientLanguageSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/WebClientLanguageSuite.scala).

## Members and clients

* Test: sendAndReceive has
  * Spec: A message written on one phone is shown on the other phones without reloading.
* Test: comeBackLater has
  * Spec: A phone that was turned off while messages were written shows all of them when it is back.
* Test: linkWorksOnce has
  * Spec: An invitation link that has been used cannot be used by another device.
* Test: narrowAndWide has
  * Spec: The web client can be used on a phone, a tablet and a desktop computer, without scrolling sideways.
* Test: chooseLanguage has
  * Spec: The web client starts in the language of the web browser. When the user has chosen another it is still used after the page has been loaded again, and what the user was writing is not lost.
* Test: addOwnDevice has
  * Spec: A member adds one more device, and new messages are shown on both.
* Test: newPhone has
  * Spec: A member who has lost the only phone gets a link from an admin, and is the same member as before on the new phone.
* Test: strangerIsRefused has
  * Spec: A device without an accepted key can neither read nor write.

## Create, read, update and delete messages

* Test: createAndRead has
  * Spec: Messages that have been written can be read as the latest ones, and as the ones after or before a given message, in the order they were written.
* Test: sendAgainOnce has
  * Spec: A message that is sent again after an interruption is saved only once.
* Test: updateOwnMessage has
  * Spec: A member changes a message, and the others see the new text and that it has been changed.
  * Comment: Not possible in alpha.
* Test: deleteOwnMessage has
  * Spec: A member deletes a message, and the others see only that it has been deleted, also after a restart.
  * Comment: Not possible in alpha.
* Test: undoOwnDelete has
  * Spec: A member restores a deleted message before it is purged, and the others see it again in its old place.
  * Comment: Not possible in alpha.
* Test: purgedIsGone has
  * Spec: When the set number of days has passed, the text of a deleted message, or an earlier version of an edited one, is not in any file of the server and cannot be restored. Other messages are unchanged.
  * Comment: Not possible in alpha.
* Test: othersMessagesAreSafe has
  * Spec: An attempt to change or delete a message written by someone else is refused, and the message is unchanged.
  * Comment: Not possible in alpha.

## Other things in the tree

Ideas, not planned for a release.

* Test: shareTodoList has
  * Spec: A member adds an item to a to-do list and another member marks it as done. Both see the same list, also after a restart.
* Test: readBlog has
  * Spec: A member with the right to write publishes a post. Others can read and comment on it, but not change it.

## Configuration

* Test: wrongSetting has
  * Spec: With a misspelled setting or a value that is not allowed, the server does not start, and the error message names the setting.

## Robustness

* Test: oneErrorStopsNoOne has
  * Spec: A message that causes an unexpected error, or is broken or very deeply nested, at most disconnects the client that sent it. The others can go on writing and reading.
* Test: fullDisk has
  * Spec: When a message cannot be saved, nobody is shown the message, and the server stops and says why.
* Test: crashAndRestart has
  * Spec: After a crash in the middle of saving, the server starts again with everything that had been shown to anyone.

## Use of resources

* Test: resourceProfile has
  * Spec: While a family uses alpha for some days, the memory, processor time, disk space and network traffic of the server are measured at regular intervals, both when it is idle and when it is used. The result is compared with the targets, and shows whether memory grows over time.
  * Comment: A simple profile is enough. Only amounts are measured, never what anyone writes.

## What the tests verify

* Test: sendAndReceive verifies Feature: familyChannel
* Test: narrowAndWide verifies Feature: webClient
* Test: chooseLanguage verifies Feature: chooseLanguage
* Test: comeBackLater verifies Feature: savedHistory
* Test: linkWorksOnce verifies Feature: inviteLink
* Test: newPhone verifies Feature: addDevice
* Test: strangerIsRefused verifies
  * Feature: deviceKey
  * Quality: strangersKeptOut
* Test: createAndRead verifies
  * Feature: familyChannel
  * Feature: savedHistory
* Test: sendAgainOnce verifies Feature: familyChannel
* Test: addOwnDevice verifies Feature: addDevice
* Test: updateOwnMessage verifies Feature: editMessage
* Test: deleteOwnMessage verifies Feature: deleteMessage
* Test: undoOwnDelete verifies Feature: undoDelete
* Test: purgedIsGone verifies
  * Feature: purgeDeleted
  * Feature: configurePurge
* Test: wrongSetting verifies Feature: safeConfiguration
* Test: othersMessagesAreSafe verifies
  * Feature: editMessage
  * Feature: deleteMessage
* Test: shareTodoList verifies Feature: todoList
* Test: readBlog verifies Feature: blog
* Test: resourceProfile verifies Quality: smallFootprint
* Test: oneErrorStopsNoOne verifies
  * Quality: recoverWhenPossible
  * Quality: errorsAreReported
* Test: fullDisk verifies
  * Quality: savedMeansSaved
  * Quality: errorsAreReported
* Test: crashAndRestart verifies Quality: savedMeansSaved
