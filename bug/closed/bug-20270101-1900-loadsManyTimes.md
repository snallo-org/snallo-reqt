# The page is loaded many times when there is a new version

version: v0.2.2, the web client on an iPhone, when v0.2.3 was deployed

## What happens

When the server gets a new version, the client starts to load the page again, and does so many times before it succeeds.

## What should happen

- The page is loaded again once.

## How to reproduce it

1. Have snallo open on an iPhone, preferably with a slow connection.
2. Deploy a new version.

## Discussion

- Found by the founder on a real iPhone, 2027-01-01.
- Cause: `loadAgain` in `Main.scala` of the web client asked for the page every second until it was replaced. If it takes longer than a second to
  come, it was asked for again. In a test with Chrome and a slow network it was asked for 4 times. Chrome managed anyway, but Safari
  probably starts from the beginning each time.
- Corrected in v0.2.4: it asks once. The test `newVersion` counts how many times.
- It is the old client that loads the page. When v0.2.4 was deployed, v0.2.3 happened to load it only once. Whether the correction works on an iPhone is seen at
  the deploy after that.
- Tried by the founder on an iPhone when v0.2.6 was deployed, 2027-01-01: the page was loaded again without any problem.
