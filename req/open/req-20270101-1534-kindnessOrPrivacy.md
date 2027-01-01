# Balance between kindness and privacy

type: requirement

## Proposal

Investigate how `Goal: kindness` and `Goal: privacy` should be balanced where they are in conflict, and write down what we decide
and why. Questions:

1. **What a snallorator can see.** Today's requirement is only snalls that have been flagged (`Feature: flagSnall`). Is the snall enough
   to judge what happened, or is something of what was written before it needed? Who decides, and who is told?
2. **Repeated unkindness.** To notice that someone behaves unkindly again and again, something has to be saved about earlier warnings.
   What, for how long, and who can see it?
3. **What has been deleted.** Snallians decide over what they have written (`Goal: decideOverOwnWords`), but a flagged snall is kept
   until the matter is closed (`Feature: purgeDeleted`). How long can that be at most?
4. **Finding unkind snalls automatically.** See `req-20261229-1636-autoFlag.md`.
5. **End-to-end encryption** (`Feature: endToEndEncryption`). The server can then not read anything. How can a snall be flagged, and how
   does a snallorator know that it really was written by the one it is said to be from?
6. **One person with several users** (`Feature: switchUser`). Others are not told that it is the same person. May a snallorator know it, and if so when?

Whatever is decided, it is about what people do and not about what they are (`Quality: behaviourNotPeople`).

## Why

Both goals are important, and neither can be reached fully without harm to the other. Conflicts are marked with `hurts` in
`prd/FEATURES.md`.

## Discussion
