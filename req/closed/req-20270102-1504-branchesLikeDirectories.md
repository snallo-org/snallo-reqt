# Branches like directories, and leaves like files

type: design, for `Feature: channelTree` and `Feature: goToField`

**Status: an idea by the founder, with comments by an agent. Accepted by the founder on 2027-01-02, see also Decision below. Not built yet.**

## Decided first

By the founder on 2027-01-02:

- **Members belong to the branch,** and not to each leaf. All leaves in a branch are shared by the same people, so that one invitation is enough for both the channel and the to-do list.
  It has to be considered again together with roles (`Feature: namedRoles`, `Feature: pathRoles`).
- **Branches are created along the way.** If someone creates `/friends/midsummer/planning.todo` and there is no `midsummer`, that branch is created too. There is no need for "New branch" in the menu.
  - When new branches are needed, snallo asks first and says which ones. If there already is a branch with almost the same name, it says that too. A typing error would otherwise give a branch that
    nobody wants.
  - One has to own the last branch on the way that already exists. Top branches are never created like this.
  - The one who creates it owns all that is new. It is saved as one single event, so that a crash cannot leave a half.
  - The new branch has no channel. Going there shows its content, and a channel can be created.
  - Someone who may not create anything there gets the same answer whether the branch exists or not. Otherwise it would be possible to find Private branches by guessing.
- **A branch is closed upwards from the start.** Nobody gets in by being a member, or the owner, of the branch above. When there are roles, the owner can open a branch, so that it inherits
  from the one above. So nothing changes for the channels of today, and nothing can be seen by mistake, such as `/friends/present-for-bo`.
- **The data model and the rules for rights** below.

## Data model

Today a leaf has a path, an owner and members. That is divided into two:

```scala
case class Branch(id: BranchId, parent: Option[BranchId], name: String, earlierNames: Seq[String],
                  owner: Option[SnallianId], members: Seq[SnallianId])
case class Leaf(id: LeafId, branch: BranchId, name: String, leafType: LeafType)
```

- A path is not saved. It is worked out by following `parent` upwards. When a branch gets another name only one field is changed, and everything below follows. Earlier names are looked up one
  branch at a time, so old links still work.
- There are new events for branches in the registry. An event says only what happened, and does not have a copy of the whole branch.
- Files from before can be read as they are: each old channel becomes a branch with a channel in it. If the branch gets the same identifier as the channel, then snalls, bookmarks and
  invitations work without being written again.
- The protocol gets a new version.
- Direct messages are still an exception, since the two see the same channel at different paths.

## Rights

There are no roles yet, but the data model must not stand in the way of them (`Feature: namedRoles`, `Feature: pathRoles`).

1. **One single function** answers all questions about what someone may do: `may(snallian, right, branch)`. Today the answer is spread over `canBeSeenBy`, `canInvite`, `isForEveryone` and others.
   This is the most important one.
2. **There are few rights, and they are saved by name:** read, write, invite, create, remove members, change roles, and see flagged snalls. More can be added later.
3. **A right can be given, but never forbidden.** What someone may do is the sum of what the roles give, so it is easy to understand. Without the right to read there are no other
   rights, and nobody can give away a right that they do not have.
4. **Everyone is a group of its own, with rights:** read and write in `/snallo/help`, only read in `/open`, and nothing in Private branches, as in `Feature: channelKinds`.
5. **Nothing about roles is saved yet.** The registry is a log of events, so that someone has got a role in a branch can be added later as a new event, without changing what is there.

No role goes past the rules, not even for the person who runs snallo (`Feature: privateChannels`).

`Feature: pathRoles` said before that a role also applies further down, unless another role is given there. It has been changed, since a branch is closed until its owner opens it.

## Proposal

The Snallo Tree works like a file system. Today `/friends` is a branch and `/friends/all` is a leaf, and nothing can be below a leaf.

- A **branch** is like a directory. Every branch can have both leaves and other branches in it.
- A **leaf** is like a file. It has a name and a type, and nothing can be below it. The type is the last part of the name, such as `shopping-20270112.todo`.
- What is a channel today becomes a branch with a leaf of the type `channel` in it. The address is the same as before: going to `/friends/all` shows the channel in that branch.
- To create a branch is an event with a time in the branch above it. After that the new branch is there.

```
/friends/                    no channel, only branches
  all/                       a channel, and the branches and leaves below
    shopping-20270112.todo   a to-do list
    planning/                a branch with a channel of its own
```

| In the menu | As in Linux |
|---|---|
| Show content (Visa innehåll) | `ls` |
| Go to (Gå till) | `cd` |
| New leaf (Nytt löv), which also creates the branches that are needed | `mkdir -p` and `touch` |

## Why

- There is one simple idea for the whole tree, which many already know from files.
- A branch can get a to-do list (`Feature: todoList`) or a blog (`Feature: blog`) beside its channel, and a group can have branches for different things.
- Going somewhere, showing what is there and creating something belong together. They are needed in both the menu and the terminal client.

## Comments by the agent

What is easy:

