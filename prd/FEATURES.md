# FEATURES

Requirements at product level. First draft. [ROADMAP.md](ROADMAP.md) says which release a feature is planned for.

## Messages

* Feature: familyChannel has
  * Spec: All members can write messages in one shared channel, and see new messages from others without reloading.
* Feature: savedHistory has
  * Spec: A member who has been away sees the messages that were written in the meantime.
  * Why: Phones disconnect when the screen is turned off.
* Feature: scrollHistory has
  * Spec: A member can scroll back to older messages, and jump to a chosen date.
* Feature: editMessage has
  * Spec: Members can edit their own messages, any number of times. Others see the latest version, and that the message has been edited.
* Feature: earlierVersions has
  * Spec: Members can see all versions of their own messages that have not been purged, and go back to one of them.
  * Comment: Nice to have.
* Feature: deleteMessage has
  * Spec: Members can delete their own messages. Others then see only that a message has been deleted.
* Feature: undoDelete has
  * Spec: Members can restore a message they have deleted, until it is purged.
* Feature: purgeDeleted has
  * Spec: The text of a deleted message, and each earlier version of an edited message, is removed for good after a number of days, normally 30. What remains of a deleted message is who wrote it and when.
  * Spec: Members are told before they delete how long the text is kept, and that backups may keep it somewhat longer.
  * Why: Members can change their minds and an unkind message can still be reported, but what people delete is not kept forever.
  * Comment: Until then a moderator can see a deleted message or an earlier version only if it has been reported. A reported message is kept until the matter is closed.
* Feature: reportMessage has
  * Spec: A member can report an unkind message to a moderator.
* Feature: endToEndEncryption has
  * Spec: The server cannot read the content of messages.

* Feature: familyChannel helps Goal: stayInTouch
* Feature: savedHistory helps Goal: stayInTouch
* Feature: scrollHistory helps Goal: stayInTouch
* Feature: undoDelete helps Goal: kindness
* Feature: earlierVersions helps Goal: kindness
* Feature: purgeDeleted helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: reportMessage helps Goal: kindness
* Feature: endToEndEncryption helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: familyChannel requires Feature: deviceKey
* Feature: savedHistory requires Feature: familyChannel
* Feature: scrollHistory requires Feature: savedHistory
* Feature: undoDelete requires Feature: deleteMessage
* Feature: earlierVersions requires Feature: editMessage
* Feature: purgeDeleted requires
  * Feature: editMessage
  * Feature: deleteMessage
  * Feature: configurePurge

## Members and access

* Feature: inviteLink has
  * Spec: The first member can create an invitation link for a named person. The link works once.
* Feature: inviteStatus has
  * Spec: An inviter can see which invitation links have been used and by whom, and can withdraw a link that has not been used.
* Feature: deviceKey has
  * Spec: Each device has its own key, which is tied to a member. There are no passwords.
* Feature: addDevice has
  * Spec: A member can create an invitation link for one more device of their own. An admin can do it for any member, for example when the only device has been lost.
* Feature: channelTree has
  * Spec: Channels are arranged in a tree of folders, the Snallo Tree, and each channel has a path.
* Feature: todoList has
  * Spec: A place in the tree can be a shared to-do list, where members add items and mark them as done.
  * Comment: An idea.
* Feature: blog has
  * Spec: A place in the tree can be a blog, where some members write longer posts and others can read and comment.
  * Comment: An idea.
* Feature: pathRoles has
  * Spec: A member has a role at a path. The role also applies further down, unless another role is given there.
* Feature: privateChannels has
  * Spec: The person who runs snallo has no role that gives access to the private channels of others.

* Feature: inviteLink helps
  * Goal: easyToJoin
  * Goal: kindness
* Feature: inviteStatus helps Goal: kindness
* Feature: deviceKey helps Goal: privacy
* Feature: addDevice helps Goal: stayInTouch
* Feature: channelTree helps Goal: stayInTouch
* Feature: todoList helps Goal: stayInTouch
* Feature: blog helps Goal: stayInTouch
* Feature: privateChannels helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: deviceKey requires Feature: inviteLink
* Feature: addDevice requires Feature: deviceKey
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
  * Spec: The user can choose language in the settings, also before joining, and can go back to following the web browser. The choice is kept on the device.
  * Why: Members of a family may prefer different languages, and the web browser may be set to a language that its user did not choose.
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
  * Spec: An admin can set the number of days that deleted messages and earlier versions are kept. It is 30 if nothing else is set.
* Feature: safeConfiguration has
  * Spec: Everything has a default value that suits a developer. If a setting is unknown or has a value that is not allowed, the server does not start, and says which setting is wrong.
  * Why: A misspelled setting should not pass unnoticed.

* Feature: configureServer helps Goal: easyToMaintain
* Feature: configurePurge helps Goal: trustedByUsers
* Feature: safeConfiguration helps Goal: easyToMaintain
* Feature: configurePurge requires Feature: safeConfiguration
