# ROADMAP

Features per future release. They are defined in [FEATURES.md](FEATURES.md). Finished releases are in [DONE.md](DONE.md).

Snalls are not end-to-end encrypted in any of these releases: whoever runs the server can read them. Testers must be told.

The order was decided by the founder on 2027-01-01. It may change.

* Release: v021 has
  * Gist: v0.2.1: corrections.
  * Comment: Built 2027-01-01, but not in use yet. The bug emptyUserid in bug/closed, the text at the top of the channel for notes (Feature: meChannel), and a link to https://snallo.org/#gdpr from the page for joining (Quality: personalDataExplained).

* Release: v030 has
  * Gist: v0.3: what is deleted is purged, and it is easier to join.
  * Comment: purgeDeleted has to be in use on 2027-01-30, together with backups that are kept for a shorter time (Quality: backupsExpire).
  * Feature: purgeDeleted
  * Feature: configurePurge
  * Feature: simpleJoin
  * Feature: confirmAge
  * Feature: avoidDoubleAccounts
  * Feature: warnInsideApp
  * Feature: changeUserId
  * Feature: configureUserIdChange

* Release: v040 has
  * Gist: v0.4: a menu with room for more, and safe ways back in.
  * Feature: mainMenu
  * Feature: goToField
  * Feature: showOwnId
  * Feature: homeScreenHelp
  * Feature: greetNewSnallian
  * Feature: recoveryCode
  * Feature: remindWayBack
  * Feature: adminLinkSeen
  * Feature: logOut

* Release: v050 has
  * Gist: v0.5: more ways to answer each other.
  * Feature: replySnall
  * Feature: reactions
  * Feature: tagSnallian
  * Feature: notifyWhenClosed

* Release: v060 has
  * Gist: v0.6: one person can be more than one Snallian.
  * Comment: Should be ready before students start to use snallo.
  * Feature: switchUser

* Release: beta has
  * Gist: Control over who can do what, and the rest of what was planned for beta. Tentative.
  * Feature: jumpToDate
  * Feature: undoDelete
  * Feature: inviteStatus
  * Feature: markUnread
  * Feature: channelKinds
  * Feature: namedRoles
  * Feature: pathRoles
  * Feature: privateChannels

* Release: v020 precedes Release: v021
* Release: v021 precedes Release: v030
* Release: v030 precedes Release: v040
* Release: v040 precedes Release: v050
* Release: v050 precedes Release: v060
* Release: v060 precedes Release: beta

## Needed before the end-user agreement can apply

The agreement is a draft, see [snallo.org](https://snallo.org/#agreement). It promises more than snallo can do today. Of what
is planned, it depends on deleteSnall, purgeDeleted, configurePurge, privateChannels and namedRoles. These are not planned for a release yet:

* Feature: acceptAgreement
* Feature: announceToAll
* Feature: exportOwnData
* Feature: leaveSnallo
* Feature: flagSnall
* Feature: warnSnallian
* Feature: banSnallian
* Feature: askForReview
* Feature: withdrawClient

It also depends on these qualities, see [QUALITY.md](QUALITY.md): noAds, dataOnlyForSnallo, accountNeededToRead, littleIsSaved, backupsExpire, personalDataExplained and behaviourNotPeople.

## Not planned for a release yet

* Feature: earlierVersions
* Feature: todoList
* Feature: blog
* Feature: terminalClient
* Feature: endToEndEncryption
