# FEATURES

Requirements at product level. First draft. [ROADMAP.md](ROADMAP.md) says which release a feature is planned for.

## Snalls

* Feature: familyChannel has
  * Spec: The members of a channel can write snalls in it, and see new snalls from others without reloading.
* Feature: savedHistory has
  * Spec: A Snallian who has been away sees the snalls that were written in the meantime.
  * Why: Phones disconnect when the screen is turned off.
* Feature: scrollHistory has
  * Spec: A Snallian can scroll back to older snalls.
* Feature: jumpToDate has
  * Spec: A Snallian can jump to the snalls from a chosen date.
* Feature: editSnall has
  * Spec: Snallians can edit their own snalls, any number of times. Others see the latest version, and that the snall has been edited.
* Feature: earlierVersions has
  * Spec: Snallians can see all versions of their own snalls that have not been purged, and go back to one of them.
  * Comment: Nice to have.
* Feature: deleteSnall has
  * Spec: Snallians can delete their own snalls. Others then see only that a snall has been deleted.
* Feature: copySnall has
  * Spec: Snallians can copy the text of their own snalls.
* Feature: replySnall has
  * Spec: A Snallian can reply to a snall. The reply is an ordinary snall in the same channel, which shows the snall it replies to, and leads there.
  * Spec: What is shown is what that snall says now. If it has been deleted, the reply shows only that.
  * Comment: There are no threads, since it would be harder to see what is new.
* Feature: reactions has
  * Spec: At a snall there is a small face to tap, which gives a choice of a few emojis. The ones that have been chosen are shown at the snall, with how many and who chose them.
  * Spec: All of them are positive, and show different kinds of kindness.
  * Spec: Snallians can take back a reaction. A reaction does not make anything unread.
  * Comment: To be decided: which emojis there are. See also Design: emojiNames.
  * Comment: The founder said on 2027-01-02 that selected emojis can come early, while pictures and video wait. See req-20270102-2205-pictures.md in req/open.
* Feature: poll has
  * Spec: A Snallian can ask the members of a channel a question with alternatives. It is a snall of its own kind, and the members vote by tapping in it. The one who creates it chooses if one can vote for only one alternative or for several.
  * Spec: The choice for creating one is called Ask the group (Fråga gruppen), and the snall itself is called a poll (omröstning).
  * Spec: The one who creates it chooses when the result is shown: at once, when one has voted, or when the poll is closed. It is when the poll is closed if nothing else is chosen. The same goes for the one who created it.
  * Spec: Everyone can always see how many have voted, and when the result will be shown.
  * Spec: The one who creates it chooses if it is shown who has voted for what. That is seen before voting. If names are not shown, it says that whoever runs the server can still find out.
  * Spec: Snallians can change their vote until the poll is closed, but not when the result is shown after voting.
  * Spec: The question and the alternatives cannot be changed after the first vote. The one who created the poll can close it or delete it.
  * Why: Someone who sees how a vote is going can be influenced by it. And names are needed for some questions, such as who is coming on Saturday, but can be in the way for others.
  * Comment: Asked for by the founder, also for asking Snallians what they want, for example in /snallo/ux/surveys. Later there can be a leaf of the type survey, with several questions.
  * Comment: To be balanced: with Feature: endToEndEncryption the server cannot count the votes.
* Feature: tagSnallian has
  * Spec: A Snallian can tag a member of the channel in a snall, by writing @ and the beginning of a first name, a last name or a userid, and choosing from a list. In a channel for everyone, the list has those who have written there.
  * Spec: However it was written, the tag is shown with both the name and the userid, such as @Alma Ek (almaek). If one of them is changed later, the tag shows the new one.
  * Spec: Someone who is not in the list cannot be tagged. What was written is then ordinary text, and the person is not told.
  * Why: Testers wrote @ and a name without being asked to, but it was often not the userid, or someone who was not on snallo. Names are not unique, so the userid shows who it is.
  * Spec: Someone who has been tagged sees an @ at that channel in the list of Feature: goToField, until the snall has been read.
  * Comment: Later there can also be a notification, see Feature: notifyNewSnall.
* Feature: undoDelete has
  * Spec: Snallians can restore a snall they have deleted, until it is purged.
* Feature: purgeDeleted has
  * Spec: The text of a deleted snall, and each earlier version of an edited snall, is removed for good after a number of days, normally 30. What remains of a deleted snall is who wrote it and when.
  * Spec: Snallians are told before they delete how long the text is kept, and that it is gone from the backups within 90 days.
  * Why: Snallians can change their minds and an unkind snall can still be flagged, but what people delete is not kept forever.
  * Comment: Until then a snallorator can see a deleted snall or an earlier version only if it has been flagged. A flagged snall is kept until the matter is closed.
* Feature: flagSnall has
  * Spec: A Snallian can flag an unkind snall, and it is then shown to a snallorator.
  * Spec: The right to see flagged snalls does not give the right to see anything else in a channel.
  * Spec: Someone who has a flagged snall cannot change their userid or name until the matter is closed, but for at most 14 days if no snallorator has looked at it. They are told why, but not who flagged it.
  * Why: The others in the channel should recognize the person while the matter is open. The limit is there so that nobody can lock the userid of someone else by flagging again and again.
  * Comment: A flagged snall can be kept longer than other deleted snalls, see Feature: purgeDeleted. When this is built, the text that is shown before deleting and the end-user agreement have to say so.
  * Comment: To be balanced: a snallorator has to see enough to help, but as little as possible of what was meant for others. See req-20270101-1534-kindnessOrPrivacy.md in req/open.
* Feature: endToEndEncryption has
  * Spec: The server cannot read the content of snalls.
  * Comment: To be balanced: it becomes harder to help when someone is unkind, since only the members can show what was written. See req-20270101-1534-kindnessOrPrivacy.md in req/open.

* Feature: familyChannel helps Goal: stayInTouch
* Feature: savedHistory helps Goal: stayInTouch
* Feature: scrollHistory helps Goal: stayInTouch
* Feature: jumpToDate helps Goal: stayInTouch
* Feature: copySnall helps
  * Goal: stayInTouch
  * Goal: decideOverOwnWords
* Feature: replySnall helps
  * Goal: stayInTouch
  * Goal: easyToUse
* Feature: poll helps Goal: stayInTouch
* Feature: reactions helps
  * Goal: kindness
  * Goal: stayInTouch