- All addresses that exist today stay the same.
- A name cannot have a dot today, so a dot always means a leaf. A leaf and a branch can then never be mistaken for each other.
- The server has saved when each channel was created, so that can be shown for old channels too.

What to be careful about:

1. **Only what one may see is shown.** A Private channel gives the same answer as one that does not exist. If Alma creates `/friends/present-for-bo`, Bo must not see the name, neither
   in the list nor as an event. And the content of `/snallian` must not be a list of all Snallians. So the content has to be worked out for each Snallian.
2. **Being a member is not inherited, to begin with.** A member of `/friends/all` is not a member of `/friends/all/planning`. Inheritance belongs to `Feature: pathRoles`. The owner of a
   branch can create branches in it.
3. **When a branch gets another name, everything below it moves,** and old links still have to work. It can be done as for `Feature: changeUserId`: one single event is saved, and all
   paths follow from it.

Names and addresses:

- The name of a leaf is an ordinary name, a dot and a type that snallo knows, such as `shopping-20270112.todo`. The name of a branch never has a dot.
- A dot is allowed in web addresses, so a leaf looks the same there: `https://app.snallo.org/friends/all/shopping-20270112.todo`.
- With this rule no name ends with a dot, which many apps leave out when they make a link of a text. And no name is only `.` or `..`, which web browsers read as "here" and "one level up".
- There are no leaves directly under `/`. The files of the web client are there, such as `/main.js`. Today the server tells them from the tree since a path cannot have a dot, so when
  that changes it has to look for its own files first. Otherwise the web client stops working.

What it changes in `Feature: goToField` and the menu (`Screen: mainMenu`):

- One goes to a branch or a leaf, and not only to a channel. A branch with a channel shows the channel, and a branch without one shows its content.
- A path that ends with `/`, such as `/friends/`, gives what is in that branch as suggestions, like the tab key in Linux.
- The last choice in the list creates what was written: `/friends/party` a branch with a channel, and `/friends/shopping.todo` a to-do list.
- Everything with something unread comes first, also what is further down in a branch.
- The menu gets one more part: Show content (Visa innehåll).
- Since the type is a part of the name, and the field matches any part of a path, writing `.todo` shows all to-do lists. No other filter is needed.

## Questions for the founder

1. **The name of a channel.** There can be only one in each branch (founder). `.channel` or `.events`?
   *Suggestion:* the type is `channel`, since a to-do list also consists of events. As there is only one, the name is always the same, such as `snalls.channel`, and nobody has to choose it.
2. **Should the channel be hidden in the list, like files in Linux that begin with a dot?** The founder is not sure.
   *Suggestion:* no. A branch with hundreds of snalls would look empty, and there would be one more thing to explain. Show it first in the list, with the number of unread snalls.
3. **Should the menu show the Linux commands, such as "Show content (ls)"?** An idea by the founder.
   *Suggestion:* yes, but in grey to the right, in the way that menus show keyboard shortcuts, and not in the name itself. Those who know Linux recognize them, and others can ignore them.
   Try it with someone who does not know Linux.
4. **In which release?** `Feature: goToField` and `Feature: mainMenu` are planned for v0.4, and would have to be changed if this came later.
   *Suggestion:* divide v0.4. First branches, Go to and the menu, and then the recovery code, mail addresses and logging out.
5. **Are the three points under "What to be careful about" right?**
6. **Should the list in Go to be grouped by type?** An idea by the founder.
   *Suggestion:* yes when nothing has been written: first Unread, and then one group for each type, such as Channels, People (direct messages) and To-do lists. It takes the place of the
   groups of today: yours, direct messages, invited to, and for everyone. But when something has been written there is one list, with the best match first and an icon for the type. With
   groups the best match could end up far down, and the headings take room on a phone where the keyboard covers half of the screen. In v0.4 the groups are Unread, Channels and People.
7. **Should it say "New leaf" (Nytt löv) instead of "New channel" (Ny kanal) in the menu?** An idea by the founder.
   *Suggestion:* yes, as one choice for everything that can be created. Then one chooses the type in plain words: a channel, and later a to-do list or a blog. Since there is only one channel in
   each branch, a new channel gets a new branch of its own, and the others are created in the branch that is shown. Someone who is new does not know what a leaf is, so there is a line
   below that says what it can be.

## Discussion

## Decision

The founder said yes to all the suggestions on 2027-01-02:

1. The channel in a branch is always called `snalls.channel`.
2. It is not hidden, but comes first in the list.
3. The menu shows the Linux commands in grey to the right.
4. v0.4 is divided: the tree, Go to and the menu are v0.4, and the ways back in are v0.5. The releases after that get the next number.
5. The three points under "What to be careful about" are right.
6. The list in Go to is grouped by type when nothing has been written, and is one single list otherwise.
7. It says "New leaf" (Nytt löv) in the menu.

The requirements are `Feature: branchesAndLeaves`, `branchMembers`, `newLeaf`, `showContent`, `goToField`, `mainMenu` and `pathRoles`, and `Design: pathsFromBranches` and `oneRuleForRights`.
