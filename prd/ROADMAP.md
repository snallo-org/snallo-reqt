# ROADMAP

Features per future release. They are defined in [FEATURES.md](FEATURES.md).

Snalls are not end-to-end encrypted in alpha or beta: whoever runs the server can read them. Testers must be told.

* Release: alpha has
  * Gist: A family can chat in one channel from their phones.
  * Feature: familyChannel
  * Feature: savedHistory
  * Feature: inviteLink
  * Feature: clientKey
  * Feature: addClient
  * Feature: webClient
  * Feature: chooseLanguage
  * Feature: configureServer
  * Feature: safeConfiguration

* Release: beta has
  * Gist: Several channels, with control over who can do what. Tentative.
  * Comment: Built first: userId, channelTree, channelOwner, renameChannel, meChannel, helpChannel, choosePlace, unreadSnalls, inviteGroup, topBranch, mailAddress, wayBack, pasteLink, directMessage, editSnall, deleteSnall, copySnall and newVersion. After that channelKinds, and then roles.
  * Feature: userId
  * Feature: scrollHistory
  * Feature: editSnall
  * Feature: deleteSnall
  * Feature: copySnall
  * Feature: undoDelete
  * Feature: purgeDeleted
  * Feature: configurePurge
  * Feature: inviteGroup
  * Feature: inviteStatus
  * Feature: mailAddress
  * Feature: wayBack
  * Feature: pasteLink
  * Feature: newVersion
  * Feature: channelTree
  * Feature: topBranch
  * Feature: channelOwner
  * Feature: renameChannel
  * Feature: meChannel
  * Feature: helpChannel
  * Feature: choosePlace
  * Feature: unreadSnalls
  * Feature: markUnread
  * Feature: directMessage
  * Feature: channelKinds
  * Feature: namedRoles
  * Feature: pathRoles
  * Feature: privateChannels

* Release: alpha precedes Release: beta

## Needed before the end-user agreement can apply

The agreement is a draft, see [snallo.org](https://snallo.org/#agreement). It promises more than snallo can do today. In beta it
depends on deleteSnall, purgeDeleted, configurePurge, privateChannels and namedRoles. These are not planned for a release yet:

* Feature: acceptAgreement
* Feature: announceToAll
* Feature: exportOwnData
* Feature: leaveSnallo
* Feature: flagSnall
* Feature: warnSnallian
* Feature: banSnallian
* Feature: askForReview
* Feature: withdrawClient

It also depends on these qualities, see [QUALITY.md](QUALITY.md): noAdsNoTracking, accountNeededToRead, littleIsSaved and backupsExpire.

## Not planned for a release yet

* Feature: earlierVersions
* Feature: notifyWhenClosed
* Feature: todoList
* Feature: blog
* Feature: terminalClient
* Feature: endToEndEncryption