* Feature: tagSnallian helps
  * Goal: stayInTouch
  * Goal: kindness
* Feature: undoDelete helps
  * Goal: kindness
  * Goal: decideOverOwnWords
* Feature: earlierVersions helps
  * Goal: kindness
  * Goal: decideOverOwnWords
* Feature: editSnall helps Goal: decideOverOwnWords
* Feature: deleteSnall helps Goal: decideOverOwnWords
* Feature: purgeDeleted helps
  * Goal: lawfulPersonalData
  * Goal: decideOverOwnWords
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: flagSnall helps Goal: kindness
* Feature: flagSnall hurts Goal: privacy
* Feature: endToEndEncryption helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: endToEndEncryption hurts Goal: kindness
* Feature: familyChannel requires Feature: clientKey
* Feature: savedHistory requires Feature: familyChannel
* Feature: scrollHistory requires Feature: savedHistory
* Feature: jumpToDate requires Feature: scrollHistory
* Feature: replySnall requires Feature: familyChannel
* Feature: reactions requires Feature: familyChannel
* Feature: poll requires Feature: familyChannel
* Feature: tagSnallian requires
  * Feature: familyChannel
  * Feature: userId
* Feature: undoDelete requires Feature: deleteSnall
* Feature: earlierVersions requires Feature: editSnall
* Feature: purgeDeleted requires
  * Feature: editSnall
  * Feature: deleteSnall
  * Feature: configurePurge

## Channels and roles

* Feature: channelTree has
  * Spec: Channels are leaves in a tree, the Snallo Tree. Each leaf has a path, such as /snallian/alma/family, where the names before the last one are branches. A leaf has nothing below it.
  * Spec: The names in a path are written with the letters a-z, digits, underscores and hyphens, so that a path works as a link in a web browser. A name does not begin or end with a hyphen.
  * Spec: The top branches are /snallian for what belongs to a Snallian, /open for what everyone can read, and /snallo for talking about snallo itself. There are also top branches for groups, see Feature: topBranch.
  * Spec: The path of a branch opens a leaf in it. For the branch of a Snallian that is the leaf called me.
  * Comment: This is how it works until Feature: branchesAndLeaves is built.
* Feature: branchesAndLeaves has
  * Spec: A branch is like a directory, and a leaf is like a file. Every branch can have both leaves and other branches in it, and nothing can be below a leaf.
  * Spec: The name of a leaf is an ordinary name, a dot and a type that snallo knows, such as shopping-20270112.todo. The name of a branch never has a dot, and no leaf is directly under /.
  * Spec: There is at most one channel in a branch, and it is always called snalls.channel. The path of a branch with a channel shows the channel, and the path of a branch without one shows its content.
  * Spec: What was a channel before is a branch with a channel in it, with the same path, snalls and members as before.
  * Spec: When a branch gets another name, everything below it follows, and the earlier paths still lead there.
  * Why: There is one simple idea for the whole tree, which many know from files. A group can have branches for different things, and a to-do list beside the channel.
  * Comment: See req-20270102-1504-branchesLikeDirectories.md in req/closed.
* Feature: branchMembers has
  * Spec: Members belong to the branch. All leaves in it are shared by the same people, so that one invitation is enough for all of them.
  * Spec: A branch is closed upwards: nobody gets in by being a member or the owner of the branch above.
  * Comment: Where other features speak of the members, the owner, the name or an invitation of a channel, it is those of its branch when this is built.
  * Why: Nothing should be seen by mistake, such as /friends/present-for-bo.
* Feature: newLeaf has
  * Spec: There is one choice for everything that can be created, called New leaf (Nytt löv). The Snallian chooses the type in plain words, such as a channel, and a line below says what a leaf can be.
  * Spec: Leaves are created in the branch that is shown. But if it already has a channel, a new channel gets a new branch of its own.
  * Spec: Branches that are missing on the way are created too. snallo then asks first, says which ones are new, and if there already is one with almost the same name that the Snallian may see.
  * Comment: Branches have to be counted in the limit for how much one Snallian can own. See Quality: limitsAgainstMisuse.
  * Spec: The Snallian has to own the last branch on the way that already exists, and owns all that is new. Top branches are never created like this.
  * Spec: Someone who may not create anything there gets the same answer whether the branch exists or not.
  * Why: A typing error would otherwise give a branch that nobody wants, and it should not be possible to find Private branches by guessing.
* Feature: showContent has
  * Spec: A Snallian can see what is in a branch: its channel first, with the number of unread snalls, and then other leaves and branches, and when each of them was created.
  * Spec: Only what the Snallian may see is shown. Nothing tells that there is something more.
* Feature: topBranch has
  * Spec: A Snallian can ask those who run snallo for a new top branch for a group, such as /friends, and becomes the owner of it if they say yes. What is in it is private.
  * Spec: Those who run snallo can list the top branches and their owners, give a branch to a new owner, and take back a branch that has nothing in it.
  * Why: If the first one to ask always got a name, a few people could take all the good ones.
  * Comment: Asked for by mail for now. Later a snallord can also say yes.
* Feature: channelOwner has
  * Spec: Snallians can create channels in their own branch, /snallian/userid, and in top branches that they have been given, and own what they create. An invitation belongs to a channel, and is given by an owner or by someone whose role has the right to invite.
* Feature: renameChannel has
  * Spec: An owner can change the name of a channel, within the same branch. Snalls, members and invitations stay with it.
  * Spec: Earlier paths of a channel still lead to it, and nothing else can be created there. The channel can get an earlier name back.
  * Spec: It is written in the channel who changed the name, and from what to what.
  * Why: Someone who has saved a link or a bookmark should never come to another channel than before.
  * Comment: Later a channel could also be moved to another branch, but never from a Private place to an Open one. See Feature: channelKinds.
* Feature: meChannel has
  * Spec: Every Snallian has a channel of their own from the start, /snallian/userid/me, to write notes to themselves in. Nobody else can be invited to it, not even later.
  * Spec: At the top of the channel it always says that it is for one's own notes, such as things to remember, and that it is meant to have only one member.
  * Why: There is somewhere to write before anyone else has been invited, and a mistake cannot show old notes to someone else.
* Feature: helpChannel has
  * Spec: In /snallo/help all Snallians can read and write, to ask for help and to help each other.
