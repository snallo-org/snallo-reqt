# FEATURES

Requirements at product level. First draft.

## Planned for alpha

* Feature: familyChannel has
  * Spec: All members can write messages in one shared channel, and see new messages from others without reloading.
* Feature: savedHistory has
  * Spec: A member who has been away sees the messages that were written in the meantime.
  * Why: Phones disconnect when the screen is turned off.
* Feature: inviteLink has
  * Spec: The first member can create an invitation link for a named person. The link works once.
* Feature: deviceKey has
  * Spec: Each device has its own key, which is tied to a member. There are no passwords.
* Feature: phoneWebClient has
  * Spec: snallo can be used in the web browser of a phone.

* Feature: familyChannel helps Goal: stayInTouch
* Feature: savedHistory helps Goal: stayInTouch
* Feature: inviteLink helps
  * Goal: easyToJoin
  * Goal: kindness
* Feature: deviceKey helps Goal: privacy
* Feature: phoneWebClient helps Goal: easyToJoin
* Feature: familyChannel requires Feature: deviceKey
* Feature: savedHistory requires Feature: familyChannel
* Feature: deviceKey requires Feature: inviteLink

## Later

* Feature: editMessage has
  * Spec: Members can edit and delete their own messages. They are told in advance that this cannot be undone.
* Feature: channelTree has
  * Spec: Channels are arranged in a tree of folders, and each channel has a path.
* Feature: pathRoles has
  * Spec: A member has a role at a path. The role also applies further down, unless another role is given there.
* Feature: privateChannels has
  * Spec: The person who runs snallo has no role that gives access to the private channels of others.
* Feature: reportMessage has
  * Spec: A member can report an unkind message to a moderator.
* Feature: terminalClient has
  * Spec: snallo can be used in a terminal.
* Feature: endToEndEncryption has
  * Spec: The server cannot read the content of messages.

* Feature: channelTree helps Goal: stayInTouch
* Feature: pathRoles requires Feature: channelTree
* Feature: privateChannels requires Feature: pathRoles
* Feature: privateChannels helps Goal: privacy
* Feature: reportMessage helps Goal: kindness
* Feature: endToEndEncryption helps Goal: privacy
