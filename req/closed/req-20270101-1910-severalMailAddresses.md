# Several mail addresses, and addresses that are not confirmed yet

type: requirement

## Proposal

Change `Feature: mailAddress`:

1. A Snallian can have more than one mail address. A link for getting back in can be sent to any of the confirmed ones.
2. An address is saved as soon as it is written, and is marked as not confirmed until the code has been written. It is still there
   when the settings are closed and opened again, and a new code can be asked for.
3. An address that is not confirmed is never used for getting back in, and no other mails than the code are sent to it.

## Why

- With only one address, a Snallian who loses both the client and the mail account cannot get back in. That is a single point of failure.
- Today an address that has been written is gone if the settings are closed before the code has been written.
- The code is needed, since whoever can read the mail can get in as the Snallian. An address with a typing error would let someone else in.

## Discussion

- Proposed by the founder on 2027-01-01, after trying v0.2.3 on an iPhone.
- To decide: how many addresses at most, for example 3.
- To decide: an address that is not confirmed may belong to someone else, who has not agreed to anything. Should it be removed by itself after
  some time, for example 30 days?
- All clients should be told when an address is added or removed, since someone who has taken over a client could add an address of their own.
- It should be possible to see that no code has been sent yet, if the limit for mails in a day was reached.
- Related: `Feature: recoveryCode`, which also removes the single point of failure, and without giving snallo an address. `Feature: remindWayBack`.
- On a small phone the field for the address is below the choice of language, and has to be scrolled to. `Feature: mainMenu` gives it a place of its own.

## Decision

Accepted by the founder on 2027-01-01, as `Feature: severalMailAddresses` in v0.4, after the purging in v0.3: at most 3 addresses, and one that is not confirmed is
removed after 30 days.
