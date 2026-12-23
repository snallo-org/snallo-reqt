# TESTS

System tests, and what they verify. First draft.

* Test: sendAndReceive has
  * Spec: A message written on one phone is shown on the other phones without reloading.
* Test: comeBackLater has
  * Spec: A phone that was turned off while messages were written shows all of them when it is back.
* Test: linkWorksOnce has
  * Spec: An invitation link that has been used cannot be used by another device.
* Test: strangerIsRefused has
  * Spec: A device without an accepted key can neither read nor write.

* Test: sendAndReceive verifies
  * Feature: familyChannel
  * Feature: phoneWebClient
* Test: comeBackLater verifies Feature: savedHistory
* Test: linkWorksOnce verifies Feature: inviteLink
* Test: strangerIsRefused verifies Feature: deviceKey
