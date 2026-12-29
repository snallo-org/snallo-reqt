# FEATURES

Requirements at product level. First draft. [ROADMAP.md](ROADMAP.md) says which release a feature is planned for.

## Snalls

* Feature: familyChannel has
  * Spec: All Snallians can write snalls in one shared channel, and see new snalls from others without reloading.
* Feature: savedHistory has
  * Spec: A Snallian who has been away sees the snalls that were written in the meantime.
  * Why: Phones disconnect when the screen is turned off.
* Feature: scrollHistory has
  * Spec: A Snallian can scroll back to older snalls, and jump to a chosen date.
* Feature: editSnall has
  * Spec: Snallians can edit their own snalls, any number of times. Others see the latest version, and that the snall has been edited.
* Feature: earlierVersions has
  * Spec: Snallians can see all versions of their own snalls that have not been purged, and go back to one of them.
  * Comment: Nice to have.
* Feature: deleteSnall has
  * Spec: Snallians can delete their own snalls. Others then see only that a snall has been deleted.
* Feature: undoDelete has
  * Spec: Snallians can restore a snall they have deleted, until it is purged.
* Feature: purgeDeleted has
  * Spec: The text of a deleted snall, and each earlier version of an edited snall, is removed for good after a number of days, normally 30. What remains of a deleted snall is who wrote it and when.
  * Spec: Snallians are told before they delete how long the text is kept, and that it is gone from the backups within 90 days.
  * Why: Snallians can change their minds and an unkind snall can still be flagged, but what people delete is not kept forever.
  * Comment: Until then a snallorator can see a deleted snall or an earlier version only if it has been flagged. A flagged snall is kept until the matter is closed.
* Feature: flagSnall has
  * Spec: A Snallian can flag an unkind snall, and it is then shown to a snallorator.
  * Spec: The right to see flagged snalls does not give the right to see anything else in a channel.
* Feature: endToEndEncryption has
  * Spec: The server cannot read the content of snalls.

* Feature: familyChannel helps Goal: stayInTouch
* Feature: savedHistory helps Goal: stayInTouch
* Feature: scrollHistory helps Goal: stayInTouch
* Feature: undoDelete helps Goal: kindness
* Feature: earlierVersions helps Goal: kindness
* Feature: purgeDeleted helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: flagSnall helps Goal: kindness
* Feature: endToEndEncryption helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: familyChannel requires Feature: clientKey
* Feature: savedHistory requires Feature: familyChannel
* Feature: scrollHistory requires Feature: savedHistory
* Feature: undoDelete requires Feature: deleteSnall
* Feature: earlierVersions requires Feature: editSnall
* Feature: purgeDeleted requires
  * Feature: editSnall
  * Feature: deleteSnall
  * Feature: configurePurge

## Channels and roles

* Feature: channelOwner has
  * Spec: The Snallian who creates a channel is its owner. An invitation belongs to a channel, and is given by an owner or by someone whose role has the right to invite.
* Feature: channelKinds has
  * Spec: Each channel is either Open or Private. Only its members can see that a Private channel exists and read it. An Open channel can be found and read by everyone who has an account.
  * Why: Everyone who reads has accepted the end-user agreement, and it is harder for AI bots to train on what people write.
  * Comment: The same goes for blogs and other places in the tree. To be decided: who can write in an Open channel, and if a channel can change from Private to Open when members have written in it.
* Feature: namedRoles has
  * Spec: An owner can create roles for a channel, name them, and choose the rights of each role. A member has the rights of the roles that the member has been given.
  * Spec: A channel always has an owner, and the rights of an owner cannot be removed by changing a role.
  * Example: Rights can be to read, write, invite, see flagged snalls, remove members and change roles.

* Feature: channelOwner helps Goal: kindness
* Feature: channelKinds helps
  * Goal: stayInTouch
  * Goal: privacy
* Feature: namedRoles helps
  * Goal: kindness
  * Goal: privacy
* Feature: channelOwner requires Feature: inviteLink
* Feature: namedRoles requires
  * Feature: channelOwner
  * Feature: pathRoles
* Feature: privateChannels requires Feature: channelKinds

## Agreement and consequences

