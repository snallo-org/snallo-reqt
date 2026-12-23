# DESIGN

Requirements and decisions at design level. First draft.

## Decided

* Design: scalaOnBothSides has
  * Spec: The server runs Scala on the JVM and the clients run Scala.js. They share the data model and the protocol.
* Design: getAndApp has
  * Spec: The site get.snallo.org is where people get snallo, and app.snallo.org is where they use it.
* Design: readableProtocol has
  * Spec: The data model and the protocol are easy for humans to read, without annotations for serialization.

* Design: scalaOnBothSides helps Goal: easyToMaintain
* Design: readableProtocol helps Goal: easyToMaintain

## Proposed

* Design: pureCommon has
  * Spec: Shared code contains only data and pure functions, with no threads, files or network.
* Design: eventLog has
  * Spec: A channel is stored as a text file with one JSON event per line.
  * Why: Easy to inspect and back up. A database can replace it later behind the same interface.
* Design: singleOwnerThread has
  * Spec: One thread in the server owns the state, and everything reaches it through a queue.
* Design: stableIds has
  * Spec: Members, devices, channels and messages have identifiers that do not change when they are renamed.

* Design: eventLog implements Feature: savedHistory
* Design: pureCommon helps Goal: easyToMaintain
* Design: singleOwnerThread helps Goal: easyToMaintain