* Feature: choosePlace has
  * Spec: The path of the leaf that is shown can be seen at the top. When it is clicked, the leaves where the Snallian is a member and those in /snallo are shown, and the Snallian can choose another.
  * Spec: The path is also the address in the web browser. A leaf that the Snallian may not see gets the same answer as one that does not exist.
  * Spec: That answer also says which Snallian the user is in this web browser, with name and userid, but never whose the address is.
  * Why: The founder was one Snallian in one web browser and another in the next, and was surprised not to see a channel there.
  * Spec: It says "Go to:" to the left of the path.
  * Why: The first tester did not see that the path is a button for changing channel.
* Feature: goToField has
  * Spec: The path at the top is a field, where a Snallian can write where to go. A list shows what matches, and what was written is completed from it.
  * Spec: It matches any part of a path, and also the names and userids of Snallians one can snall directly.
  * Spec: Before anything is written, the list has one group for everything with something unread, and then one for each type, such as Channels and People (direct messages). On a phone the first tap shows the list, without the keyboard covering it.
  * Spec: When something has been written there are no groups, but one list with the best match first and an icon for the type. A path that ends with / gives what is in that branch.
  * Spec: If nothing has that path, and the Snallian may create it, the last choice is to create it: a branch with a channel, or another leaf if the name ends with its type. See Feature: newLeaf.
  * Comment: Since the type is a part of the name, writing .todo shows all to-do lists.
  * Why: It is quick also when there are many channels. It takes the place of the list in Feature: choosePlace.
* Feature: mainMenu has
  * Spec: Everything that can be done in snallo is found in one menu with submenus, and never more than two levels.
  * Spec: Where there is a command in Linux that does the same, it is shown in grey to the right, like a keyboard shortcut, such as ls for Show content.
  * Comment: To be tried with someone who does not know Linux. Go to is like cd, but is not in the menu, since the field is always at the top.
  * Why: There will be more and more functions, and they need a place without making the rest crowded.
  * Comment: What is hidden in a menu is used less. See Quality: commonThingsNear.
* Feature: unreadSnalls has
  * Spec: When there are unread snalls in another channel than the one that is shown, there is a dot at the path at the top. The same dot and the number of unread snalls are shown at each channel when the Snallian chooses where to go, and the title of the web page has the number of all unread snalls.
  * Spec: A snall is read when it has been shown in a window that the Snallian is using, on any client. What is read on one client is read on all of them.
  * Spec: Nobody else can see how far a Snallian has read.
  * Spec: For someone who is new in a channel, what was written there before does not count as unread.
  * Why: With several channels it is easy to miss that someone has written. That others cannot see what has been read means that nobody has to feel hurried to answer.
* Feature: markUnread has
  * Spec: A Snallian can choose "mark as unread" in a menu at a snall. That snall and those after it are then unread, on all the Snallian's clients.
* Feature: notifyNewSnall has
  * Spec: A Snallian can choose, on each client, to get a notification from the device when there is a new snall, also when snallo is not open there or is behind something else.
  * Spec: There is no notification about one's own snalls, or about a channel that one is looking at.
  * Spec: A notification only says that there is a new snall, and never what it says, who wrote it or in which channel.
  * Why: People miss snalls if they have to open snallo to see if there is something new.
  * Comment: First for Android, Windows and Ubuntu. The same standard is used in all web browsers. On a computer the web browser usually has to be running, which is not tried yet.
  * Comment: Was named notifyWhenClosed until 2027-01-02.
  * Spec: If the snall has been read on any client within a few seconds, there is no notification. There is at least a minute between two notifications, and a new one replaces the one before.
  * Spec: A tap on the notification goes to where snallo is already open, if it is. Otherwise snallo is opened.
  * Comment: Web browsers get them by way of servers of Apple, Google, Mozilla or Microsoft. See Quality: dataOnlyForSnallo.
  * Comment: In Firefox on Android it can take some minutes when the phone is not used. The first one took about two.
* Feature: notifyOnIPhone has
  * Spec: Notifications can also be used on an iPhone, when snallo has been put on the home screen and is opened from there.
  * Comment: An iPhone only allows notifications for a page on the home screen. Such a page may have a storage of its own, and then needs a link of its own. To be tried on a real iPhone first.
* Feature: channelKinds has
  * Spec: The path tells if a channel is Open or Private: everything in /open is Open, and everything in /snallian and in the top branches of groups is Private. Only its members can see that a Private channel exists and read it. An Open channel can be found and read by everyone who has an account.
  * Spec: A Private channel can never be moved to /open, since people have written in it for its members only.
  * Spec: Each Snallian has a channel /open/userid/snalls, where only that Snallian can write. Where someone writes in an Open channel, it says that everyone can read it.
  * Why: Everyone who reads has accepted the end-user agreement, and it is harder for AI bots to train on what people write.
  * Comment: The same goes for blogs and other leaves. To be decided: who can write in other Open channels.
* Feature: namedRoles has
  * Spec: An owner can create roles for a branch, name them, and choose the rights of each role. A member has the rights of the roles that the member has been given.
  * Spec: A branch always has an owner, and the rights of an owner cannot be removed by changing a role.
  * Comment: The rights are listed in Design: oneRuleForRights.
* Feature: directMessage has
  * Spec: Two Snallians can snall each other directly, in a linked channel: one single leaf that each of them sees under their own branch. For Alma it is /snallian/alma/dm/bo, and for Bo it is /snallian/bo/dm/alma.
  * Spec: One of them asks, and the other answers yes or no. Nobody can write before the answer is yes. The question has no text of its own, only the name of the one who asks.
  * Spec: The one who gets a no is not told, and sees only that there is no answer yet. The one who said no can ask later, but the other cannot ask again.
  * Spec: If both have asked, it is a yes, also if one of them has said no before. Otherwise the other could see that there was a no.
  * Spec: There is a limit for how many questions without an answer a Snallian can have at the same time.
  * Spec: Both own the channel, and nobody else can ever be invited to it.
  * Spec: A Snallian can ask by choosing a name in the list of members, without knowing the userid.
  * Spec: Until there is end-to-end encryption, snallo tells the one who is asked that whoever runs the server can read direct messages too.
  * Why: A stranger could otherwise write something unkind in the question, or ask again and again. And it must be easy to say no.
  * Spec: Either of the two can close the channel. Both can then still read it, but nobody can write. Each of them can only undo their own closing. In a closed channel Snallians can still delete their own snalls, but not edit them.
  * Comment: Asked for by the founder, who also decided how a direct channel is closed.

