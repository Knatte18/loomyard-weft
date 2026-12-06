```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds, I looked for the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**
- **Creel and dobby refusal from a narrowed session** (`RefuseSpawnOutsideArea` calls `RefuseHubDaemonFromNarrowedSession` first): no test. `TestNarrowedSession` (`internal/hubgeom/areaboot_test.go:17`) tests the refusal function directly, but no test sets `LYM_AREA_NARROWED` and calls `RefuseSpawnOutsideArea`. At the review base no test reached the inline check either. This guards something critical: a creel daemon started in a narrowed domain breaks delivery to every pane until the hub restarts.
- **`NarrowedSession` result and the refusal's yes/no** (no mark, a task session, a name that does not parse): `TestNarrowedSession`, three rows. The expected values are literals, so the test is not tautological.
- **Pusher start from a narrowed session** (own pair only; never another pair, the board or the prime): `TestStart` rows `ANarrowedSessionStartsItsOwnPair`, `...ReadsNothingForAnotherPair`, `...ReadsNothingForTheBoard` (ifAhead, so the ledger write is skipped too) and `...ReadsNothingForThePrime` (`internal/runpusher/start_test.go:142-157`). Covered. A pusher started for another target would hold its lock and push nothing, which is critical, and these rows pin it.
- **Farm listener refusal in `startFarmListener`** and its fallback to local tiers (`run.go:211`): no test. This is one refusal with no data-loss or record-corruption break (the gate call runs its tiers locally either way), so it is not critical under the rubric. No finding.
- **Narrowed branches in peers `readPeer` and `readRecord`**: no test (`TestHubPeersDeps_OverRealHub` sets no narrowed env). The verb is a read-only report, so this is not critical. No finding.

**Redundancy:** none. Each new case is a row in the existing broad `TestStart` table. `TestNarrowedSession` is one table test covering a behaviour no existing test covers; `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` pins the missing-area-file refusal, which is a different behaviour.

**Findings:**
1. **MEDIUM, design.** Location: `internal/hubgeom/areaboot.go:84-87` (`RefuseSpawnOutsideArea`). No test would catch a lost wiring of the narrowed-session refusal into `RefuseSpawnOutsideArea`, the check that keeps creel and dobby daemons from starting in one pair's domain. Evidence:
   - `internal/hubgeom/areaboot_test.go:17-47` calls only `NarrowedSession` and `RefuseHubDaemonFromNarrowedSession`.
   - `internal/hubgeom/areaboot_linux_test.go` calls `RefuseSpawnOutsideArea` only with no narrowed mark.
   - A grep of `*_test.go` for `SessionNarrowedEnv` / `LYM_AREA_NARROWED` matches only the two new test files.

   Fix: add to `TestNarrowedSession` an assertion that `RefuseSpawnOutsideArea(t.TempDir())` refuses exactly when `wantNarrowed`. This needs no hub fixture, because the narrowed check runs before any area read.

**Tool calls:**
1. Grepped the test files for the narrowed env, the peers reason and the farm listener starters, to find tests outside the manifest that reach the new branches.
2. Grepped the base commit's tests for the narrowed env and read the head of `peers_integration_test.go`, to check whether the refusal had a test before and whether the peers integration test reaches the narrowed branch.

I created no throwaway repositories.
