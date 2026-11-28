---
verdict: BLOCKING
findings:
  - id: F27
    severity: BLOCKING
    class: decision
    carries: F26
    location: internal/machinecli/start_test.go#newStartDeps
    summary: "The machinecli tests still hand-write stand-ins for kwinplace.Spawn and for kwinplace.OpenWindow's answer, which PATTERN-test-stand-ins forbids, and no added decision-record entry covers it"
    fix: "Held for the run's parent. Two choices: (a) accept the gap, the parent ruling that card 14's seam fakes stand, listed in docs/research/no-fake-other-modules.md; (b) build what is missing: drive the real kwinplace.Spawn from the machinecli tests through a recording wrapper that passes each call on, which needs a tier1 test with a lymbin-built lym and a hub fixture, plus an opener that can answer placing true without a real Konsole, which does not exist today. Unverified: whether machinecli's fixtures can be rebuilt on hubforge for this."
  - id: F28
    severity: BLOCKING
    class: design
    location: internal/kwinplace/contract_test.go:63
    summary: "The read-only contract test leaves fields lym reads uncompared with the recordings (kscreen name, enabled, priority; window desktops, output, minimized, stacking; tile padding and windows), against PATTERN-test-stand-ins"
    fix: "In TestContract_TheRealKWinAnswersAsRecorded (package kwinplace), compare field names, not values, between the real answers and the recordings. For the query, build per line kind the set of JSON keys of the payloads, for tiles lines also the keys of the objects in their tiles array, over `lines` and over `recorded`, and assert the sets are equal. For kscreen, call runner.call(ctx, kscreenProgram, \"-j\"), decode its outputs array and neve-kscreen/kscreen.json (readRecording) into []map[string]any, and assert that every real output holds the keys name, enabled and priority, as every recorded one does. Today a renamed priority key reads as 0 on every output and the test still passes. tier3 is the operator's run, so the change is compiled only."
  - id: F29
    severity: BLOCKING
    class: design
    location: internal/kwinplace/runner_test.go:322
    summary: "recordedExec answers isScriptLoaded with a hand-written failure, errors.New(\"KWin does not answer\"), where PATTERN-test-stand-ins asks that a failure it answers be a recorded one"
    fix: "In internal/kwinplace/runner_test.go replace the stateErr field with a bool, say hangState, that makes the isScriptLoaded case wait on <-ctx.Done() before it takes e.mu and then return nil, ctx.Err(), so the failure is the runner's own per-call timeout and nothing is written by hand. In ScriptThatStaysLoadedStopsTheNextRun set answers.hangState = true and runner.callTimeout = 20 * time.Millisecond before the last Apply, and assert errors.Is(err, context.DeadlineExceeded) with the two existing substring checks."
  - id: F30
    severity: BLOCKING
    class: consistency
    location: internal/reedcli/window_test.go:30
    summary: "The new relative-directory row calls raw os.Getwd, which PATTERN-cwd-resolution bans outside lymcwd (the guard test scans production files only, so it does not catch it)"
    fix: "In internal/reedcli/window_test.go replace os.Getwd() with lymcwd.Getwd(), import github.com/Knatte18/loomyard/internal/lymcwd, and drop the os import if nothing else in the file uses it."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F26
    status: open
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
---

Round 2, incremental. The earlier fixes hold in the code.
`lym gate test --tier 0` over `kwinplace`, `reedcli`, `desktophook`, `machinecli` and `lymcwd` had no failures.
I ran no higher tier, and nothing against a live KWin.

### [BLOCKING] machinecli tests stand in for kwinplace

**Location:** `internal/machinecli/start_test.go#newStartDeps`

**Issue:** `handPlacement` is a hand-written function where production calls `kwinplace.Spawn`,
and the `terminal` fake answers what `kwinplace.OpenWindow` answers.
Card 14 asks for this, but the pattern wins over the plan, and the decision record holds no ruling on it.

### [BLOCKING] Contract test skips fields lym reads

**Location:** `internal/kwinplace/contract_test.go:63`

**Issue:** The read-only test compares line kinds and checks that a few window and tile fields are filled.
It never compares the kscreen answer with its recording,
and a renamed `minimized`, `stacking`, `output` or `desktops` field would read as zero and pass.

### [BLOCKING] Hand-written failure in the KWin stand-in

**Location:** `internal/kwinplace/runner_test.go:322`

**Issue:** The `stateErr` option added to `recordedExec` makes the stand-in answer an error no recording holds.

### [BLOCKING] Raw os.Getwd in the new window test row

**Location:** `internal/reedcli/window_test.go:30`

**Issue:** The constraint bans raw `os.Getwd` outside `lymcwd` without excepting tests.

## Rejected

These were seen and not raised, since an incremental round takes new findings only at BLOCKING on a changed hunk.

- `internal/kwinplace/parentwait.go`: `awaitParent` calls `ReadPlaces` on every tick, and `ReadPlaces` logs at Warn when the places file is unreadable.
  This runs against the logger's level policy for loops.
  The file is unchanged since the previous round.
- `internal/kwinplace/planner.go`: `Placement.Homeless` is set and tested, but the flow reads its own `fallback` flag instead.
- `internal/reedcli/placewindowchild_integration_test.go`: no row resolves a task under a beam,
  so ignoring `hubgeom.ParentOf` in favour of the prime would still pass.
  The previous round's fix asked only for a task under the prime.
- `cmd/lym/hermeticenv_test.go` and `cmd/lym/daemonwakeups_test.go`: no guard is widened over the review range.
- A relative directory, a checkout in no hub and a directory in no worktree behave as the code comments say in `handTerminalWindow`.
  Under placement the window command runs in the worktree's anchor directory, which card 12 asks for.
