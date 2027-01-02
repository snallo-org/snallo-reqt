# How a userid is changed

type: design, for `Feature: changeUserId` and `Feature: configureUserIdChange`

**Status: accepted by the founder on 2027-01-01, see Decision below. Written by an agent from the code of v0.2.6. Built in v0.3.0
on 2027-01-02, see Differences in what was built below. Not in use yet.**

## The difficulty

Snallians, channels and snalls already refer to each other with identifiers that never change (`Design: stableIds`), so they are not affected. But the userid is a
part of paths: `/snallian/alma/family`, `/snallian/alma/me`, and for direct messages `/snallian/alma/dm/bo`, which Bo sees as `/snallian/bo/dm/alma`.
All of them have to change, and links with the earlier userid still have to work.

## Proposal

### Paths

- A `Snallian` gets one more field, `earlierUserIds`.
- When a userid is changed, it is replaced in all paths where it is, also in earlier paths of channels that have had another name.
- When someone goes to a path with an earlier userid, it is first translated to the one of today. This is one pure function in `Tree`, used by both the server and the
  clients. It also works for `/snallian/alma` and for direct messages that nobody has said yes to.
- So nothing is added to `earlierPaths` of a channel. That list has room for 20, and would otherwise become full after some changes of userid. Then the channel could not get another name.

### What is saved

- One new `Change`, `UserIdChanged(snallian, userId, at)`. All paths follow from it when the registry is read, so a crash cannot leave half of them changed.
- One new `Event`, `UserIdChanged(by, at, from, to)`, in each channel where the Snallian is a member.
- There is no way back to an earlier version of the server when someone has changed userid, since it cannot read these. As before, a copy of the data is fetched before the deploy.

### Rules

- The same rules for a userid as when joining. One that someone else has, or has had, is taken. One's own earlier userids can be taken back.
- The first change can be made at once. After that there have to be 7 days between two changes, or what `userId.daysBetweenChanges` says (0 to 3650). Taking back an earlier one counts as a change.
- All of this is in one function in `Core`, so that the rule about flagged snalls (`Feature: flagSnall`) can be added there later.

### Protocol

Version 5, since an older client cannot read the new event. The web client then loads itself again.

| Message | Meaning |
|---|---|
| `CheckOwnUserId(userId)` | Is it free for me? The answer is `UserIdChecked`, as when joining. The present `CheckUserId` needs an invitation. |
| `ChangeUserId(userId)` | Change it. `Failed` says `BadUserId`, or the new `TooSoon`. |
| `OwnUserId(branches, changeAgainAt)` | To one's own clients after signing in and after a change: where channels can be created, and when the userid can be changed again. |

Everyone who has met the Snallian gets `Introduced` and `LeafChanged`, which exist already. That is more than the members of the channels: also those who read `/snallo/help` if the
Snallian has written there, and those with a question about direct messages that is not answered.

### What the user sees

- In the settings, under the gear: the userid, and a button for changing it. It moves to You in the menu when `Feature: mainMenu` is built.
- A box with the same field as when joining, with a suggestion if the userid is taken. It says what happens: links with the old one still work, nobody else can get it, it is
  written in the channels, and when it can be changed again.
- In the channels: "Alma changed userid from alma to alma_b". It is shown, and counted as unread, in the same way as when a channel gets another name.
- The text when joining says today that the userid cannot be changed later. That is corrected at the same time.

### Tests

- For random changes of userids and names of channels: every path that has ever led to a channel still leads to the same one, for everyone who can see it, and the server reads the same state from the files.
- A userid that someone has had cannot be taken by anyone else, neither when joining nor by changing, but can be taken back.
- Direct messages: both find the channel at the new path and at the old one. A question without an answer is still there.
- Too soon: refused just before the time and allowed just after, also when the server has been started again in between.
- Data from v0.2.6 can be read.
- In web browsers: one changes, and another who has the channel open sees it without loading the page again.

### Differences in what was built

Added by an agent on 2027-01-02. The proposal above is from before `Feature: changeName` was decided.

- There is also `ChangeName(name)`, and `NameChanged` both as a `Change` and as an `Event`.
- `OwnUserId` is called `OwnProfile`, since it is about the name too: `OwnProfile(branches, changeUserIdAt, changeNameAt, daysBetweenChanges)`.
- The change is also written in `/snallian/userid/me`, since the Snallian is a member there.
- The commands for those who run the server also find a Snallian by an earlier userid.
- The name and the userid are in the same box, but each has its own button.

## Questions for the founder

1. **Should it be possible to see the earlier userid?** The requirement says that the change is written in the channels, from what to what, and it stays there. Someone who joins
   later can read it too, and clients get to know earlier userids so that old links work. For most people this is good, and it makes it harder to hide after unkind behaviour. But
   someone who has changed name for personal reasons may not want the old one to be seen for ever.
   *Suggestion:* keep the requirement, show it nowhere else than in that line, and say it clearly before the change.
2. **A direct channel that someone has closed.** Should the change be written there? It would give the one who closed it something unread from a person they do not want to hear from.
   *Suggestion:* no. The new userid is seen if the channel is opened, but nothing is written.
3. **The name.** No requirement says how the name that is shown is changed, although others mention it. Someone who changes one of them often wants to change both.
   *Suggestion:* a feature of its own, `changeName`, in the same box, and written in the channels in the same way.
4. **Is this enough against someone who changes userid to avoid being recognized?**
   *Suggestion:* yes, until `Feature: flagSnall` is built: the change is seen in the channels, and there are days between two changes.
5. **The order.** The text in `Feature: simpleJoin` needs this, but this does not need `simpleJoin`.
   *Suggestion:* build and deploy this first, and then the page for joining.

## Discussion

- Is some time needed between two changes of the name too? Decided by the founder on 2027-01-01: yes, 7 days as for the userid and with the same setting, but counted separately.

## Decision

The founder said yes to all five suggestions on 2027-01-01:

1. The earlier userid is seen in the line in the channels and nowhere else, and the Snallian is told so before the change.
2. Nothing is written in a direct channel that someone has closed.
3. The name can also be changed, in the same box: `Feature: changeName`, in v0.3.
4. This is enough against someone who wants to avoid being recognized, until `Feature: flagSnall` is built.
5. This is built and deployed before the new page for joining (`Feature: simpleJoin`).
