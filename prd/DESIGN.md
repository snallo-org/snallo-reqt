# DESIGN

Requirements and decisions at design level. First draft.

## Decided or built

* Design: scalaOnBothSides has
  * Spec: The server runs Scala on the JVM and the clients run Scala.js. They share the data model and the protocol.
* Design: getAndApp has
  * Spec: The site get.snallo.org is where people get snallo, and app.snallo.org is where they use it.
* Design: readableProtocol has
  * Spec: The data model and the protocol are easy for humans to read, without annotations for serialization.

* Design: httpsProxy has
  * Spec: A reverse proxy receives all traffic from the internet over HTTPS and passes it on to the server.
* Design: utf8Everywhere has
  * Spec: All text is UTF-8 in messages between client and server, in files and in source code. The code always says so, and never relies on the default of the platform.
* Design: java25 has
  * Spec: The server runs on Java 25, which has long-term support, and refuses to start on an older version.
  * Why: The same version everywhere gives fewer surprises, and virtual threads work better than in Java 21.
* Design: virtualThreads has
  * Spec: Jetty runs on virtual threads, so that code that waits can be written in a simple way.
* Design: safeMode has
  * Spec: Code with only data and rules is compiled in the safe mode of Scala, where the compiler refuses input, output, global mutable state and casts.
  * Why: Rules without side effects are easier to understand and test, and agents write much of the code.
  * Comment: Safe mode is experimental in Scala. If it causes trouble it can be turned off by removing one line per file.
* Design: singleOwnerThread has
  * Spec: One thread in the server owns the state and the files, and everything reaches it through a queue.
* Design: eventLog has
  * Spec: A channel is stored as a text file with one JSON event per line. An event is safe on disk before anyone is told about it.
  * Why: Easy to inspect and back up. A database can replace it later behind the same interface.
* Design: hashedInvites has
  * Spec: The server stores only a hash of the code of an invitation, so that stored data cannot be used to join.
  * Spec: The link for a group is an exception: its code is stored, so that the owner of the channel can see the link again.
* Design: configFile has
  * Spec: Settings are in a UTF-8 text file with one setting per line, written as group.name=value. Lines that start with # are comments. The file is read once, when the server starts.
  * Why: Easy to read, edit and compare, and needs no library.
  * Example: server.port=8080
  * Comment: There are no secrets in the file. It can point to a file that has one.
* Design: mailThroughProvider has
  * Spec: The server sends mail through the mail server of a mail provider, over an encrypted connection, and refuses a mail server that cannot show who it is. The provider can be changed in the settings.
  * Why: Mail from a new server of our own easily ends up as spam, and such a server takes a lot of work to run.
  * Comment: The password is in a file of its own, which nobody else on the machine can read.
* Design: mailAddressesApart has
  * Spec: Mail addresses are in a file of their own, which is replaced when one of them is changed. They are never written to the log.
  * Why: Everything else is only added to, and an address that has been removed would otherwise stay on the disk.
* Design: purgeByRewrite has
  * Spec: Texts are purged by writing a new file without them, which then replaces the old one in a single step. Entries keep their numbers.
  * Spec: It is done when the server starts, and then once an hour. Each version of a snall is purged when it was replaced long enough ago.
  * Spec: The server tells the clients how many days a text is kept, so that what Snallians are told before they delete something is always right.
  * Comment: Files are otherwise only added to, except for the one in Design: mailAddressesApart.
* Design: keyInBrowser has
  * Spec: The web client keeps its key in the storage of the web browser, in a form that can be used but not read.
  * Comment: Some browsers may delete the storage after a time without use. The web client asks the web browser to keep it. If it is deleted anyway, the Snallian needs a new link.
* Design: askBeforeJoining has
  * Spec: An invitation link is not used until the person who has opened it presses a button.
  * Why: Links often open in a small web browser inside another app, and the key would then be saved there. The page explains this before the link is used.
* Design: joinAgainSafely has
  * Spec: If the connection is lost before a client knows that it has joined, it can use the same invitation again with the same key.
  * Why: The invitation would otherwise be used up while the person is still outside.
* Design: unsentIsKept has
  * Spec: What a Snallian has written, but the server has not confirmed, is kept by the client and sent the next time snallo is opened. This also goes for a snall that is not finished.
  * Why: Phones often close web pages that are not visible.
* Design: serverHandsOutClient has
  * Spec: The web client is part of the server program, which hands it out from the same address as the WebSocket.
  * Why: The client and the server are updated together, and web pages from other places can be refused.
* Design: settingsButton has
  * Spec: A button with a gear at the top right opens the settings, both in the chat and before the user has joined.
* Design: textsPerLanguage has
  * Spec: Each language is an object in Scala with all texts of the web client, and the compiler refuses a language where a text is missing.
  * Why: More languages can be added without forgetting anything.
  * Comment: Dates are written in the chosen language. The clock follows the web browser until Feature: clock24Hours is built.
