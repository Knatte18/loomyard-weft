```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. I listed each critical behaviour the diff adds or fixes and the test that pins it, and checked the new tests for redundancy and weak assertions.

**Critical behaviours and the tests that pin them**

1. A narrowed session's pusher start (`runpusher.starter.start`) skips other pairs, the board and the prime, and still starts its own pair's pusher. Pinned by the new `TestStart` rows in `internal/runpusher/start_test.go`: `ANarrowedSessionStartsItsOwnPair`, `...ReadsNothingForAnotherPair`, `...ForTheBoard` and `...ForThePrime`. No row covers the landing target, but it takes the same `!t.Pair` branch, so that is no finding.
2. `NarrowedSession` and `RefuseHubDaemonFromNarrowedSession` are pinned by `TestNarrowedSession` (`internal/hubgeom/areaboot_test.go`) for three cases: no mark, a parsed strand and an unparsed strand.
3. `RefuseSpawnOutsideArea` still refuses a narrowed session first, which is the creel and dobby guard. `TestNarrowedSession` covers it with a weak assertion (finding 2). The base had no test of this refusal.
4. `recordSpawn` drops `ErrSpawnSkipped`. Pinned by the new `TestResume` case "a push the seam skips on purpose…" (`internal/tenderengine/resume_test.go`), which checks against an independent literal.
5. The tendercli `PushPair` and `PushPrimeRecords` narrowed skip (`internal/tendercli/deps.go:143-155`). No test (finding 1).
6. The farm listener refusal in `startFarmListener`, `runFarmPair` and `runFarmStart`, and the gate call falling back to local tiers. No test. This is a refusal wired to the tested shared check, and a break fails a gate run rather than landing wrong code, so it is no finding.
7. The `lym loom peers` and `peers show` narrowed branches. No test. These are a listing reason and a refusal, not critical, so no finding.

**Findings**

1. **MEDIUM, design.** `internal/tendercli/deps.go:142-156`: the lift's narrowed-session skip of another pair's push and of the prime records push has no test that would catch its break. A narrowed session's lift would then spawn another target's pusher in the narrowed domain. That pusher takes the target's lock and cannot push, so the target's commits stay off origin. The analogous `runpusher` guard is pinned by the `TestStart` rows, but these closures go through `fabricengine.SpawnPairPush` and `SpawnStatusPush` directly, and no test in `internal/tendercli` (searched for `PushPair` and `PushPrimeRecords`) or `internal/tenderengine` drives them with the narrowed variable set.
2. **LOW, design.** `internal/hubgeom/areaboot_test.go:47-51`: the `RefuseSpawnOutsideArea` assertion checks only that the error contains `way forward:`. Without the narrowed check, `RefuseSpawnOutsideArea(t.TempDir())` falls through to `areaStanding`. In a hermetic environment without HOME or XDG_CONFIG_HOME, that returns "…way forward: set HOME or XDG_CONFIG_HOME" (`areaboot.go`, `areaStanding`), so the test could pass with the narrowed-first refusal removed. Fix: assert the narrowed wording, for example that the message contains "narrowed to its own pair", or compare it to `RefuseHubDaemonFromNarrowedSession("hub-wide daemon")`'s text.
3. **NIT, consistency.** `internal/runpusher/start_test.go`, the rows `ANarrowedSessionReadsNothingForThePrime` and `ANarrowedSessionReadsNothingForTheBoard`: both pin the same `!t.Pair` branch. The board row also covers `ifAhead`, with no ledger read or write, so the prime row adds nothing. Drop the prime row.
4. **NIT, consistency.** `internal/hubgeom/areaboot_test.go:3`: the test is in `package hubgeom` but reaches only exported symbols. The external `hubgeom_test` package is the convention when the public surface suffices.

Tool calls:
1. `start_test.go` target slugs, base-commit tests naming the narrowed variable, and tendercli tests of `PushPair`/`PushPrimeRecords`. My context lacked the fixture's slug, whether the base had a narrowed test, and whether tendercli has one.

I created no throwaway repositories.
