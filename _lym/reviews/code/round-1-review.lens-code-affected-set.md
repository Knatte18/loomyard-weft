```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced everything that reads or describes it and checked whether the diff left any of it wrong.

**The list, per change**

- **`runDriverSpawnAndWait` signature (new waiter parameter, third result):**
  - Callers: `spawnOrAwaitPark` (`internal/loomcli/start.go:514`) and every test call in `start_driver_test.go` and `start_midmerge_test.go`, all passing `nil` and taking three results. Covered.
  - The refusal rows in `start_driver_test.go:713-716` and `start_midmerge_test.go:262` still expect an immediate `driver_not_parked`, which a nil waiter gives. Covered.
- **`resumeFromRunState` signature (new waiter parameter, `parkPending` result):**
  - Its only caller is the `resumeCmd` loop (`resume.go:357`).
  - The resume refusal rows `resume_test.go:250,258,259,276` run through `newResumeVerbReceiver`, whose zero `parkWait` means the verb never waits, so they still refuse at once. Covered.
- **`--no-wait` flag and `shedrun.NoWaitFlag`:**
  - Both commands declare it (`start.go:693`, `resume.go:364`), and batten passes it (`wire.go:1545`).
  - Docs updated: both help texts and their examples, `docs/overview.md:1178`, the comments in `doc.go`, and the `shedrun` constant's doc. Covered.
- **The `driver_not_parked` refusal becomes a wait:**
  - `childSpawnError` and the `wire_test.go:550-704` rows: unchanged, because batten passes `--no-wait`. Covered.
  - The `ErrChildNotParked` docs in `battenshed/deps.go:52-63` and `innerrun.go:378`: accurate. Covered.
  - Stale wording elsewhere: the only other non-Go mentions are in `docs/research/autonomy/stop-classes-2026-11-27.md` and `docs/research/drift/...`, which are dated measurement reports and exempt. No stencil or spec names the refusal or a retry loop around it. Covered.
- **The success envelope with a `waiting` field:**
  - Readers: the test envelope structs (`resume_test.go` `Waiting`, and the inline struct in `parkwait_test.go`) and batten's `childSpawnError`, which treats ok as success.
  - The fields match those `loomStatusExtras` (`arm.go:756`) already emits. Covered.
- **The new waiting loop and the daemon-wakeups rule:**
  - `pattern/PATTERN-daemon-wakeups.md` lists the loop.
  - `cmd/lym/daemonwakeups_test.go` scans `parkwait.go`.
  - The cap comes from `shuttleengines.KeepWarm`, as the rule at `PATTERN-daemon-wakeups.md:152` requires. Covered.
- **The help-text trim:**
  - The retiring-strand sentence is still in `doc.go:105`.
  - `stencils_changed` and `lym stencil diff` moved to `doc.go:132-135`.
  - The envelope fields moved to `doc.go:111`.
  - Removing the park marker moved to `doc.go:138`. Covered.
- **Declared PATTERN changes:** this round's constraints section declares none, so there is nothing to check.
- **Commit messages and trailers:**
  - The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
  - No existing test was loosened: only signatures changed.
  - One claim in commit f5802f6 does not match the code (finding below).

**Findings**

1. **LOW, consistency, commit f5802f6's message.** The message says "Both verbs now wait for a driver over a halted run to park, and for a run lock or a Go driver's lock to be released, then act." `start` never waits for a held run lock.
   - Evidence: `internal/loomcli/start.go:400-433`. A held run lock makes `mustSpawnDriver` false (`bootstrap.go:62-63`). With no live strand and no driver lock, the wait branch `driverAction == driverStrandLive || driverLockHeld` is never entered, so start falls through to a success.
   - The change description (`_lym/landing/summary.md`, "The run lock wait is `resume`'s alone") states the opposite of the commit message.

Tool calls:
1. grep of the non-Go docs and stencils for `driver_not_parked` and park wording: the manifest held no doc or stencil readers of the refusal.
2. grep of stencil and spec directories and the test files that reach `startCmd` or a spawned `loom start`: the manifest lacked the stencil and smoke-test consumers.
3. grep of the smoke and batten tests for not-parked expectations and of the docs for retry wording: to check whether any subprocess test relies on the immediate refusal.
4. grep of the docs, `doc.go` files and pattern files for "post-run work", "settling the stop" and "park marker": to find other prose describing the refusal.