* Feature: channelTree helps Goal: stayInTouch
* Feature: branchesAndLeaves helps
  * Goal: stayInTouch
  * Goal: easyToUse
* Feature: branchMembers helps
  * Goal: easyToUse
  * Goal: privacy
* Feature: newLeaf helps Goal: easyToUse
* Feature: showContent helps Goal: easyToUse
* Feature: topBranch helps Goal: kindness
* Feature: channelOwner helps Goal: kindness
* Feature: renameChannel helps Goal: stayInTouch
* Feature: meChannel helps Goal: easyToJoin
* Feature: helpChannel helps
  * Goal: easyToJoin
  * Goal: kindness
* Feature: choosePlace helps Goal: stayInTouch
* Feature: goToField helps
  * Goal: easyToUse
  * Goal: stayInTouch
* Feature: mainMenu helps Goal: easyToUse
* Feature: unreadSnalls helps
  * Goal: stayInTouch
  * Goal: kindness
* Feature: markUnread helps Goal: stayInTouch
* Feature: notifyNewSnall helps Goal: stayInTouch
* Feature: notifyOnIPhone helps Goal: stayInTouch
* Feature: homeScreenHelp helps Feature: notifyOnIPhone
* Feature: channelKinds helps
  * Goal: stayInTouch
  * Goal: privacy
* Feature: directMessage helps
  * Goal: stayInTouch
  * Goal: kindness
* Feature: namedRoles helps
  * Goal: kindness
  * Goal: privacy
* Feature: channelTree requires Feature: userId
* Feature: topBranch requires Feature: channelTree
* Feature: channelOwner requires
  * Feature: inviteLink
  * Feature: channelTree
* Feature: renameChannel requires Feature: channelOwner
* Feature: meChannel requires Feature: channelTree
* Feature: helpChannel requires Feature: channelTree
* Feature: choosePlace requires Feature: channelTree
* Feature: branchesAndLeaves requires Feature: channelTree
* Feature: branchMembers requires Feature: branchesAndLeaves
* Feature: newLeaf requires Feature: branchesAndLeaves
* Feature: showContent requires Feature: branchesAndLeaves
* Feature: goToField requires
  * Feature: choosePlace
  * Feature: branchesAndLeaves
  * Feature: newLeaf
* Feature: mainMenu requires Feature: webClient
* Feature: unreadSnalls requires Feature: choosePlace
* Feature: markUnread requires Feature: unreadSnalls
* Feature: notifyNewSnall requires
  * Feature: unreadSnalls
  * Feature: openOffline
* Feature: notifyOnIPhone requires Feature: notifyNewSnall
* Feature: channelKinds requires Feature: channelTree
* Feature: directMessage requires Feature: channelTree
* Feature: namedRoles requires
  * Feature: channelOwner
  * Feature: pathRoles
* Feature: privateChannels requires Feature: channelKinds

## Agreement and consequences