* Design: strictContentPolicy has
  * Spec: The server tells web browsers to refuse scripts, styles and connections that do not belong to snallo.
* Design: pureClientRules has
  * Spec: The rules of the clients are pure functions that all clients share. Only the user interface differs between web and terminal.
* Design: pureCommon has
  * Spec: Shared code contains only data and pure functions, with no threads, files or network.
* Design: stableIds has
  * Spec: Snallians, clients, leaves and snalls have identifiers that do not change when they are renamed or moved.

* Design: scalaOnBothSides helps Goal: easyToMaintain
* Design: readableProtocol helps Goal: easyToMaintain

## Proposed

* Screen: topRow has
  * Spec: The row at the top is the same on narrow and wide screens: the button for the menu, the field Go to, and the gear, which is a short cut to Settings in the menu.
  * Spec: There is a green dot at Go to for unread snalls, and another kind of dot at the menu for Feature: remindWayBack. There are no more dots than that.
  * Spec: The state of the connection is only shown when something is wrong.
* Screen: mainMenu has
  * Spec: The menu has these parts, in this order:
  * Spec: 1. This branch (Den här grenen): show content, members, invite someone, link for a group, change the name, and later Ask the group (Fråga gruppen), see Feature: poll.
  * Spec: 2. New leaf (Nytt löv).
  * Spec: 3. You (Du): name, userid and identifier, clients, mail address and recovery code, change user, log out.
  * Spec: 4. Settings (Inställningar): language, and later notifications.
  * Spec: 5. Help (Hjälp): /snallo/help, putting snallo on the home screen, and how to speak snallo.
  * Spec: 6. About snallo (Om snallo): version, end-user agreement and security model.
  * Comment: On a wide screen the members can still be shown beside the channel.
* Design: pathsFromBranches has
  * Spec: A branch has an identifier, the branch above it, a name, earlier names, an owner and members. A leaf has an identifier, a branch, a name and a type.
  * Spec: A path is not saved. It is worked out by following the branches upwards, so only one field is changed when a branch gets another name. Earlier names are looked up one branch at a time.
  * Spec: Files from before are read as they are: an old channel becomes a branch with a channel in it. The branch gets the same identifier as the channel, so that invitations still work.
  * Spec: All branches and the leaf that are created at the same time are saved as one event.
  * Spec: The name of the branch of a Snallian is always the userid, and its earlier names are the earlier userids. They are only saved in one place, see Feature: changeUserId.
  * Comment: Direct messages are an exception, since the two see the same channel at different paths.
  * Comment: When a path can have a dot, the server has to look for its own files first, such as /main.js.
* Design: oneRuleForRights has
  * Spec: One single function answers all questions about what a Snallian may do in a branch.
  * Spec: Rights are saved by name: read, write, respond, invite, create, remove members, change roles, and see flagged snalls. To respond is to react and to vote, so that it is possible also for those who may not write.
  * Spec: A right can be given but never forbidden, so what someone may do is the sum of what the roles give. Nobody can give away a right that they do not have.
  * Spec: Without the right to read there are no other rights, with one exception: someone with the right to see flagged snalls sees those, and nothing else. See Feature: flagSnall.
  * Spec: Everyone is a group of its own: read, write and respond in /snallo, read and respond in /open, and nothing in Private branches.
  * Why: Roles can then be added without changing what is saved, and it is easy to understand what someone may do.
  * Comment: Nothing about roles is saved until Feature: namedRoles is built. No role goes past the rules, not even for the person who runs snallo.
* Design: responses has
  * Spec: A response is what a Snallian has answered to a snall: a reaction, or a vote in a poll. It is saved with who it is from and which snall it is for, and the latest one replaces those before.
  * Spec: Responses are kept apart from the events of the channel. They have no numbers there, and do not make anything unread.
  * Spec: The server sends a client only what that Snallian may see now. The result of a poll that is not shown yet is never sent, only how many have voted.
  * Why: Events in a channel are sent to everyone who sees it. If votes were events, anyone could find the result by looking at the traffic, also when the page does not show it.
  * Comment: A poll itself is a new kind of content in a snall. The server then has to look inside the content, which it does not do for text.
  * Comment: To be decided when it is built: how responses are purged when the snall has been deleted. See Feature: purgeDeleted.
* Design: personApart has
  * Spec: A person has an identifier of its own, and is one or more Snallians. Until Feature: switchUser is built, each Snallian is a person of their own, so nothing has to be saved about it.
  * Spec: Which person a Snallian is, is kept apart from the Snallian, and is never sent to other clients than those of the person.
  * Why: What is saved about a Snallian is sent to everyone who meets them. If the person were a part of it, anyone could see which Snallians are the same person.
  * Spec: The web client saves the key, drafts and snalls that are not sent for each user separately.
  * Comment: The keys must be kept when the web client gets a new way of saving. Today everything that is saved in IndexedDB is removed when its version is raised, see BrowserStore.scala.
  * Comment: If and how a person can be verified is a question in req-20270102-1552-verifyPerson.md in req/open.
