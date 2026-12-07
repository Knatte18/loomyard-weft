verdict: approved

## Findings

- 2d828b7aa (`internal/testkit/envkit/envkit.go`): adds `Landing.Lock.Sleep` to `nilLegal` and fills it in `LandingDeps` with an instant sleep. `landingshed.ParentLockDeps.Sleep` documents its nil as "waits on a real timer", and `parentLockDeps` in `internal/loomcli/landingdeps.go` leaves it nil in production, so nil is a documented default and not a missing wiring. That is the same treatment as the sibling lock seams `Land.LandLock.Sleep` and `PrimeLock.Sleep`. Filling it in `FullEnv` keeps `TestFullEnv_FillsEverySeam` checking every seam. No assertion is loosened.
- 2bf8b4c92 (`internal/loomcli/wiring_seams_test.go`): removes the `Landing.Lock.Sleep` entry from `intentionallyNil`. `TestWire_EverySeamFilled` fails on any entry that `NilSeams` no longer reports, and once the seam is nil-legal `NilSeams` skips it. The test's own stale-entry rule calls for this removal. Every other entry and both of the test's checks are unchanged, so the test still catches any seam that wire leaves nil.
- Neither commit touches gate or build configuration, build constraints or test data. Neither contradicts the decision record: the task added the seam to shorten the parent lock poll in tests, and the fix keeps production on the real timer.
