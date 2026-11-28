# Card 9 — teardown-lock-rule

**Create:**
- `plan:internal/fabriccore#DetachedPushFacts` -> `type DetachedPushFacts struct`
- `plan:internal/fabriccore#DetachedPushSkip` -> `func DetachedPushSkip(facts DetachedPushFacts) string`
- `plan:internal/fabriccore#TeardownLockRefusal` -> `func TeardownLockRefusal(slug string, try bool, rerun string) string`
- `plan:internal/fabriccore_test#TestTeardownLockRules` -> `func TestTeardownLockRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#DetachedPush`
- `internal/fabricengine#teardownLockRefusal`
- `internal/fabricengine#TestDetachedPush_CoveredChildExitsBeforeItsFlags`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#ErrPairBusy`
- `internal/fabricengine#ErrPairPushRunning`
- `internal/fabricengine_test#TestRemove_TeardownLockAgainstThePairsPush`
- `internal/fabricengine_test#TestTeardownLock_SerialisesAddDiscardAndPairPush`
- `internal/fabricengine/doc.go`

**Intent:** Move the rules of `teardownlock.go` into `internal/fabriccore`'s new `teardownlock.go`.

`DetachedPushFacts` holds whether the parent lock was held at spawn, whether a pause covers the push, whether a teardown slug is set, whether its shared lock was tried and whether it was won, whether the worktree paths were read, and whether each given worktree path is still a directory.
`DetachedPushSkip` returns why the push child exits with nothing pushed, or "" to push, in today's order: a pause covering a child whose parent lock was not held, before any lock or flag; a removal holding the teardown lock, judged only once the lock was tried; a worktree that is gone, judged only once the paths were read.
The engine calls `DetachedPushSkip` after each read, the pause, then the lock try, then the paths, and keeps reading each fact just before it is needed, takes and holds the shared lock and runs `detachedPushHeldHook` where it does today, so the order of locks and probes is unchanged (D4); it logs the skip with today's levels and texts.
`TeardownLockRefusal` returns today's two texts, with one try or after the wait naming the rerun; `teardownLockRefusal` wraps it with `ErrPairBusy` or `ErrPairPushRunning` as today, so callers matching the sentinels see no change.

**Tests.** `internal/fabriccore`'s new `teardownlock_test.go` is tier0, about 0.05 seconds added to one tier0 run.
`TestTeardownLockRules` holds each skip in order, with rows over facts read up to each point (a set slug with its lock not yet tried skips nothing), and both refusal texts.
`TestDetachedPush_CoveredChildExitsBeforeItsFlags` keeps `CoveredChildExits`, which shows no flag file is written, and asserts the returned result's mutation record is empty, the verb's mutations unchanged by the move (D5); `ParentLockedChildSkipsTheCheck` is held by `TestTeardownLockRules`.
`TestTeardownLock_SerialisesAddDiscardAndPairPush` stays as it is: its `DiscardWhoseWaitRunsOutNamesTheGivenRerun` row alone pins that the discard passes its caller's rerun into the refusal.

**ImpactSummary:** `DetachedPush` keeps its signature and order of locks; the refusal texts and sentinels are unchanged for `fabriccli`, `battencli` and `pairteardown`.
