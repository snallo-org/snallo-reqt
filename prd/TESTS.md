# TESTS

System tests, and what they verify. First draft.

Most of the tests run automatically, and their names in the code usually start with the name of the test here, or of the feature or quality that they verify.
Tests of the server alone run against a real server over the network, without the web client. They are in
[SnalloServerSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/SnalloServerSuite.scala).
The rules of the server are tested without a network, in
[CoreSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/CoreSuite.scala). Tests of the web client run in a real web browser, in
[WebClientSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/WebClientSuite.scala),
[WebClientLayoutSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/WebClientLayoutSuite.scala) and
[WebClientLanguageSuite](https://github.com/snallo-org/snallo/blob/main/server/src/test/scala/snallo/server/WebClientLanguageSuite.scala).

## Snallians and clients

* Test: sendAndReceive has
  * Spec: A snall written on one phone is shown on the other phones without reloading.
* Test: comeBackLater has
  * Spec: A phone that was turned off while snalls were written shows all of them when it is back.
* Test: linkWorksOnce has
  * Spec: An invitation link that has been used cannot be used by another client.
* Test: narrowAndWide has
  * Spec: The web client can be used on a phone, a tablet and a desktop computer, without scrolling sideways.
* Test: commonThingsNear has
  * Spec: On a small phone, each of the common things can be reached from a channel with at most two taps, and without scrolling.
  * Comment: Not built yet.
* Test: chooseLanguage has
  * Spec: The web client starts in the language of the web browser. When the user has chosen another it is still used after the page has been loaded again, and what the user was writing is not lost.
* Test: clock24Hours has
  * Spec: In a web browser set to American English, times are shown with 24 hours, both in English and in Swedish.
* Test: addOwnClient has
  * Spec: A Snallian adds one more client, and new snalls are shown on both.
* Test: newPhone has
  * Spec: A Snallian who has lost the only phone gets a link from the person who runs the server, and is the same Snallian as before on the new phone.
* Test: mailAddress has
  * Spec: A Snallian confirms a mail address with a code. A wrong or old code does not work, and nobody else is told the address. An address that is removed is gone from the disk.
* Test: wayBack has
  * Spec: A Snallian who has lost all clients gets a link by mail, and is the same Snallian as before. The link works once, for an hour, and not after the address has been removed. The other clients are told.
* Test: pasteLink has
  * Spec: A link that was opened in one web browser is copied there without being used, and pasted in another, where the person joins. Text without a link is refused, with an explanation.
* Test: tooManyConnections has
  * Spec: One network address cannot use up the connections of the server, and others are not affected.
* Test: tooManyAttempts has
  * Spec: Someone who guesses has to wait after a number of failed attempts, and others are not affected.
* Test: mailLimits has
  * Spec: Nobody can use snallo to send many mails to someone else, or find out if an address is known.
* Test: chooseUserId has
  * Spec: A new person writes a name and gets a suggestion. When the userid is taken, the next free number is suggested. Two people never get the same one. The person can also empty the field and write another userid.
* Test: noteToSelf has
  * Spec: A new Snallian writes a snall in /snallian/userid/me and it is still there after a restart. Nobody else can read it or be invited to it. What the channel is for is written at the top, also when there are snalls in it.
* Test: personalDataExplained has
  * Spec: The page for joining has a link to what snallo does with personal data, in the language that is shown. It opens in a new tab, so that what has been written is not lost.
* Test: inviteToChannel has
  * Spec: An owner creates a channel and invites a new person and someone who already is a Snallian. Both can read and write in it, and see each other.
* Test: othersCannotSee has
  * Spec: Someone who is not a member of a channel gets the same answer as if it did not exist, and is never sent anything from it.
* Test: askForHelp has
  * Spec: What someone writes in /snallo/help is shown to all Snallians, with the name of the writer.
* Test: openByPath has
  * Spec: The path of a leaf works as an address in the web browser, also after the page has been loaded again, and going back shows the leaf before.
* Test: unreadElsewhere has
  * Spec: Someone who looks at one channel gets a dot when there is something new in another, and it goes away when it has been read, also on another client of the same Snallian.
* Test: newVersion has
  * Spec: The server gets a new version while two people use snallo. The clients load themselves again, only once, and what is being written is still there. A client with an open dialog waits until it is closed.
* Test: friendsJoin has
  * Spec: Someone who has been given a top branch creates a channel there and a link for a group. A new person and a Snallian join with the same link. When the link is closed or full nobody more gets in, and those who have joined stay.
* Test: renameChannel has
  * Spec: An owner changes the name of a channel. The members stay in it and see who changed the name, and the old path still leads there. Nobody else can change the name.
* Test: directMessage has
  * Spec: A Snallian asks two others about direct messages. The one who says yes gets a channel with the one who asked, which nobody else can see. The other says no, and the one who asked cannot see that. Either of the two in the channel can close it, and both can still read it.
* Test: strangerIsRefused has
  * Spec: A client without an accepted key can neither read nor write.

## Create, read, update and delete snalls

* Test: createAndRead has
  * Spec: Snalls that have been written can be read as the latest ones, and as the ones after or before a given snall, in the order they were written.
* Test: sendAgainOnce has
  * Spec: A snall that is sent again after an interruption is saved only once.
* Test: offlineMode has
  * Spec: When the server stops, a Snallian sees in red that the client is not connected, and the text does not change while the client tries again. Two snalls are written and shown as not sent yet. When the server is back they are sent in order, and nothing is red.
  * Spec: When the web browser tells that the network is gone, the client notices at once, but nothing is red if the connection is soon back.
* Test: openOffline has
  * Spec: While the server is stopped, a Snallian opens snallo again, goes to a channel and writes a snall, which is shown as not sent yet, also after the page is loaded again. The client says that earlier snalls and members are shown when it is connected. When the server is back the snall is sent, and everything is shown.
  * Spec: The client keeps nothing of what others have written, and not their names.
  * Spec: A client that is going to load itself again for a new version waits while the server is stopped.
* Test: notifyNewSnall has
  * Spec: A Snallian turns on notifications in the settings, and is told if the web browser does not allow it. When another Snallian has written a snall that is not read within a few seconds, one notification is sent to each client that wants it. It does not say who, what or where. When it is turned off, nothing more is sent.
  * Spec: Nobody is notified about their own snalls, or about what has been read on another client or has been deleted.
  * Spec: What is sent to the company behind the web browser is encrypted as in the standard, is always the same, and only goes to addresses at the known companies.
* Test: updateOwnSnall has
  * Spec: A Snallian changes a snall, and the others see the new text and that it has been changed.
* Test: deleteOwnSnall has
  * Spec: A Snallian deletes a snall, and the others see only that it has been deleted, also after a restart.
* Test: undoOwnDelete has
  * Spec: A Snallian restores a deleted snall before it is purged, and the others see it again in its old place.
  * Comment: Not built yet.
* Test: purgedIsGone has
  * Spec: When the set number of days has passed, the text of a deleted snall, or an earlier version of an edited one, is not in any file of the server and cannot be restored. Other snalls are unchanged.
  * Comment: Not built yet.
* Test: othersSnallsAreSafe has
  * Spec: An attempt to change or delete a snall written by someone else is refused, and the snall is unchanged.

## Other things in the tree

Ideas, not planned for a release.

* Test: shareTodoList has
  * Spec: A Snallian adds an item to a to-do list and another Snallian marks it as done. Both see the same list, also after a restart.
* Test: readBlog has
  * Spec: A Snallian with the right to write publishes a post. Others can read and comment on it, but not change it.

## Configuration

* Test: wrongSetting has
  * Spec: With a misspelled setting or a value that is not allowed, the server does not start, and the error message names the setting.

## Robustness

* Test: oneErrorStopsNoOne has
  * Spec: A message that causes an unexpected error, or is broken or very deeply nested, at most disconnects the client that sent it. The others can go on writing and reading.
* Test: fullDisk has
  * Spec: When a snall cannot be saved, nobody is shown the snall, and the server stops and says why.
* Test: crashAndRestart has
  * Spec: After a crash in the middle of saving, the server starts again with everything that had been shown to anyone.

## Use of resources

* Test: resourceProfile has
  * Spec: While a family uses alpha for some days, the memory, processor time, disk space and network traffic of the server are measured at regular intervals, both when it is idle and when it is used. The result is compared with the targets, and shows whether memory grows over time.
  * Comment: A simple profile is enough. Only amounts are measured, never what anyone writes.

## What the tests verify

* Test: sendAndReceive verifies Feature: familyChannel
* Test: narrowAndWide verifies Feature: webClient
* Test: commonThingsNear verifies Quality: commonThingsNear
* Test: chooseLanguage verifies Feature: chooseLanguage
* Test: clock24Hours verifies Feature: clock24Hours
* Test: comeBackLater verifies Feature: savedHistory
* Test: linkWorksOnce verifies Feature: inviteLink
* Test: newPhone verifies Feature: addClient
* Test: mailAddress verifies Feature: mailAddress
* Test: wayBack verifies
  * Feature: wayBack
  * Feature: addClient
* Test: pasteLink verifies Feature: pasteLink
* Test: tooManyConnections verifies Quality: limitsAgainstMisuse
* Test: tooManyAttempts verifies Quality: limitsAgainstMisuse
* Test: mailLimits verifies
  * Quality: limitsAgainstMisuse
  * Feature: mailAddress
  * Feature: wayBack
* Test: chooseUserId verifies Feature: userId
* Test: noteToSelf verifies Feature: meChannel
* Test: personalDataExplained verifies Quality: personalDataExplained
* Test: inviteToChannel verifies
  * Feature: channelOwner
  * Feature: inviteLink
* Test: othersCannotSee verifies
  * Feature: channelTree
  * Goal: privacy
* Test: askForHelp verifies Feature: helpChannel
* Test: openByPath verifies Feature: choosePlace
* Test: unreadElsewhere verifies Feature: unreadSnalls
* Test: newVersion verifies Feature: newVersion
* Test: friendsJoin verifies
  * Feature: inviteGroup
  * Feature: topBranch
* Test: renameChannel verifies Feature: renameChannel
* Test: directMessage verifies Feature: directMessage
* Test: strangerIsRefused verifies
  * Feature: clientKey
  * Quality: strangersKeptOut
* Test: createAndRead verifies
  * Feature: familyChannel
  * Feature: savedHistory
  * Feature: scrollHistory
* Test: sendAgainOnce verifies Feature: familyChannel
* Test: offlineMode verifies Feature: offlineMode
* Test: openOffline verifies
  * Feature: openOffline
  * Feature: newVersion
* Test: notifyNewSnall verifies
  * Feature: notifyNewSnall
  * Quality: dataOnlyForSnallo
* Test: addOwnClient verifies Feature: addClient
* Test: updateOwnSnall verifies
  * Feature: editSnall
  * Feature: copySnall
* Test: deleteOwnSnall verifies Feature: deleteSnall
* Test: undoOwnDelete verifies Feature: undoDelete
* Test: purgedIsGone verifies
  * Feature: purgeDeleted
  * Feature: configurePurge
* Test: wrongSetting verifies Feature: safeConfiguration
* Test: othersSnallsAreSafe verifies
  * Feature: editSnall
  * Feature: deleteSnall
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
