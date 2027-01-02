# An open client does not load itself again when the protocol is new

version: the server of v0.3.0, and earlier ones, with the web client of v0.2.6

## What happens

After the deploy of v0.3.0, a tab that was open before says "Not connected" and tries to connect again and again. It does not stop until the user
loads the page.

## What should happen

- The client loads itself again, as when only the build is new.

## How to reproduce it

1. Have snallo open with one version of the protocol.
2. Deploy a server with another version of it.

## Discussion

- Found by the founder in Firefox on a computer, 2027-01-02, just after the deploy of v0.3.0.
- Cause: the server should answer `Failed` with `WrongVersion` and then close the connection. But `SnalloServer` sends the last answer after everything
  else, so it closed first, and the answer was never sent. It has been so since before there were new versions to tell about. v0.3.0 was the
  first one with a new protocol since the client learned to load itself again.
- Tests: the core and the client were right, each of them for itself. Nothing tested it over the network. Now `newVersion` in `SnalloServerSuite` does.
- Corrected in v0.3.1, in the server, which runs since 2027-01-02. An agent saw that the real server now gives the answer to a client with protocol version 4.
- Seen by the founder when v0.3.1 was deployed: the tab in Firefox that had been trying since v0.3.0 loaded itself again at once, and showed v0.3.1.
