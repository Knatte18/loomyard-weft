Fixed all listed failures: `TestStrandRemoteControlVia/{MarkedStrand,UnmarkedStrand,FailedListing}` in `internal/reedengine`.

Cause: the test scripted its fake under `list-panes`, but the fake files the server-wide `list-panes -a` under `serverListVerb`,
so every case got an empty listing.
The test now scripts `serverListVerb`; no assertion or production code changed.

Committed as a `fix:` commit.
`lym gate test --gate darn-write` passes. Nothing is left unfixed.
