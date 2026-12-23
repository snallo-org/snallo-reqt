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

* Design: scalaOnBothSides helps Goal: easyToMaintain
* Design: readableProtocol helps Goal: easyToMaintain

## Proposed

* Design: pureCommon has
  * Spec: Shared code contains only data and pure functions, with no threads, files or network.
* Design: stableIds has
  * Spec: Members, devices, channels and messages have identifiers that do not change when they are renamed.

* Design: emojiNames has
  * Spec: snallo has its own approved emojis, written as names between colons. A name that is not approved is shown as ordinary text.
  * Comment: How this and other questions about characters are handled is to be investigated, see req/open.
* Design: keyInBrowser has
  * Spec: The web client keeps the key of the device in the storage of the web browser.
  * Comment: Some browsers may delete the storage after a time without use. The member then needs a new invitation.

* Design: nativeImage has
  * Spec: The server is compiled ahead of time with GraalVM Native Image, and runs without a JVM.
  * Why: It may start faster and use less memory.
  * Comment: An idea to try after alpha, if the measurements in Test: resourceProfile show a need. It makes building slower and more complicated.
* Design: configFile has
  * Spec: Settings are in a UTF-8 text file with one setting per line, written as group.name=value. Lines that start with # are comments. The file is read once, when the server starts.
  * Why: Easy to read, edit and compare, and needs no library.
  * Example: messages.keepDeletedDays=30
  * Comment: Replaces the environment variables that the server uses now. There are no secrets in the file.
* Design: purgeByRewrite has
  * Spec: Texts are purged by writing a new file without them, which then replaces the old one in a single step. Entries keep their numbers.
  * Comment: This is the only exception to the rule that files are only added to.

* Design: configFile implements
  * Feature: configureServer
  * Feature: configurePurge
  * Feature: safeConfiguration
* Design: purgeByRewrite implements Feature: purgeDeleted
* Design: hashedInvites helps Quality: serverLeakGivesNoLogin
* Design: keyInBrowser implements Feature: deviceKey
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
  * Spec: A client can send a message again when it is unsure whether it arrived, without giving a duplicate.
* Design: signedChallenge has
  * Spec: A device shows that it has its key by signing a random text from the server. The private key never leaves the device.

* Design: sendAgainSafely implements Feature: familyChannel
* Design: signedChallenge implements Feature: deviceKey
* Design: signedChallenge helps
  * Quality: strangersKeptOut
  * Quality: serverLeakGivesNoLogin
  * Quality: copiedLoginIsUseless

How this works is explained under "Signing in" in
[PROTOCOL.md](https://github.com/snallo-org/snallo/blob/main/PROTOCOL.md#signing-in).
