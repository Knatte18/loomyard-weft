# farmserve refusal-lift test fails once under load and passes on rerun

`farmserve-refusal-lift-flaky` · Note · bug, farm, testkit

## Seen (2026-12-03)

The landing gate of `fabric-branch-and-handle` failed on the `internal/farmserve` tier2 test `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts`;
a second run of the same head passed.
An earlier landing failed on the same test, per the board tidy of 2026-12-03, and this failure came after `farm-language-seam` landed its robustness fixes.

## Idea

Find what the test waits on that load can outrun, and make the wait follow the event it needs, not a time.
