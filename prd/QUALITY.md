# QUALITY

How well snallo does what it does: security, performance and other qualities. First draft.

A quality often concerns several features, so the qualities are gathered here and point to the features they are about.
[FEATURES](FEATURES.md) says what snallo does, and [DESIGN](DESIGN.md) says how a quality is reached.

## Security

* Quality: strangersKeptOut has
  * Spec: Only a client with an accepted key can read or write anything.
* Quality: serverLeakGivesNoLogin has
  * Spec: Someone who gets hold of everything that is stored on the server still cannot sign in as a Snallian, or join with an invitation for one person that has not been used. A link for a group can be used until it is full, closed or 7 days old.
* Quality: copiedLoginIsUseless has
  * Spec: Someone who has copied an earlier sign-in cannot use it to sign in again.

* Quality: limitsAgainstMisuse has
  * Spec: There are limits for how much one Snallian, one network address or a stranger can use, so that nobody can fill the server, guess their way in, or use snallo to send many mails to someone else. Ordinary use never comes near them.
  * Comment: The limits are listed under "Limits" in [PROTOCOL.md](https://github.com/snallo-org/snallo/blob/main/PROTOCOL.md#limits), such as 4000 characters in a snall, 100 channels for each owner and 30 failed attempts in a minute from one address.

* Quality: strangersKeptOut relatesTo
  * Feature: clientKey
  * Feature: familyChannel
  * Feature: savedHistory
* Quality: serverLeakGivesNoLogin relatesTo
  * Feature: clientKey
  * Feature: inviteLink
* Quality: copiedLoginIsUseless relatesTo Feature: clientKey
* Quality: limitsAgainstMisuse relatesTo
  * Feature: familyChannel
  * Feature: channelOwner
  * Feature: mailAddress
  * Feature: wayBack
* Quality: limitsAgainstMisuse helps
  * Goal: kindness
  * Goal: easyToMaintain
* Quality: strangersKeptOut helps Goal: privacy
* Quality: serverLeakGivesNoLogin helps Goal: privacy
* Quality: copiedLoginIsUseless helps Goal: privacy

## Privacy

* Quality: noAds has
  * Spec: snallo never shows advertisements.
* Quality: dataOnlyForSnallo has
  * Spec: What snallo knows about Snallians is only used for running snallo and for keeping it kind, and not for advertisements or for making profiles of people.
  * Spec: Neither the server nor the clients send anything about Snallians to anyone else, with two exceptions, apart from the companies that store the data of snallo, see Quality: personalDataExplained. The first is the mail provider. When snallo sends a mail with a code or a link, the provider gets the mail address and the userid. It only happens to those who have chosen to write a mail address. The second is the company behind the web browser, for those who have chosen to get notifications, see Feature: notifyNewSnall. It can see that a web browser gets something from snallo and when. What is sent is encrypted, and always the same: that there is something new.
* Quality: accountNeededToRead has
  * Spec: Nothing that Snallians have written can be read without an account, also when it is in an Open channel or a blog.
  * Why: It is harder for AI bots to train on what people write. It cannot be promised that nobody copies it.
* Quality: littleIsSaved has
  * Spec: snallo saves only what it needs to work. For each thing that is saved about a Snallian, it is written down why and for how long.
* Quality: personalDataExplained has
  * Spec: What snallo does with personal data is explained in a few short points that anyone can understand. Each point can be opened to show the details.
  * Spec: It says who is responsible and how to reach them, what is saved and why, on what legal ground, for how long, who else handles it, what rights one has, and that one can complain to IMY.
  * Spec: The companies that handle data for snallo are named as plain information, without advertising them, and it says that they can change.
  * Spec: It can be read before joining, in all the languages of the web client.
  * Example: https://snallo.org/#gdpr
  * Comment: It has to be changed when something new is saved, or when another company handles the data. From v0.2.1 the page for joining has a link to it.
  * Why: GDPR says what people have to be told, and that it has to be easy to understand. A long text is not read.
* Quality: backupsExpire has
  * Spec: What a Snallian has deleted is gone from all backups within 90 days after it was deleted.
  * Why: The end-user agreement promises it.
  * Comment: Since a deleted snall is kept for 30 days before it is purged, no copy of a backup may be older than 60 days. If the 30 days are changed, this has to change too.

* Quality: noAds helps Goal: trustedByUsers
* Quality: dataOnlyForSnallo helps
  * Goal: privacy
  * Goal: trustedByUsers
* Quality: accountNeededToRead helps
  * Goal: privacy
  * Goal: trustedByUsers
* Quality: accountNeededToRead relatesTo Feature: channelKinds
* Quality: littleIsSaved helps
  * Goal: privacy
  * Goal: lawfulPersonalData
* Quality: personalDataExplained helps
  * Goal: lawfulPersonalData
  * Goal: trustedByUsers
* Quality: backupsExpire helps
  * Goal: privacy
  * Goal: lawfulPersonalData
  * Goal: trustedByUsers
* Quality: backupsExpire relatesTo
  * Feature: purgeDeleted
  * Feature: leaveSnallo

## Kindness

* Quality: behaviourNotPeople has
  * Spec: Flags, warnings and bans are about something that someone has written or done, and say what it was. snallo never calls a person kind or unkind, and has no score, label or list that sorts people.
  * Why: Everyone can behave both kindly and unkindly, and can change. Someone who is called unkind has less reason to try.
  * Comment: To be decided: how long a warning is remembered. See req-20270101-1534-kindnessOrPrivacy.md in req/open.

* Quality: behaviourNotPeople helps
  * Goal: kindness
  * Goal: trustedByUsers
* Quality: behaviourNotPeople relatesTo
  * Feature: flagSnall
  * Feature: warnSnallian
  * Feature: banSnallian

## Usability

* Quality: commonThingsNear has
  * Spec: What Snallians do often is reached with few taps from a channel, and without scrolling on a small phone.
  * Why: Testers said that there were many buttons, and that they had to scroll on a phone to add a client or invite someone.
  * Example: Change channel, see the members, invite someone, add a client.
  * Target: tapsFromChannel has
    * Max: 2
    * Comment: Taps until the right page is open, on a screen of 360 x 640 pixels.
* Quality: oneThingAtATime has
  * Spec: Each page, menu or dialog is about one thing, and has at most one main button.

* Quality: commonThingsNear helps Goal: easyToUse
* Quality: oneThingAtATime helps
  * Goal: easyToUse
  * Goal: easyToJoin
* Quality: commonThingsNear relatesTo
  * Feature: mainMenu
  * Feature: goToField
  * Feature: channelOwner
  * Feature: addClient

## Performance

The numbers are proposals, to be adjusted when there is something to measure.

* Quality: quickDelivery has
  * Spec: The time from when a Snallian sends a snall until it is shown to the other members of the channel who are connected.
  * Target: deliverySeconds has
    * Max: 1
    * Comment: Seconds, for 95 of 100 snalls on an ordinary mobile network.
* Quality: quickStart has
  * Spec: The time from when a Snallian opens snallo until the latest snalls are shown.
  * Target: startSeconds has
    * Max: 3
    * Comment: Seconds, for 95 of 100 times on an ordinary mobile network.

* Quality: quickDelivery relatesTo Feature: familyChannel
* Quality: quickStart relatesTo
  * Feature: webClient
  * Feature: savedHistory
* Quality: quickDelivery helps Goal: stayInTouch
* Quality: quickStart helps Goal: stayInTouch

## Robustness

* Quality: recoverWhenPossible has
  * Spec: An unexpected error in the server affects only the client that caused it. The server goes on for all others.
* Quality: savedMeansSaved has
  * Spec: A snall that has been shown to anyone is still there after a crash and a restart. If the server cannot save, it stops instead of going on.
  * Why: Otherwise Snallians could see snalls that are gone later.
* Quality: errorsAreReported has
  * Spec: Every unexpected error is written to the log with what went wrong and where in the code, but without anything that a Snallian has written.

* Quality: recoverWhenPossible helps Goal: stayInTouch
* Quality: savedMeansSaved helps
  * Goal: stayInTouch
  * Goal: trustedByUsers
* Quality: savedMeansSaved relatesTo Feature: savedHistory
* Quality: errorsAreReported helps
  * Goal: easyToMaintain
  * Goal: privacy

## Use of resources

* Quality: smallFootprint has
  * Spec: The server uses little memory, processor time, disk and network traffic, so that a small shared machine is enough.
  * Why: It saves money for a non-profit, and it saves energy and hardware for the sake of the planet.
  * Target: serverMemory has
    * Max: 150
    * Comment: Megabytes of resident memory with a family connected. A proposal: a server without clients used 80 to 150, depending on JVM settings, when measured on a developer's computer on 2026-12-23.

* Quality: smallFootprint relatesTo Design: nativeImage
