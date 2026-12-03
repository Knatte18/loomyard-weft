# Farm tests: event waits for the flaky farmserve test, settable waits for gatecli farm flows

`farm-test-waits` · Task · bug, enhancement, farm, gate, testkit · starting · Worktree-Create

Depends on: [`broad-tests-reconcile-farm`](design-broad-tests-reconcile-farm.md)

## Seen (2026-12-03)

### A flaky farmserve test

The landing gate of `fabric-branch-and-handle` failed on the `internal/farmserve` tier2 test
`TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts`; a second run of the same head passed.
An earlier landing failed on the same test, after `farm-language-seam` landed its robustness fixes.

### Slow gatecli farm flows

`broad-tests-gatecli` (`65dc89da1`) cut the gatecli tests, but its timed runs showed no gain:
median 71.9 s before and 81.5 s after, the after runs at load 29 to 51.
The slowest tests are farm flows that wait out durations inside the farm listener and server subprocesses,
and no test seam reaches those durations.

## Fix

- Find what the farmserve test waits on that load can outrun, and make the wait follow the event it needs, not a time.
- Make the farm listener's and server's waits settable from a test, through a flag or environment value the subprocess reads,
  so the gatecli farm flows run with short waits.
- Time the gatecli package before and after (three runs each), then lower or drop gatecli's `package_budget_exempt` row
  to match, or name why it stays.
