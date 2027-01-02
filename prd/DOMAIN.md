# DOMAIN

How the world around snallo interacts with it, so that users reach their goals. First draft.

The levels differ in how they look at the product:

- **DOMAIN:** the product in use, seen from its surroundings.
- [FEATURES](FEATURES.md): the product as a black box. What it does, and how output depends on input.
- [DESIGN](DESIGN.md): the product as a white box. How it works inside.

## Context diagram

![Context diagram: snallo with the user roles Snallian, inviter and admin](img/context.svg)

The box with a thick border is the product: server and clients together. Stick figures are user roles. Each line is an
interface, and how the traffic flows is described in [DESIGN](DESIGN.md). Other systems that snallo interacts with are
boxes with a thin border.

The same content as a model, which is changed together with the picture:

* Product: snallo has
  * Interface: chat
  * Interface: invite
  * Interface: administer
  * Interface: sendMail
* User: snallian interactsWith Interface: chat
* User: inviter interactsWith Interface: invite
* User: admin interactsWith Interface: administer
* System: mailProvider interactsWith Interface: sendMail

* User: snallian has Gist: Reads and writes snalls.
* User: inviter has Gist: A Snallian who creates invitation links to a channel. It is the owner of the channel.
* User: admin has Gist: Runs the server, and updates it.
* System: mailProvider has Gist: Delivers the mails that snallo sends, with codes and links for getting back in.

A **user** is a role that interacts with snallo, and is always also a stakeholder. A **stakeholder** has an interest in
snallo, but may never use it. Goals of both are in [GOALS](GOALS.md).

## Terms

* Term: snallian has Spec: Someone who has been invited to snallo and has joined. A person can choose to be more than one Snallian, see Feature: switchUser.
* Term: person has Spec: A human being. Consequences of unkind behaviour are for the person, and not only for one of the Snallians that the person is.
* Term: kindness has Spec: A way to behave. Everyone can behave both kindly and unkindly, so a snall can be kind or unkind, but a person is never put in a category.
* Term: leaf has Spec: A place in the Snallo Tree with something in it, such as a channel. Each leaf has a path.
* Term: branch has Spec: A place in the Snallo Tree where there can be leaves and other branches.
* Term: userid has Spec: The unique name of a Snallian, which is part of paths and links.
* Term: member has Spec: A Snallian who takes part in a channel.
* Term: channel has Spec: A place where Snallians write snalls to each other.
* Term: snalloTree has Spec: All branches and leaves of snallo together, arranged as a tree. Also written the Snallo Tree.
* Term: client has Spec: A place where someone uses snallo, such as a web browser or a terminal, with a key of its own. There can be several on the same computer. A Snallian can have several clients.
* Term: snall has Spec: A message on snallo: something a Snallian has written in a channel, with an author and a time.
* Term: invitation has Spec: A link that lets someone in. It is for one person or for a group, and belongs to a channel, or it is for one more client of a Snallian. The person who runs the server can also give one.
* Term: owner has Spec: A Snallian who decides over a channel: its roles, and who is invited.
* Term: snallorator has Spec: A moderator: someone whose role gives the right to see snalls that have been flagged.
* Term: inviter has Spec: The Snallian who gave the invitation, and who shares the responsibility for kindness.

## User stories

Written as: As a (role), I want (feature), so that (goal).

* Story: writeToFamily has
  * Spec: As a Snallian, I want to write to everyone in my family at once, so that we can stay in touch.
* Story: catchUp has
  * Spec: As a Snallian, I want to see what was written while my phone was off, so that I can stay in touch.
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
  * Feature: clientKey
  * Goal: easyToJoin

## Use cases

The steps are in order, and each one says who acts.

* UseCase: joinByInvitation has
  * Gist: An invited person joins from a phone.
  * Spec: 1. The inviter asks for an invitation link to a channel, for a named person.
  * Spec: 2. snallo shows a link that works once.
  * Spec: 3. The inviter sends the link to the person, outside snallo.
  * Spec: 4. The person opens the link in a web browser.
  * Spec: 5. snallo explains what joining means, and suggests a userid when the person writes a name. The person says yes.
  * Spec: 6. snallo creates a key for the client and ties it to the new Snallian.
  * Spec: 7. snallo shows the channel with its snalls.
  * Comment: If the link has already been used, snallo says so at step 5, and the person has to ask for a new one.

* UseCase: catchUpAfterBreak has
  * Gist: A Snallian returns after the phone has been off.
  * Spec: 1. The Snallian opens snallo.
  * Spec: 2. snallo recognizes the client by its key.
  * Spec: 3. snallo shows the snalls that were written in the meantime.
  * Spec: 4. The Snallian writes a reply.
  * Spec: 5. snallo shows the reply to all members of the channel who are connected.

* UseCase: joinByInvitation relatesTo
  * Feature: inviteLink
  * Feature: clientKey
  * Test: linkWorksOnce
* UseCase: catchUpAfterBreak relatesTo
  * Feature: savedHistory
  * Feature: familyChannel
  * Test: comeBackLater