What the end-user agreement needs, together with features in other sections. The draft is at
[snallo.org](https://snallo.org/#agreement), and [ROADMAP](ROADMAP.md) lists all features it depends on.

* Feature: acceptAgreement has
  * Spec: A person reads the end-user agreement and accepts it before joining. snallo saves which version was accepted and when.
  * Spec: Snallians are shown a new version before it applies, and can leave if they do not accept it.
* Feature: confirmAge has
  * Spec: Someone who joins has to tick a box that says: I am at least 13 years old. It is not ticked from the beginning. snallo saves only that it was ticked and when, and not the age.
  * Why: In Sweden, children can consent to online services themselves from the age of 13. A simple statement can be enough when the risk is low, and checking identity documents would mean that more personal data is handled.
  * Comment: If there is reason to doubt the answer, an admin has to look into it.
  * Spec: Those who joined before this was built are asked once.
  * Comment: The founder has decided that nobody younger can join for now, since the consent of a parent would have to be checked in some way.
  * Comment: A Swedish law with an age limit for some online platforms has been proposed, from 2028. See SOU 2026:35. To be followed.
  * Comment: Built in v0.3.11. Those who joined before are asked each time they open snallo until they answer, and can choose Not now. To be decided: what happens with someone who never answers, or who is too young.
* Feature: announceToAll has
  * Spec: An admin can send an announcement to all Snallians, for example that the agreement will change or that something has happened to their data.
* Feature: exportOwnData has
  * Spec: Snallians can get a copy of everything they have written and of what snallo has saved about them, in a format that both people and programs can read.
* Feature: leaveSnallo has
  * Spec: Snallians can leave snallo and have their account deleted. What identifies them is purged after the same number of days as deleted snalls.
  * Comment: To be decided: if the snalls of someone who has left are deleted too, or stay without a name.
* Feature: warnSnallian has
  * Spec: A snallorator can give a Snallian a warning for unkind behaviour. The Snallian is told why, and which snall it is about.
* Feature: banSnallian has
  * Spec: A Snallian who goes on with unkind behaviour can be banned from a channel, or from all of snallo. The Snallian is told why, and can still get a copy of their data.
  * Comment: To be decided: who may ban from all of snallo, for how long, and what it means for the inviter.
* Feature: askForReview has
  * Spec: A Snallian who has been warned or banned can ask for it to be looked at again, by someone other than the one who decided.
* Feature: withdrawClient has
  * Spec: Snallians can see their own clients, and withdraw the key of one that is lost, stolen or no longer used.

* Feature: acceptAgreement helps
  * Goal: kindness
  * Goal: trustedByUsers
* Feature: confirmAge helps Goal: lawfulPersonalData
* Feature: announceToAll helps
  * Goal: trustedByUsers
  * Goal: lawfulPersonalData
* Feature: exportOwnData helps
  * Goal: lawfulPersonalData
  * Goal: trustedByUsers
  * Goal: decideOverOwnWords
* Feature: leaveSnallo helps
  * Goal: lawfulPersonalData
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: warnSnallian helps Goal: kindness
* Feature: banSnallian helps Goal: kindness
* Feature: askForReview helps
  * Goal: kindness
  * Goal: trustedByUsers
* Feature: withdrawClient helps Goal: privacy
* Feature: warnSnallian requires Feature: flagSnall
* Feature: banSnallian requires Feature: warnSnallian
* Feature: askForReview requires Feature: warnSnallian
* Feature: leaveSnallo requires Feature: configurePurge
* Feature: confirmAge requires Feature: inviteLink
* Feature: withdrawClient requires Feature: clientKey

## Snallians and access

* Feature: inviteLink has
  * Spec: An owner can create an invitation link to a channel for a named person. The link works once, within 7 days. Someone who is new to snallo joins both snallo and the channel, and someone who already is a Snallian joins the channel.
  * Spec: The person who runs the server can create a link for someone who joins without being invited to a channel, such as the first Snallian.
* Feature: simpleJoin has
  * Spec: The page for someone who is new says in one sentence what snallo is, who the inviter is, and the name of the channel instead of its path.
  * Spec: It asks for one thing at a time. First only the name, and the suggested userid is shown on a line of its own with a button for changing it.
  * Spec: It says that the userid can be changed later, so that nobody has to worry about finding a perfect one.
  * Why: Testers found it a bit difficult to join. They met a technical question, a path and a choice that could not be undone before they knew what snallo is.
  * Comment: Built in v0.3.9. Someone whose name cannot give a userid, such as one in another alphabet, is asked to choose one.
* Feature: avoidDoubleAccounts has
  * Spec: The page for someone who is new asks if the person already is on snallo, and then shows how to add a client instead. The link is not used up by that, and can be used afterwards to join the channel.
  * Why: Someone who uses snallo on a phone and opens a link for a group on a computer could otherwise become one more Snallian by mistake, which is confusing for everyone.
  * Comment: Built in v0.3.10. Someone who has no client left is led to the way back with a mail address.
  * Comment: It is about mistakes. Someone who wants to be more than one Snallian does it with Feature: switchUser.
* Feature: warnInsideApp has
  * Spec: When snallo can tell that a link has opened inside another app, such as a chat, it says so clearly before the button for joining, and how to open the link in the usual web browser.
  * Spec: Otherwise there is only a short line about it, at the bottom of the page.
  * Why: Most people cannot answer a question about which web browser they are in, and it was the first thing they met.
  * Comment: Not all such web browsers can be recognized. It has to be tried on real phones. Until it is built, everyone gets the longer text.
* Feature: greetNewSnallian has
  * Spec: Someone who has just joined sees a short greeting in the channel, about putting snallo on the home screen and using it in more clients. Nobody else sees it, and it can be closed.
* Feature: homeScreenHelp has
  * Spec: The help tells how to put snallo on the home screen of a phone, with advice for the web browser that is used. Where the web browser allows it, there is a button that does it.
  * Comment: An iPhone never lets a page ask. An icon there may open without the key, and the advice then has to say how to get in.
  * Comment: In Swedish, Firefox on Android calls it "Lägg till app på startskärmen".
* Feature: switchUser has
  * Spec: A person can be more than one Snallian, for example one for studies, one for work and one for gaming, and change between them in the same client. Each of them has its own userid, channels and memberships, like any other Snallian.
  * Spec: It is done on purpose: a Snallian chooses to create one more user, and does not need an invitation from anyone else for that. There is a limit, to begin with 5 for each person.
  * Spec: Other Snallians are not told that it is the same person. snallo knows it, and says so when the user is created.
  * Spec: The consequences of unkind behaviour are for the person, so someone who is banned cannot go on as another user.
  * Spec: The person can see if there is something unread for another of the users.
  * Why: People do not want to mix their identities. Students have said that they do not want to use the one they have for gaming in their studies. It is also useful for testing.
  * Spec: Where one writes, it is always shown which user one is, with the name and a colour of its own for each user. Only the person sees the colour.
  * Spec: What has been written but not sent belongs to the user who wrote it. It is never shown to, or sent by, another user of the same person.
  * Why: The greatest risk is to write as the wrong user, which can show others that it is the same person. An example: someone begins to write as the one they have for gaming, and changes to the one for studies in the same channel.
  * Spec: Someone who adds a client chooses which users it gets, and only the present one is chosen from the start. A computer at work does not get the user for gaming by mistake.
  * Spec: Someone who has several users and opens an invitation is asked which of them should join.
  * Spec: Limits against misuse are for the person, and a person has one vote in a poll. Someone who has voted as another user is told so, and nobody else is.
  * Spec: The mail addresses and the recovery code are for the person, and give all the users back.
  * Spec: Two Snallians who already exist can be joined to one person, by someone who shows that they have both.
  * Example: A student who has used two profiles in the web browser, with an invitation for each, can join them afterwards.
  * Comment: The client has one key for each user. See Design: personApart.
  * Comment: To be balanced: privacy towards others, and that it must be possible to act on unkind behaviour. What a snallorator may know is a question in req-20270101-1534-kindnessOrPrivacy.md in req/open.
* Feature: logOut has
  * Spec: A Snallian can log out from a client. Its key is then removed, both from the client and from the server, and nothing that was written is left in the client.
  * Spec: Someone who has no other client, mail address or recovery code is warned before logging out, since there is then no way back in on their own.
  * Why: Someone may have used a computer that belongs to someone else.
* Feature: pasteLink has
  * Spec: Someone who is not signed in can paste a link on the first page, also with other text around it. It then works as if it had been opened there.
  * Spec: Someone who opens a link can copy it there without using it up, in case it opened inside another app. See Feature: warnInsideApp.
  * Why: The first tester tapped a link in a chat on an iPhone. It opened in the web browser of that app, and was used up there. A page on the home screen may have no address bar to paste a link in.
* Feature: shortCode has
  * Spec: The code in every invitation link, also for a group, for one more client and in a mail, is so short that a person can write it by hand, such as A1XB-2D7K-X0Q9.
  * Spec: Someone who is not signed in can write only the code on the first page, in the same field as in Feature: pasteLink. Where a link is shown, the code can also be read on its own.
  * Spec: Small and capital letters are the same, and hyphens and spaces can be left out. The letter O is read as 0, and I and L as 1.
  * Spec: Links that were created before this was built work until they are too old.
  * Why: It is not always possible to copy and paste between two devices, for example when adding a client on a computer that has nothing in common with the phone.
* Feature: inviteGroup has
  * Spec: An owner can create one link that many can use to join a channel. The owner chooses how many can join with it, at most 100, and it works for 7 days.
  * Spec: The owner sees how many have joined with the link, and can see the link again and close it at any time. There is at most one such link for each channel.
  * Spec: A member who opens the link again does not count as one more.
  * Why: To invite a group of friends with one mail.
  * Comment: Whoever gets hold of the link can join, so the owner is told not to put it on a web page.
  * Comment: To be balanced: it is easier to invite many, but the inviter knows less about who joins. That is why there are limits for how many and for how long.
* Feature: userId has
  * Spec: A person who joins snallo chooses a userid that nobody else has or has had, and a name that is shown. The userid is written with the letters a-z, digits and underscores. It cannot have hyphens, since two userids could then be mistaken for each other.
  * Spec: snallo suggests a userid from the name, such as firstnamelastname. If it is taken, the next free number is added to it. The suggestion follows the name until the person changes the userid, and can be brought back with a button.
  * Spec: snallo also suggests a short one, with the first letter of the first and the last name and two digits, such as br01. When there are no more of them, it has two letters of each name and three digits, such as bjre001.
  * Spec: The person is told that all Snallians can see both, that the idea is to use real names but that an invented one is fine if there is a reason, and that both can be changed later.
  * Spec: Some userids cannot be chosen, since they could be mistaken for snallo itself, such as admin and snallorator.
  * Comment: The userid can be changed later, and also the name, see Feature: changeUserId and Feature: changeName.
  * Comment: The founder has decided that there is no separate short name or nickname. A name and a userid are enough, and more would make it harder to join.
* Feature: changeUserId has
  * Spec: Snallians can change their userid to another one that nobody else has or has had. The rules are the same as when joining.
  * Spec: Channels, members, snalls and clients stay as they are. Paths with the earlier userid still lead to the same places.
  * Spec: The earlier userid is never given to anyone else, but the Snallian can take it back.
  * Why: It is not easy to choose the right one when joining, before having seen how it is used. People may also change their name.
  * Spec: There has to be some time between two changes, see Feature: configureUserIdChange. The first one can be made right after joining.
  * Spec: It is written in the channels where the Snallian is a member who changed userid, and from what to what.
  * Spec: It is not written in a direct channel that someone has closed, since that would be something unread from a person they do not want to hear from.
  * Spec: The earlier userid is not shown anywhere else. The Snallian is told before the change that it will be seen in the channels.
  * Comment: To be balanced: someone who has been unkind could use it to avoid being recognized.
  * Comment: The founder has decided that someone who has a flagged snall has to wait, see Feature: flagSnall. It is built together with flagging. Until then, the change is written in the channels, and there has to be some time between two changes.
  * Comment: How it is built is described in req-20270101-2137-changeUserId.md in req/closed.
* Feature: changeName has
  * Spec: Snallians can change the name that others see, in the same place as the userid. The rules are the same as when joining.
  * Spec: It is written in the channels in the same way as a new userid.
  * Why: Someone who changes one of them often wants to change both.
  * Spec: There has to be as long between two changes of the name as between two changes of the userid, see Feature: configureUserIdChange. They are counted separately, and the first one can be made at once.
  * Why: Otherwise someone could fill the channels with lines about new names.
* Feature: showOwnId has
  * Spec: Snallians can see their own identifier, and copy it. It is random, never changes, and cannot be edited.
  * Why: It shows for certain which Snallian it is, for example when someone asks for help after having changed both name and userid.
* Feature: inviteStatus has
  * Spec: An inviter can see which invitation links have been used and by whom, and can withdraw a link that has not been used.
* Feature: clientKey has
  * Spec: Each client has its own key, which is tied to a Snallian. There are no passwords.
* Feature: addClient has
  * Spec: A Snallian can create an invitation link for one more client of their own. The person who runs the server can do it for someone who has lost the only client.
  * Spec: All clients of a Snallian are told when one more has been added, also those that were closed then. The Snallian can see how many there are, and when the latest was added.
  * Comment: There is no button for helping someone else, since the link gives access to the private channels of someone else. See Feature: privateChannels.
* Feature: adminLinkSeen has
  * Spec: When the person who runs the server creates a link for one more client of a Snallian, all clients of that Snallian are told right away that snallo has done it, also those that are closed then.
  * Spec: Such a link works once, within an hour. It is saved that it was created by the person who runs the server, and when.
  * Why: Whoever has the link gets in as the Snallian. It should not be possible to do that by mistake, or without the Snallian knowing.
  * Comment: Not built yet. Today the link works for 7 days, and the Snallian is told only when it has been used.
* Feature: mailAddress has
  * Spec: A Snallian can tell snallo a mail address, and shows that it is the right one with a code that is sent there. It is not required, and can be removed at any time.
  * Spec: The address is only used for getting back in. Other Snallians cannot see it. The Snallian is told that whoever runs the server can see it, and that whoever can read the mail can get in.
  * Spec: Nobody is asked for a mail address when joining. See Feature: remindWayBack.
  * Comment: To be balanced: the address makes it possible to get back in, but it is also something more that snallo knows. That is why it is not required.
* Feature: severalMailAddresses has
  * Spec: A Snallian can have up to 3 mail addresses. A link for getting back in can be sent to any of the confirmed ones.
  * Spec: An address is saved as soon as the Snallian has added it, and is marked as not confirmed until the code has been written. It is still there when the settings have been closed, and a new code can be asked for.
  * Spec: An address that is not confirmed is never used for getting back in, and only codes are sent to it. It is removed after 30 days.
  * Spec: All clients of the Snallian are told when an address is added, confirmed or removed.
  * Why: With only one address, someone who loses both the clients and the mail account cannot get back in. An address that is not confirmed may have a typing error and belong to someone else, so it is not kept for long.
* Feature: wayBack has
  * Spec: Someone who has lost all clients can write the address on the first page, and gets a link by mail that works once within an hour.
  * Spec: The answer is the same whether snallo knows the address or not, and only a few mails are sent to the same address in a day.
  * Why: Phones are lost, and web browsers can be emptied. The person who runs the server should not have to help every time.
* Feature: recoveryCode has
  * Spec: A Snallian can create a recovery code, to print or keep in a safe place. Someone who has lost all clients writes it on the first page of snallo and gets in again.
  * Spec: There is one code at a time, so long that it cannot be guessed. It works once, and then the Snallian is offered a new one.
  * Spec: It is written in the same way as in Feature: shortCode, but is longer, since it works without a limit in time. See Design: writableCodes.
  * Spec: A new code starts to work, and the one before stops working, when the Snallian has shown that the new one is saved, for example by writing the last characters of it.
  * Why: Otherwise someone could create a new code, close the page without saving it, and be left with a printed code that does not work.
  * Spec: The server saves only a hash of the code. All clients of the Snallian are told when a code is created or used.
  * Spec: A Snallian can have a mail address, a recovery code, both or none of them.
  * Why: It works without giving snallo a mail address, and without a mail provider.
  * Spec: A code works until it has been used or replaced, however old it is. After a time the Snallian is reminded to replace it, see Feature: configureRecoveryCode and Feature: remindWayBack.
  * Why: A code that is printed should work on the day when it is needed. To replace it now and then makes it harder to use an old one that somebody has found.
  * Spec: The web browser can offer to save the code among its passwords, when it is created and when it is used. When the code has been used or replaced, the new one is saved there instead.
  * Why: "Refresh Firefox" removes the key but keeps the passwords, and passwords can be synchronized between the computers of the Snallian. It happened to the founder on 2027-01-02, who got in again by mail.
  * Comment: To be tried in each web browser: that it offers to save the code, and does not keep an old one. Whoever can read the passwords in the web browser can then get in, which the Snallian has to be told.
  * Comment: To be balanced: whoever finds the code can get in as the Snallian, who has to be told that.
* Feature: remindWayBack has
  * Spec: A Snallian who has neither a mail address nor a recovery code sees a dot at the button for the menu, and then at the empty field for the mail address. It does not look like the dot for unread snalls.
  * Spec: There it says that someone who loses all clients cannot get in again on their own, and that a mail address or a recovery code helps.
  * Spec: The dot goes away when the Snallian has one of them, or has answered that it is fine without.
  * Comment: Built in two steps, decided by the founder on 2027-01-02. First only for the mail address, with the dot at the button for the settings until there is a menu. What is said here about a recovery code is added together with Feature: recoveryCode.
  * Comment: The first step is built in v0.3.8. The dot is a ring, so that it also looks different without colours. The answer that it is fine without is only kept in the web browser, so each client asks once.
  * Spec: The same dot is shown when it is time to replace a recovery code, and then at the recovery code. It goes away when the Snallian has a new code, or has answered that the old one is kept. Then it comes back after as many days again.
  * Why: Joining should be easy, so this is not asked then. But it should not come as a surprise when a phone is lost, or when the web browser has been reset and the key is gone.
* Feature: todoList has
  * Spec: A place in the tree can be a shared to-do list, where Snallians add items and mark them as done.
  * Comment: An idea.
* Feature: blog has
  * Spec: A place in the tree can be a blog, where some Snallians write longer posts and others can read and comment.
  * Comment: An idea.
* Feature: pathRoles has
  * Spec: A Snallian has roles in a branch. They apply further down only in branches that their owner has opened, so that they inherit from the branch above. A branch is closed from the start.
* Feature: privateChannels has
  * Spec: The person who runs snallo has no role that gives access to the private channels of others.
  * Comment: Until there is end-to-end encryption, whoever runs the server can still get in by technical means: by reading the files, or with a link for one more client. See Feature: adminLinkSeen.

* Feature: inviteLink helps
  * Goal: easyToJoin
  * Goal: kindness
* Feature: simpleJoin helps Goal: easyToJoin
* Feature: avoidDoubleAccounts helps Goal: easyToJoin
* Feature: warnInsideApp helps Goal: easyToJoin
* Feature: greetNewSnallian helps
  * Goal: easyToJoin
  * Goal: easyToUse
* Feature: homeScreenHelp helps
  * Goal: easyToUse
  * Goal: stayInTouch
* Feature: switchUser helps
  * Goal: useItYourWay
  * Goal: privacy
* Feature: switchUser hurts Goal: kindness
* Feature: logOut helps
  * Goal: privacy
  * Goal: useItYourWay
* Feature: pasteLink helps Goal: easyToJoin
* Feature: shortCode helps
  * Goal: easyToJoin
  * Goal: easyToUse
* Feature: inviteGroup helps Goal: easyToJoin
* Feature: inviteGroup hurts Goal: kindness
* Feature: userId helps
  * Goal: easyToJoin
  * Goal: kindness
* Feature: changeUserId helps Goal: easyToJoin
* Feature: changeUserId hurts Goal: kindness
* Feature: changeName helps Goal: easyToJoin
* Feature: changeName hurts Goal: kindness
* Feature: showOwnId helps Goal: easyToMaintain
* Feature: inviteStatus helps Goal: kindness
* Feature: clientKey helps Goal: privacy
* Feature: addClient helps Goal: stayInTouch
* Feature: mailAddress helps Goal: stayInTouch
* Feature: mailAddress hurts Goal: privacy
* Feature: severalMailAddresses helps Goal: stayInTouch
* Feature: severalMailAddresses hurts Goal: privacy
* Feature: wayBack helps
  * Goal: stayInTouch
  * Goal: easyToMaintain
* Feature: todoList helps Goal: stayInTouch
* Feature: blog helps Goal: stayInTouch
* Feature: recoveryCode helps
  * Goal: stayInTouch
  * Goal: easyToMaintain
* Feature: recoveryCode hurts Goal: privacy
* Feature: remindWayBack helps
  * Goal: stayInTouch
  * Goal: easyToJoin
* Feature: adminLinkSeen helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: pathRoles helps
  * Goal: kindness
  * Goal: privacy
* Feature: privateChannels helps
  * Goal: privacy
  * Goal: trustedByUsers
* Feature: inviteGroup requires Feature: channelOwner
* Feature: simpleJoin requires
  * Feature: inviteLink
  * Feature: userId
  * Feature: changeUserId
* Feature: avoidDoubleAccounts requires
  * Feature: inviteLink
  * Feature: addClient
* Feature: warnInsideApp requires Feature: pasteLink
* Feature: greetNewSnallian requires
  * Feature: inviteLink
  * Feature: homeScreenHelp
* Feature: homeScreenHelp requires Feature: webClient
* Feature: switchUser requires
  * Feature: clientKey
  * Feature: userId
* Feature: logOut requires Feature: clientKey
* Feature: pasteLink requires Feature: inviteLink
* Feature: shortCode requires Feature: pasteLink
* Feature: userId requires Feature: inviteLink
* Feature: clientKey requires Feature: inviteLink
* Feature: addClient requires Feature: clientKey
* Feature: recoveryCode requires
  * Feature: addClient
  * Feature: configureRecoveryCode
* Feature: severalMailAddresses requires
  * Feature: mailAddress
  * Feature: wayBack
* Feature: remindWayBack requires Feature: mailAddress
* Feature: adminLinkSeen requires Feature: addClient
* Feature: wayBack requires
  * Feature: mailAddress
  * Feature: addClient
* Feature: changeUserId requires
  * Feature: userId
  * Feature: configureUserIdChange
* Feature: showOwnId requires Feature: userId
* Feature: inviteStatus requires Feature: inviteLink
* Feature: todoList requires Feature: channelTree
* Feature: blog requires
  * Feature: channelTree
  * Feature: pathRoles
* Feature: pathRoles requires Feature: channelTree
* Feature: privateChannels requires Feature: pathRoles

## Clients

* Feature: webClient has
  * Spec: snallo can be used in a web browser on phones, tablets and desktop computers. One client adapts to narrow and wide screens.
* Feature: chooseLanguage has
  * Spec: snallo can be used in English and Swedish. It follows the language of the web browser until the user chooses another, and uses English if the language of the web browser is missing.
  * Spec: The user can choose language in the settings, also before joining, and can go back to following the web browser. The choice is kept by the client.
  * Why: People in a family may prefer different languages, and the web browser may be set to a language that its user did not choose.
* Feature: clock24Hours has
  * Spec: Times are shown as HH:MM with 24 hours, such as 14:30, in all languages and whatever the web browser is set to.
  * Why: Many do not know which one of AM and PM is which.
* Feature: chooseClock has
  * Spec: The user can choose in the settings to see times with AM and PM instead. The choice is kept by the client.
  * Why: Some are used to AM and PM.
  * Comment: Can wait until someone asks for it, since each setting makes the settings harder to read.
* Feature: offlineMode has
  * Spec: When the client is not connected it is easy to see: the text at the top is red and bold with a symbol, and the field for writing has a red border. It does not depend on the colour alone.
  * Spec: The text is "Not connected, trying again" (Ej ansluten, försöker igen). It stays the same until the client is connected again, also while it tries. An interruption of a second or so is not shown in red.
  * Spec: New snalls can still be written. They wait in the client, also if the page is closed, and are sent in order when the client is connected again.
  * Spec: A snall that waits has a dashed border, a clock and the text "Not sent yet" (Ej skickat än). It is not red, since that is for a snall that the server has refused, which says "Could not be sent" (Kunde ej skickas).
  * Spec: The client notices at once when the web browser tells that the network is gone.
  * Comment: An interruption is shown in red after about two seconds. They are counted again from when the user comes back to snallo, since a phone often loses the connection while it sleeps and gets it back in a moment.
  * Comment: If the network stops working without the web browser telling it, it can still take almost a minute before the client notices, or about eight seconds if the user writes something.
  * Comment: To change or delete a snall, and to invite someone, still needs a connection.
  * Why: Those who write should know whether others can see it, and be able to go on writing anyway.
* Feature: openOffline has
  * Spec: snallo can be opened, or loaded again, without a connection, in a web browser where it has been used before. The user can go to the channels, see the snalls that are not sent yet, and write new ones.
  * Spec: The client keeps who the user is and which channels there are, but no snalls that have been sent, and no list of members. The path of a direct channel has the userid of the other Snallian, and is kept. Where snalls and members would be, it says that they are shown when the client is connected.
  * Spec: snallo can be installed as an app, where the web browser allows it.
  * Spec: When there is a connection, the newest version is always used. The client does not load itself again for a new version until the server answers.
  * Comment: Earlier snalls could also be kept in the client. That has to be decided first, since others may use the same device.
  * Why: Phones often close web pages, and an icon on the home screen loads the page each time. The founder saw that on 2027-01-02: in flight mode, the web browser only said that it could not connect.
* Feature: newVersion has
  * Spec: When the server has a new version of snallo, the web client loads itself again. Nothing that the user is writing is lost.
  * Spec: The client shows its version, and in the settings also exactly which build it is.
  * Why: Users should not have to know that there is a new version. Someone who reports an error can tell which version it was.
* Feature: terminalClient has
  * Spec: snallo can be used in a terminal.

* Feature: webClient helps
  * Goal: easyToJoin
  * Goal: useItYourWay
* Feature: chooseLanguage helps
  * Goal: easyToJoin
  * Goal: useItYourWay
* Feature: terminalClient helps Goal: useItYourWay
* Feature: clock24Hours helps Goal: easyToUse
* Feature: chooseClock helps Goal: useItYourWay
* Feature: offlineMode helps
  * Goal: stayInTouch
  * Goal: easyToUse
* Feature: openOffline helps Goal: stayInTouch
* Feature: chooseLanguage requires Feature: webClient
* Feature: offlineMode requires Feature: webClient
* Feature: openOffline requires Feature: offlineMode
* Feature: clock24Hours requires Feature: webClient
* Feature: chooseClock requires Feature: clock24Hours
* Feature: newVersion helps Goal: easyToMaintain
* Feature: newVersion requires Feature: webClient

## Configuration

* Feature: configureServer has
  * Spec: An admin can set the web address of snallo, the network address and port it listens on, and the directory where data is stored.
  * Spec: An admin can set how snallo sends mail, and if everyone comes through a proxy. Without a mail server snallo works, but cannot send mail.
  * Why: The same program can be used on a developer's computer and on any server.
* Feature: configurePurge has
  * Spec: An admin can set the number of days that deleted snalls and earlier versions are kept. It is 30 if nothing else is set.
* Feature: configureUserIdChange has
  * Spec: An admin can set how many days there have to be between two changes of a userid. It is 7 if nothing else is set. The same number is used for changes of a name.
  * Why: Each earlier userid is taken for ever, and it is confusing if people change often.
* Feature: configureRecoveryCode has
  * Spec: An admin can set after how many days a Snallian is reminded to replace a recovery code. It is 100 if nothing else is set. The code still works after that.
* Feature: safeConfiguration has
  * Spec: Everything has a default value that suits a developer. If a setting is unknown or has a value that is not allowed, the server does not start, and says which setting is wrong.
  * Why: A misspelled setting should not pass unnoticed.

* Feature: configureServer helps Goal: easyToMaintain
* Feature: configurePurge helps Goal: trustedByUsers
* Feature: configureUserIdChange helps Goal: easyToMaintain
* Feature: configureRecoveryCode helps Goal: privacy
* Feature: safeConfiguration helps Goal: easyToMaintain
* Feature: configurePurge requires Feature: safeConfiguration
* Feature: configureUserIdChange requires Feature: safeConfiguration
* Feature: configureRecoveryCode requires Feature: safeConfiguration
