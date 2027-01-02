# Verifying a person

type: design, for `Feature: switchUser`

**Status: an idea by the founder on 2027-01-02, with comments by an agent. That there is a `Person` apart from its Snallians is decided, see `Design: personApart`. If and how a person is
verified is to be investigated.**

## Proposal

The data model has a `Person`, who can be more than one Snallian. The founder suggests that a person can also have data about verification, and perhaps a mobile phone number.

A sketch by the agent, where the verification is a list that is empty for most people:

```scala
case class Person(id: PersonId, verifications: Seq[Verification])
case class Verification(how: VerifiedBy, at: Millis)
```

The Snallians of a person are kept in a table of their own, and not as a field in `Snallian`, which is sent to others.

## Why

- We need to tell a person from the users that the person has, so that the consequences of unkind behaviour are for the person.
- Someone who is banned should not be able to come back as if they were someone else.

## Questions

1. **What is it for?** To know that it is a human being, that it is the same person as before, or who it is? These need different things, and the last one is the most sensitive.
2. **Is the invitation enough?** Everyone is invited by someone who shares the responsibility, which is already a way of vouching for a person. What does it not solve?
3. **How can it be done?** For example that another Snallian vouches for the person, a code to a mobile phone, or signing in with the account of a school or university.
4. **Is it voluntary, and what does it give?** Does anyone else see it? A mark for verified people could sort people into better and worse, see `Quality: behaviourNotPeople`.

## Comments by the agent

- **Save the result and not the evidence:** how and when someone was verified, but not a copy of a document or an identity number (`Quality: littleIsSaved`).
- **A mobile phone number should wait** until we know what it is needed for. It is personal data that has to be explained (`Quality: personalDataExplained`), and sending codes needs one more
  company that gets to know about Snallians (`Quality: dataOnlyForSnallo`). Numbers are also given to new owners, and one person can have several. It can be added later without changing
  what has been saved.
- A hash of a phone number does not hide it, since there are so few numbers that all of them can be tried.

## Discussion
