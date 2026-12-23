# Contributing

## Policy

This is a first version, and it may change.

- **Requirements, in this repo:** anyone may send a pull request with a proposal or a bug report. The
  [maintainers](MAINTAINERS.md) review it and decide.
- **Code, in [snallo](https://github.com/snallo-org/snallo):** only from maintainers. They are people who use their real
  identity and have been approved by the founder. We are few, and cannot review large amounts of code from people we
  do not know. If you have an idea for the code, describe it here as a proposal.
- **AI agents:** you may use them, but you are responsible for what you send. Read it yourself first, and keep it short.
- **Be kind.**

If your contribution is accepted, you may add your name to [CONTRIBUTORS.md](CONTRIBUTORS.md).

## How to propose something

1. Look in `req/` and `bug/`, also under `closed/`, to see if it is already there.
2. Add **one** file in a pull request, named as below.
3. Keep it short, and write it so that it can be understood on its own.

## File names

| What | File |
|---|---|
| Proposal about a future version | `req/open/req-YYYYMMDD-HHMM-slug.md` |
| Problem in an existing version | `bug/open/bug-YYYYMMDD-HHMM-slug.md` |

- Date and time are in **UTC**: `date -u +%Y%m%d-%H%M`.
- The slug is at most three words in camelCase, for example `req-20261224-0915-muteChannel.md`.
- The name never changes, even if the title does. Refer to it by its full name.

## Template for a proposal

```
# Mute a channel

type: feature

## Proposal
What should be possible, or what should be known?

## Why
Who needs it, and what goal does it help?

## Discussion
```

The type is one of `requirement`, `feature`, `test`, `design` and `domain`.

## Template for a bug

```
# Messages arrive twice

version: the version of snallo, and the browser or device

## What happens

## What should happen

## How to reproduce it

## Discussion
```

Do not include private messages, keys, invitation links or other people's personal data.

## From proposal to decision

- A file in `open/` has no decision yet. A merged pull request means that the proposal is worth discussing,
  not that it is accepted.
- When a proposal is **accepted**, the requirement is written in `prd/` and the file is moved to `req/closed/`,
  in the same pull request.
- When it is **rejected**, the file is moved to `req/closed/`.
- When a bug is fixed or will not be fixed, the file is moved to `bug/closed/`.
- A closed file ends with a section `## Decision`: the outcome, the date and the reason.
