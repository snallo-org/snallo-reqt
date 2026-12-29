# DOMAIN

How the world around snallo interacts with it, so that users reach their goals. First draft.

The levels differ in how they look at the product:

- **DOMAIN:** the product in use, seen from its surroundings.
- [FEATURES](FEATURES.md): the product as a black box. What it does, and how output depends on input.
- [DESIGN](DESIGN.md): the product as a white box. How it works inside.

## Context diagram

![Context diagram: snallo with the user roles member, inviter and admin](img/context.svg)

The box with a thick border is the product: server and clients together. Stick figures are user roles. Each line is an
interface, and how the traffic flows is described in [DESIGN](DESIGN.md). Other systems that snallo interacts with would
be boxes with a thin border, but there are none yet.

The same content as a model, which is changed together with the picture:

* Product: snallo has
  * Interface: chat
  * Interface: invite
  * Interface: administer
* User: member interactsWith Interface: chat
* User: inviter interactsWith Interface: invite
* User: admin interactsWith Interface: administer

* User: member has Gist: Reads and writes messages.
* User: inviter has Gist: A member who creates invitation links. In alpha only the first member is an inviter.
* User: admin has Gist: Runs the server, and updates it.

A **user** is a role that interacts with snallo, and is always also a stakeholder. A **stakeholder** has an interest in
snallo, but may never use it. Goals of both are in [GOALS](GOALS.md).

## Terms

* Term: member has Spec: A person who has been invited and has joined.
* Term: device has Spec: A browser or terminal with its own key. A member can have several devices.
* Term: channel has Spec: A place where members write messages to each other.
* Term: snalloTree has Spec: All folders and channels of snallo together, arranged as a tree. Also written the Snallo Tree.
* Term: client has Spec: A place where someone uses snallo, such as a web browser or a terminal, with a key of its own. There can be several on the same computer. This word will replace device.
* Term: message has Spec: Something a member has written in a channel, with an author and a time.
* Term: invitation has Spec: A link that lets one device join, given by a member.
* Term: owner has Spec: A member who decides over a channel: its roles, and who is invited.
* Term: snallorator has Spec: A moderator: someone whose role gives the right to see messages that have been flagged.
* Term: inviter has Spec: The member who gave the invitation, and who shares the responsibility for kindness.

## User stories

Written as: As a (role), I want (feature), so that (goal).

* Story: writeToFamily has
  * Spec: As a member, I want to write to everyone in my family at once, so that we can stay in touch.
* Story: catchUp has
  * Spec: As a member, I want to see what was written while my phone was off, so that I can stay in touch.
* Story: inviteSomeone has
  * Spec: As an inviter, I want to send a link to a person I know, so that it is easy for them to join.
* Story: joinWithoutPassword has
  * Spec: As an invited person, I want to join without choosing a password, so that it is easy to get started.

* Story: writeToFamily relatesTo
  * Feature: familyChannel
  * Goal: stayInTouch
* Story: catchUp relatesTo
  * Feature: savedHistory
  * Goal: stayInTouch
* Story: inviteSomeone relatesTo
  * Feature: inviteLink
  * Goal: easyToJoin
* Story: joinWithoutPassword relatesTo
  * Feature: deviceKey
  * Goal: easyToJoin

## Use cases

The steps are in order, and each one says who acts.

* UseCase: joinByInvitation has
  * Gist: An invited person joins from a phone.
  * Spec: 1. The inviter asks for an invitation link for a named person.
  * Spec: 2. snallo shows a link that works once.
  * Spec: 3. The inviter sends the link to the person, outside snallo.
  * Spec: 4. The person opens the link in a web browser.
  * Spec: 5. snallo explains what joining means, and the person says yes.
  * Spec: 6. snallo creates a key for the device and ties it to the new member.
  * Spec: 7. snallo shows the channel with its messages.
  * Comment: If the link has already been used, snallo says so at step 6, and the person has to ask for a new one.

* UseCase: catchUpAfterBreak has
  * Gist: A member returns after the phone has been off.
  * Spec: 1. The member opens snallo.
  * Spec: 2. snallo recognizes the device by its key.
  * Spec: 3. snallo shows the messages that were written in the meantime.
  * Spec: 4. The member writes a reply.
  * Spec: 5. snallo shows the reply to all connected members.

* UseCase: joinByInvitation relatesTo
  * Feature: inviteLink
  * Feature: deviceKey
  * Test: linkWorksOnce
* UseCase: catchUpAfterBreak relatesTo
  * Feature: savedHistory
  * Feature: familyChannel
  * Test: comeBackLater
