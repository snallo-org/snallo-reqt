# GOALS

Users and other stakeholders, and their goals. First draft.

## Users

Users are also stakeholders. The roles are described in [DOMAIN](DOMAIN.md).

* User: snallian has
  * Goal: stayInTouch
  * Goal: easyToJoin
  * Goal: easyToUse
  * Goal: kindness
  * Goal: privacy
  * Goal: decideOverOwnWords
  * Goal: useItYourWay
* User: admin has
  * Goal: easyToMaintain

## Other stakeholders

* Stakeholder: maintainer has
  * Gist: Someone who develops snallo.
  * Goal: easyToMaintain
  * Goal: trustedByUsers

* Stakeholder: imy has
  * Gist: The Swedish Authority for Privacy Protection (Integritetsskyddsmyndigheten, IMY). It supervises that the General Data Protection Regulation (GDPR) is followed in Sweden.
  * Goal: lawfulPersonalData
  * Comment: We assume that GDPR applies to snallo. Web page: https://www.imy.se/en/

To be described later: the hosting provider.

## Conflicts between goals

Goals can be in conflict, and that is fine as long as we know about it. A feature that helps one goal and harms another has the relation
`hurts` to the other one, and a comment that says what has to be balanced. Words such as always, never and must are only used for what we
decide over ourselves and what is not in conflict with another goal.

## Goals

* Goal: stayInTouch has
  * Spec: Snallians can follow and take part in a conversation, also when they have been away.
* Goal: easyToJoin has
  * Spec: An invited person can take part from a phone without installing anything.
* Goal: easyToUse has
  * Spec: Snallians can do what they want without having to learn how snallo is built.
* Goal: kindness has
  * Spec: Snallians behave kindly to each other, and unkind behaviour has consequences.
  * Comment: It is about what people do, and not about what they are. See Quality: behaviourNotPeople.
  * Why: People stay where they feel safe.
* Goal: privacy has
  * Spec: Snalls are read only by those they are meant for.
* Goal: decideOverOwnWords has
  * Spec: Snallians decide over what they have written.
* Goal: useItYourWay has
  * Spec: Snallians can use snallo in the way that suits them.
* Goal: lawfulPersonalData has
  * Spec: Personal data is handled as GDPR says, and those it is about can easily understand how.
* Goal: easyToMaintain has
  * Spec: A few people can understand, change and run the whole system.
* Goal: trustedByUsers has
  * Spec: We never monetize the data of users. snallo is non-profit and financed by donations, and donors get no influence over decisions.
  * Why: People should be able to rely on snallo being there for them, and not for someone who pays.
