# The field for the userid cannot be emptied

version: v0.2.0, the web client in any web browser

## What happens

Someone who joins snallo writes a name, and gets a userid that is suggested from it. When the person empties the field for the
userid, to write something else, the suggestion comes back at once. The only way to choose another userid is to change the
suggestion without ever emptying the field. A tester said that it was difficult to change it.

## What should happen

- The suggestion follows the name until the person changes the field for the userid. After that, the field can be empty.
- A button, "Use the suggestion", brings the suggestion back.

## How to reproduce it

1. Open an invitation link as someone who is new, and write a name.
2. Select all of the userid and delete it.

## Discussion

- Found by reading the code, after what the tester said, and not tried yet. In `JoinForm.scala` an empty field means that the userid follows
  the name, so there is no difference between a field that has been emptied and one that has not been touched.
- A test in a web browser should empty the field, write another userid and join with it.
- It matters more since a userid cannot be changed afterwards. See `Feature: changeUserId`.

## Decision

Fixed in v0.2.1, 2027-01-01. A test in Chrome first failed in the way described above, and now passes. The field stays empty when the name is
changed, and "Use the suggestion" is shown when the userid is another one than what the name gives.