* Design: writableCodes has
  * Spec: Codes are random and written in Crockford's base32: digits and capital letters without I, L, O and U, in groups of four with hyphens between. Each character is 5 bits.
  * Spec: The code of an invitation has 12 characters, which is 60 bits. A recovery code has 16 characters, which is 80 bits.
  * Spec: The link is the web address of snallo, followed by # and the code. The server makes a code uniform before it is hashed, so that all ways of writing it are the same code.
  * Spec: The codes from before have 32 characters, where small and capital letters are different. They are left as they are, and so are their links with #invite=.
  * Spec: The codes are saved with a slow hash, such as PBKDF2, which is built into the JVM. The thread that owns the state does not wait for it.
  * Why: The time below is for one graphics card and a fast hash. Someone with a hundred of them, who has got hold of the files, could otherwise find a code while it still works. See Quality: serverLeakGivesNoLogin.
  * Why: With 60 bits it takes almost two years to find a certain code from its hash, at 20 billion guesses in a second, and an invitation works for at most 7 days. With 9 characters it would take half an hour. Guessing at the server is much slower, since there is a limit for failed attempts.
  * Why: What comes after # is not sent to the server when the page is loaded, so it does not end up in log files. It also cannot be mistaken for the path of a channel.
  * Comment: There is no check character, since the server answers at once if a code is wrong.
* Design: tagsById has
  * Spec: A tag in a snall is saved with the identifier of the Snallian, and not with the name or the userid.
  * Why: The tag is then right also after someone has changed name or userid.
  * Comment: It needs a new kind of content in a snall, and a new version of the protocol.
* Design: emojiNames has
  * Spec: snallo has its own approved emojis, written as names between colons. A name that is not approved is shown as ordinary text.
  * Comment: How this and other questions about characters are handled is to be investigated, see req/open.
* Design: nativeImage has
  * Spec: The server is compiled ahead of time with GraalVM Native Image, and runs without a JVM.
  * Why: It may start faster and use less memory.
  * Comment: An idea to try after alpha, if the measurements in Test: resourceProfile show a need. It makes building slower and more complicated.

* Design: configFile implements
  * Feature: configureServer
  * Feature: configurePurge
  * Feature: configureUserIdChange
  * Feature: configureRecoveryCode
  * Feature: safeConfiguration
* Design: purgeByRewrite implements Feature: purgeDeleted
* Design: pathsFromBranches implements Feature: branchesAndLeaves
* Design: oneRuleForRights implements
  * Feature: branchMembers
  * Feature: pathRoles
* Design: responses implements
  * Feature: reactions
  * Feature: poll
* Design: personApart implements Feature: switchUser
* Design: writableCodes implements
  * Feature: shortCode
  * Feature: recoveryCode
* Design: tagsById implements Feature: tagSnallian
* Screen: topRow implements
  * Feature: goToField
  * Feature: mainMenu
* Screen: mainMenu implements Feature: mainMenu
* Design: hashedInvites helps Quality: serverLeakGivesNoLogin
* Design: keyInBrowser implements Feature: clientKey
* Design: askBeforeJoining helps Goal: easyToJoin
* Design: joinAgainSafely implements Feature: inviteLink
* Design: unsentIsKept helps Goal: stayInTouch
* Design: serverHandsOutClient implements Feature: webClient
* Design: settingsButton implements Feature: chooseLanguage
* Design: textsPerLanguage implements Feature: chooseLanguage
* Design: strictContentPolicy helps Goal: privacy
* Design: pureClientRules helps Goal: easyToMaintain
* Design: eventLog implements Feature: savedHistory
* Design: pureCommon helps Goal: easyToMaintain
* Design: safeMode helps
  * Goal: easyToMaintain
  * Design: pureCommon
* Design: singleOwnerThread helps Goal: easyToMaintain

## Protocol

How clients and server talk to each other is described in
[PROTOCOL.md](https://github.com/snallo-org/snallo/blob/main/PROTOCOL.md) in the code repo, next to the code that implements
it. There, tests check that the description and the code agree. Requirements on the protocol are written here.

* Design: protocolVersion has
  * Spec: Client and server tell each other their protocol version first of all, so that the protocol can change.
* Design: sendAgainSafely has
  * Spec: A client can send a snall again when it is unsure whether it arrived, without giving a duplicate.
* Design: signedChallenge has
  * Spec: A client shows that it has its key by signing a random text from the server. The private key never leaves the client.

* Design: sendAgainSafely implements Feature: familyChannel
* Design: signedChallenge implements Feature: clientKey
* Design: signedChallenge helps
  * Quality: strangersKeptOut
  * Quality: serverLeakGivesNoLogin
  * Quality: copiedLoginIsUseless

How this works is explained under "Signing in" in
[PROTOCOL.md](https://github.com/snallo-org/snallo/blob/main/PROTOCOL.md#signing-in).
