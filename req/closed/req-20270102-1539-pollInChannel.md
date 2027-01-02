# A poll in a channel

type: feature

**Status: an idea by the founder, with comments by an agent. Accepted by the founder on 2027-01-02, see Decision below. Not built yet.**

## Proposal

A new kind of snall beside text: a question with alternatives, where the members of the channel vote by tapping. The alternatives either exclude each other (radio buttons) or can be chosen
together (checkboxes). The one who creates it chooses when the result can be seen.

It is also a test of the data model: is it general enough for something else than text?

## Why

- It is an easy way for a group to decide something.
- Someone who sees how a vote is going can be influenced by it. So it must be possible to show the result only afterwards.
- We can ask Snallians what they want, for example in `/snallo/ux/surveys`. That path is possible when `Feature: branchesAndLeaves` is built.

## Is the data model general enough?

Halfway, from reading the code of v0.2.6:

- **The poll itself fits.** The content of a snall is already a type with several cases (`Content`), so a poll is one more case. The flow, unread and deleting work as for text.
- **The votes do not fit.** Everything that happens in a channel is sent to everyone who sees it. If the votes were events there, anyone could work out the result from the traffic. So they
  need a place of their own, and the server sends only what each Snallian may see.
- **Reactions need the same thing** (`Feature: reactions`). Both are a *response* to a snall: who, which snall, and what. The latest one replaces those before, and nothing becomes unread.
- **The rights need one more:** to respond, apart from to write. Then everyone can vote in a channel where only some may write. It was easy to add to `Design: oneRuleForRights`.

Not solved: with `Feature: endToEndEncryption` the server cannot count the votes.

## The name

*Poll* (omröstning) is one question in the flow of a channel. *Survey* (enkät) is kept free for a leaf with several questions, such as `food.survey`, if that is needed later.

## Discussion

## Decision

Accepted by the founder on 2027-01-02, with all the suggestions:

1. The result is shown at once, when one has voted, or when the poll is closed, which is the normal choice. The same goes for the one who created it. Everyone can see how many have voted.
2. A vote can be changed until the poll is closed, but not when the result is shown after voting.
3. The one who creates the poll chooses if names are shown, and that is seen before voting.
4. The question cannot be changed after the first vote. The poll can be closed or deleted.
5. It is called poll (omröstning), and is planned for v0.6 together with reactions. The choice for creating one is called Ask the group (Fråga gruppen), since a vote can sound as if the
   result has to be followed.

The requirements are `Feature: poll`, `Design: responses` and `Design: oneRuleForRights`.
