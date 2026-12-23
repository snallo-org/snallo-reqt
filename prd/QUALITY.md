# QUALITY

How well snallo does what it does: security, performance and other qualities. First draft.

A quality often concerns several features, so the qualities are gathered here and point to the features they are about.
[FEATURES](FEATURES.md) says what snallo does, and [DESIGN](DESIGN.md) says how a quality is reached.

## Security

* Quality: strangersKeptOut has
  * Spec: Only a device with an accepted key can read or write anything.
* Quality: serverLeakGivesNoLogin has
  * Spec: Someone who gets hold of everything that is stored on the server still cannot sign in as a member, or join with an invitation that has not been used.
* Quality: copiedLoginIsUseless has
  * Spec: Someone who has copied an earlier sign-in cannot use it to sign in again.

* Quality: strangersKeptOut relatesTo
  * Feature: deviceKey
  * Feature: familyChannel
  * Feature: savedHistory
* Quality: serverLeakGivesNoLogin relatesTo
  * Feature: deviceKey
  * Feature: inviteLink
* Quality: copiedLoginIsUseless relatesTo Feature: deviceKey
* Quality: strangersKeptOut helps Goal: privacy
* Quality: serverLeakGivesNoLogin helps Goal: privacy
* Quality: copiedLoginIsUseless helps Goal: privacy

## Performance

The numbers are proposals, to be adjusted when there is something to measure.

* Quality: quickDelivery has
  * Spec: The time from when a member sends a message until it is shown to other connected members.
  * Target: deliverySeconds has
    * Max: 1
    * Comment: Seconds, for 95 of 100 messages on an ordinary mobile network.
* Quality: quickStart has
  * Spec: The time from when a member opens snallo until the latest messages are shown.
  * Target: startSeconds has
    * Max: 3
    * Comment: Seconds, for 95 of 100 times on an ordinary mobile network.

* Quality: quickDelivery relatesTo Feature: familyChannel
* Quality: quickStart relatesTo
  * Feature: webClient
  * Feature: savedHistory
* Quality: quickDelivery helps Goal: stayInTouch
* Quality: quickStart helps Goal: stayInTouch

## Use of resources

* Quality: smallFootprint has
  * Spec: The server uses little memory, processor time, disk and network traffic, so that a small shared machine is enough.
  * Why: It saves money for a non-profit, and it saves energy and hardware for the sake of the planet.
  * Target: serverMemory has
    * Max: 150
    * Comment: Megabytes of resident memory with a family connected. A proposal: a server without clients used 80 to 150, depending on JVM settings, when measured on a developer's computer on 2026-12-23.

* Quality: smallFootprint relatesTo Design: nativeImage
