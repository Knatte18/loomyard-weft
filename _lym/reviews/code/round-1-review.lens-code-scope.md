```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to a goal point of the amended board entry and each goal point to the changes that build it.

**Decisions (goal points of the board entry under `## Goal`; the record has no `Added after Discussion` entries)**
- G1: both verbs wait for the park of a live driver, or for a Go driver lock to be released. The wait runs under the keep-warm cap, wakes at most once a second, and uses an injected clock. Built by C1, C2, C3.
- G2: both verbs wait for a run lock on a non-running run to be released. Built for `resume` only, by C2. No change builds it for `start`: finding F1.
- G3: both verbs answer at once for a driver that keeps a wait record. Built by C1, C2, C3.
- G4: both verbs refuse past the cap, naming the retry. Built by C2, C3.
- G5: both verbs refuse at once with the no-wait option. Built by C2, C3, C4.
- G6: batten passes the no-wait option on its child start. Built by C5.
- G7: batten passes the no-wait option on every resume it runs, the dobby lift pass's resume among them. No change builds it, and none is owed. Batten and the dobby run no `loom resume` today: the only spawn of a loom verb is the Spawn closure in `internal/battencli/wire.go:1545`. The lift-pass resume belongs to the unbuilt task dobby-pause-lift-resume. No finding.
- G8: the `--no-wait` flag is exported on both verbs. Built by C2, C3, C4.

**Changes**
- C1: `internal/loomcli/parkwait.go` (new) and the `parkWait` seam in `internal/loomcli/cli.go`. Traces to G1 and G3.
- C2: `internal/loomcli/resume.go`, with its wait loop, `--no-wait` flag, driving-driver answer and refusals that report the park pending. Traces to G1, G2, G3, G4, G5 and G8.
- C3: `internal/loomcli/start.go`, with `spawnOrAwaitPark`, the third result of `runDriverSpawnAndWait`, the driving answer and the `--no-wait` flag. Traces to G1, G3, G4, G5 and G8.
- C4: `shedrun.NoWaitFlag` and the doc of `StartNotParkedKind` in `internal/shedrun/paths.go`. Traces to G5 and G8.
- C5: `--no-wait` on batten's child `loom start` in `internal/battencli/wire.go`. Traces to G6.
- C6: the `Spawn` doc comment in `internal/battenshed/deps.go`. Forced by C5.
- C7: the trimmed `Long` help of `start` and `resume`, with the trimmed facts moved into `internal/loomcli/doc.go`. Forced by C2 and C3, since the new help text pushed `Long` past its form cap; commit bcfbbd25b names that reason.
- C8: `docs/overview.md`. Forced by C2, C3 and C5, which made the old text stale.
- C9: the new list item in `pattern/PATTERN-daemon-wakeups.md` and the new entry in `cmd/lym/daemonwakeups_test.go`. Forced by C1 under PATTERN-daemon-wakeups.
- C10: `internal/loomcli/parkwait_test.go`, `resume_test.go`, `start_driver_test.go` and `start_midmerge_test.go`. Forced by C1 to C3.

No change lacks a trace.

**Findings**

- F1: MEDIUM, class `scope`, `internal/loomcli/start.go`, in `runDriverSpawnAndWait` at the `return true, mustSpawn || parkedLive, false` tail.
  - The entry says "Both verbs wait for the park, or for a run lock on a non-running run to be released". D5's acceptance line also asks a test to pin that "`lym loom resume` and `lym loom start` … wait for a run lock held on a non-running run to be released and then act".
  - `start` gains no such wait. Take a halted run with its run lock held, no live strand and no driver lock: `mustSpawnDriver(true, false, false)` (`internal/loomcli/bootstrap.go:62-63`) is false and the `driverAction == driverStrandLive || driverLockHeld` branch is skipped. `start` therefore returns a success envelope with `putDriverToWork` false, and no driver is put to work.
  - `_lym/landing/summary.md` admits the omission ("The run lock wait is `resume`'s alone"). That is the writer's own call and no added entry records it.
  - The severity is MEDIUM, not BLOCKING, because the entry's phrase is ambiguous and D5's prose ties the run-lock case to `resume.go`.
  - Evidence: board entry `## Goal` "Delivers:" line; D5 acceptance line 506 of the archived record; `internal/loomcli/start.go` `runDriverSpawnAndWait` branches.

Tool calls: none; my context already held everything this lens needed.
