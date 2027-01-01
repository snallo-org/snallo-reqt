# The web client did not react for a while after a new version

version: v0.2.5, the web client on an iPhone, just after it was deployed

## What happens

The settings were open and showed v0.2.5. The web browser showed that the page was still loading, but that had stopped. The button for closing the
settings did not react. After a few minutes the box or the page closed, and then everything worked again.

## What should happen

- The client reacts at once, also when the network is slow.

## How to reproduce it

Not known. It has happened once.

## Discussion

- Seen by the founder on a real iPhone, 2027-01-01, a few minutes after the deploy.
- Not explained. The box said v0.2.5, so the new client had started.
- About the same time, one request from a computer to the server took 7 seconds. A few minutes later 40 requests took at most 0.13 seconds each, no
  packets were lost, HTTP/3 answered, and the server was not strained. So it may have been the network or the server for a short while.
- Nothing that changed between v0.2.4 and v0.2.5 in the client looks as if it could do this, but that is only from reading the code.
- If it happens again: note the time and the version, if it is wifi or not, and if other web pages work. Then look in the log of the server.