What the end-user agreement needs, together with features in other sections. The draft is at
[snallo.org](https://snallo.org/#agreement), and [ROADMAP](ROADMAP.md) lists all features it depends on.

* Feature: acceptAgreement has
  * Spec: A person reads the end-user agreement and accepts it before joining, and confirms being at least 13 years old or having the consent of a parent. snallo saves which version was accepted and when.
  * Spec: Snallians are shown a new version before it applies, and can leave if they do not accept it.
* Feature: announceToAll has
  * Spec: An admin can send an announcement to all Snallians, for example that the agreement will change or that something has happened to their data.
* Feature: exportOwnData has
  * Spec: Snallians can get a copy of everything they have written and of what snallo has saved about them, in a format that both people and programs can read.
* Feature: leaveSnallo has
  * Spec: Snallians can leave snallo and have their account deleted. What identifies them is purged after the same number of days as deleted snalls.
  * Comment: To be decided: if the snalls of someone who has left are deleted too, or stay without a name.
* Feature: warnSnallian has
  * Spec: A snallorator can give a warning to a Snallian who has been unkind. The Snallian is told why, and which snall it is about.
* Feature: banSnallian has
  * Spec: A Snallian who goes on being unkind can be banned from a channel, or from all of snallo. The Snallian is told why, and can still get a copy of their data.
  * Comment: To be decided: who may ban from all of snallo, for how long, and what it means for the inviter.
* Feature: askForReview has
  * Spec: A Snallian who has been warned or banned can ask for it to be looked at again, by someone other than the one who decided.
* Feature: withdrawClient has
  * Spec: Snallians can see their own clients, and withdraw the key of one that is lost, stolen or no longer used.

* Feature: acceptAgreement helps
  * Goal: kindness
  * Goal: trustedByUsers
* Feature: announceToAll helps Goal: trustedByUsers
* Feature: exportOwnData helps Goal: trustedByUsers
* Feature: leaveSnallo helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: warnSnallian helps Goal: kindness
* Feature: banSnallian helps Goal: kindness
* Feature: askForReview helps
  * Goal: kindness
  * Goal: trustedByUsers
* Feature: withdrawClient helps Goal: privacy
* Feature: warnSnallian requires Feature: flagSnall
* Feature: banSnallian requires Feature: warnSnallian
* Feature: askForReview requires Feature: warnSnallian
* Feature: leaveSnallo requires Feature: configurePurge
* Feature: withdrawClient requires Feature: clientKey

## Snallians and access

* Feature: inviteLink has
  * Spec: The first Snallian can create an invitation link for a named person. The link works once.
* Feature: inviteStatus has
  * Spec: An inviter can see which invitation links have been used and by whom, and can withdraw a link that has not been used.
* Feature: clientKey has
  * Spec: Each client has its own key, which is tied to a Snallian. There are no passwords.
* Feature: addClient has
  * Spec: A Snallian can create an invitation link for one more client of their own. An admin can do it for any Snallian, for example when the only client has been lost.
* Feature: channelTree has
  * Spec: Channels are arranged in a tree of folders, the Snallo Tree, and each channel has a path.
* Feature: todoList has
  * Spec: A place in the tree can be a shared to-do list, where Snallians add items and mark them as done.
  * Comment: An idea.
* Feature: blog has
  * Spec: A place in the tree can be a blog, where some Snallians write longer posts and others can read and comment.
  * Comment: An idea.
* Feature: pathRoles has
  * Spec: A Snallian has a role at a path. The role also applies further down, unless another role is given there.
* Feature: privateChannels has
  * Spec: The person who runs snallo has no role that gives access to the private channels of others.

* Feature: inviteLink helps
  * Goal: easyToJoin
  * Goal: kindness
* Feature: inviteStatus helps Goal: kindness
* Feature: clientKey helps Goal: privacy
* Feature: addClient helps Goal: stayInTouch
* Feature: channelTree helps Goal: stayInTouch
* Feature: todoList helps Goal: stayInTouch
* Feature: blog helps Goal: stayInTouch
* Feature: privateChannels helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: clientKey requires Feature: inviteLink
* Feature: addClient requires Feature: clientKey
* Feature: inviteStatus requires Feature: inviteLink
* Feature: todoList requires Feature: channelTree
* Feature: blog requires
  * Feature: channelTree
  * Feature: pathRoles
* Feature: pathRoles requires Feature: channelTree
* Feature: privateChannels requires Feature: pathRoles

## Clients

* Feature: webClient has
  * Spec: snallo can be used in a web browser on phones, tablets and desktop computers. One client adapts to narrow and wide screens.
* Feature: chooseLanguage has
  * Spec: snallo can be used in English and Swedish. It follows the language of the web browser until the user chooses another, and uses English if the language of the web browser is missing.
  * Spec: The user can choose language in the settings, also before joining, and can go back to following the web browser. The choice is kept by the client.
  * Why: People in a family may prefer different languages, and the web browser may be set to a language that its user did not choose.
* Feature: terminalClient has
  * Spec: snallo can be used in a terminal.

* Feature: webClient helps Goal: easyToJoin
* Feature: chooseLanguage helps Goal: easyToJoin
* Feature: chooseLanguage requires Feature: webClient

## Configuration

* Feature: configureServer has
  * Spec: An admin can set the web address of snallo, the network address and port it listens on, and the directory where data is stored.
  * Why: The same program can be used on a developer's computer and on any server.
* Feature: configurePurge has
  * Spec: An admin can set the number of days that deleted snalls and earlier versions are kept. It is 30 if nothing else is set.
* Feature: safeConfiguration has
  * Spec: Everything has a default value that suits a developer. If a setting is unknown or has a value that is not allowed, the server does not start, and says which setting is wrong.
  * Why: A misspelled setting should not pass unnoticed.

* Feature: configureServer helps Goal: easyToMaintain
* Feature: configurePurge helps Goal: trustedByUsers
* Feature: safeConfiguration helps Goal: easyToMaintain
* Feature: configurePurge requires Feature: safeConfiguration
