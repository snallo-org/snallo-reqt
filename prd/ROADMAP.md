# ROADMAP

Features per future release. They are defined in [FEATURES.md](FEATURES.md). Finished releases are in [DONE.md](DONE.md).

Snalls are not end-to-end encrypted in any of these releases: whoever runs the server can read them. Testers must be told.

The order was decided by the founder on 2027-01-01, and changed on 2027-01-02. It may change again.

* Release: notifications has
  * Gist: The next v0.3: nobody has to look at snallo all the time to see if there is something new.
  * Comment: Moved from v0.6 to as early as possible by the founder on 2027-01-02, since people otherwise miss snalls.
  * Comment: In this order. openOffline came first, since notifications need the same service worker, and is in use since v0.3.4. notifyNewSnall is in use since v0.3.5.
  * Feature: notifyOnIPhone

* Release: v031 has
  * Gist: The rest of v0.3: it is easier to join, and to get in again.
  * Comment: changeUserId, configureUserIdChange and changeName were planned for this release, but are in use since v0.3.0.
  * Comment: purgeDeleted was planned for this release, but is in use since v0.2.5. Backups that are kept for a shorter time (Quality: backupsExpire) are not ready. What was deleted first, on 2026-12-31, has to be gone from them on 2027-03-31.
  * Comment: remindWayBack was planned for v0.5. The founder decided on 2027-01-02 that it comes directly after the notifications, first only for the mail address.
  * Feature: remindWayBack
  * Feature: simpleJoin
  * Feature: confirmAge
  * Feature: avoidDoubleAccounts
  * Feature: warnInsideApp
  * Feature: shortCode

* Release: v040 has
  * Gist: v0.4: a tree that works like files and directories, and a menu with room for more.
  * Comment: Divided by the founder on 2027-01-02. What was planned for v0.4 about ways back in is now v0.5, and the releases after that have got the next number.
  * Feature: branchesAndLeaves
  * Feature: branchMembers
  * Feature: newLeaf
  * Feature: showContent
  * Feature: goToField
  * Feature: mainMenu
  * Feature: showOwnId
  * Feature: homeScreenHelp
  * Feature: greetNewSnallian

* Release: v050 has
  * Gist: v0.5: safe ways back in.
  * Feature: recoveryCode
  * Feature: configureRecoveryCode
  * Feature: severalMailAddresses
  * Feature: adminLinkSeen
  * Feature: logOut

* Release: v060 has
  * Gist: v0.6: more ways to answer each other.
  * Feature: replySnall
  * Feature: reactions
  * Feature: poll
  * Feature: tagSnallian

* Release: v070 has
  * Gist: v0.7: one person can be more than one Snallian.
  * Comment: It would be good to have before students start to use snallo, but it can come later. The founder decided that on 2027-01-02. The order can be changed on the way if needed.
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

* Release: v030 precedes Release: notifications
* Release: notifications precedes Release: v031
* Release: v031 precedes Release: v040
* Release: v040 precedes Release: v050
* Release: v050 precedes Release: v060
* Release: v060 precedes Release: v070
* Release: v070 precedes Release: beta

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

* Feature: chooseClock
* Feature: earlierVersions
* Feature: todoList
* Feature: blog
* Feature: terminalClient
* Feature: endToEndEncryption
