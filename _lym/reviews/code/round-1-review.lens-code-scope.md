```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal concerns, and checked every concern for a change that builds it or a sound reason it was dropped.

**Decisions.** The record has a Goal only, with no `Added after Discussion` entries. Its Idea asks to fix the concerns that still hold and drop the ones the rework removed. The Goal lists nine concerns:

- **G1:** The chase stencils (`chaseline.go`, `role-chases.md`) know no repeat or wait.
- **G2:** The gate stall key holds a `|` and is unquoted in the suggested wait command.
- **G3:** The chase-count tests in `knockoff_test.go` and `runstall_test.go` were loosened.
- **G4:** In `pausestall.go`, a lym pause stall keeps `HeldAt` after another pause covered it.
- **G5:** In `runnotice.go`, the child of a paused batten run may go unread.
- **G6:** In `tenderengine/pause.go`, a plain pause leaves the lym reason on a live entry.
- **G7:** The `template.yaml` halt-chase minutes text may be stale.
- **G8:** In `knockoff.go`, a wait silences other stalls at the same place.
- **G9:** In `hibernateengine/wake.go`, a wake-hold pause may carry no lym reason.

**Changes and what they trace to:**

- **C1:** The `coverStall` predicate change (`knockoff.go:421`), plus the matching prose in the `knockoff.go` header (line 9), the `coverStall` doc (line 412) and `doc.go` lines 410–411. Traces to G8.
- **C2:** `TestKnockOffs_ChaseWait` subtest `AWaitLeavesALaterStallAtItsPlaceItsChase` becomes a two-row table with a question row and an arbiter row. Forced by C1: it is the regression row for the fixed behaviour, and the question row keeps the old case.
- **C3:** The `beam.halt_chase_min` text in `template.yaml:20` now names the chase of a pause lym set on its own. Traces to G7. The new text matches `readPauseStall` (`pausestall.go:24`) and `doc.go`, which say the stall opens past the quiet window and is chased `halt_chase_min` later.

**Concerns and what became of them:**

- **G7:** Built by C3.
- **G8:** Built by C1, tested by C2.
- **G1:** Dropped as no longer holding. `role-chases.md:23` and `autonomy-kind-chase.md:4` name `lym beam chase-wait`, and the test file uses `rechaseTailFormat`.
- **G2:** Dropped as no longer holding. Both stencils show `'<stall-key>'` single-quoted, as does the `chasewait.go:49` example.
- **G3:** Dropped as no longer holding. `requireLines` pins the exact total of chase lines, repeats included (`runstall_test.go:87`). It is used next to `firstChaseKeys` in the table at `knockoff_test.go:1305`.
- **G4:** Dropped as no longer holding. When the lym pause stands alone again, `readPauseStall` calls `liftStall` on the recorded stall (`pausestall.go:31-33`).
- **G5:** Dropped as no longer holding. `runnotice.go:218` reads runs in state running, paused or halted.
- **G6:** Dropped as no longer holding. `tenderengine/pause.go:176-177` clears `LymReason` on a live entry whenever the request carries none.
- **G9:** Dropped as no longer holding. `holdRuns` always sets a `LymReason` (`wake.go:115`), and an existing entry keeps its own reason (`pause.go:176`).

The landing summary (`_lym/landing/summary.md`, "Design decisions") records every dropped concern and its reason. The commit message does not list them, but the Idea only asks that they be dropped, so this is not a scope gap.

**Findings:** none. Every change traces to G7 or G8, or is forced by C1. Every concern is either built or dropped on evidence that it no longer holds, which the Idea allows.

**Tool calls:**
1. Read `tenderengine/pause.go` 160–200, `hibernateengine/wake.go` 95–135, the batten read condition in `runnotice.go`, and a grep of `chaseline.go`. The manifest had only grep hits for these, and the G5, G6 and G9 drop claims needed their code.

No throwaway repository was created.
