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
  * Spec: Members can edit and delete their own messages. They are told in advance that this cannot be undone.
* Feature: reportMessage has
  * Spec: A member can report an unkind message to a moderator.
* Feature: endToEndEncryption has
  * Spec: The server cannot read the content of messages.

* Feature: familyChannel helps Goal: stayInTouch
* Feature: savedHistory helps Goal: stayInTouch
* Feature: scrollHistory helps Goal: stayInTouch
* Feature: reportMessage helps Goal: kindness
* Feature: endToEndEncryption helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: familyChannel requires Feature: deviceKey
* Feature: savedHistory requires Feature: familyChannel
* Feature: scrollHistory requires Feature: savedHistory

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
* Feature: privateChannels helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: deviceKey requires Feature: inviteLink
* Feature: addDevice requires Feature: deviceKey
* Feature: inviteStatus requires Feature: inviteLink
* Feature: pathRoles requires Feature: channelTree
* Feature: privateChannels requires Feature: pathRoles

## Clients

* Feature: webClient has
  * Spec: snallo can be used in a web browser on phones, tablets and desktop computers. One client adapts to narrow and wide screens.
* Feature: terminalClient has
  * Spec: snallo can be used in a terminal.

* Feature: webClient helps Goal: easyToJoin
