---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#D4
    summary: D4's reflection step copies the hub directory's notes into a fresh attempt directory with no named writer, so the dobby becomes a second writer of friction-note copies; the Constraints' PATTERN-run-records bullet names the internal/friction function only as the writer of the hub directory's copies, which is the reading the record itself took for D2's copy.
    fix: "In D4's start bullet, state that the copy into the attempt directory is made by the same internal/friction copy function D2 names (temp name, then rename into place, keeping the runs/<slug>/ layout), called from the dobby step. In the Constraints' PATTERN-run-records bullet, replace 'as the writer of the hub directory's copies' with 'as the writer of the hub directory's copies and of the dobby's attempt-directory copies'. Add to D2 or the Constraints that the function stays inside internal/friction's closed import set (standard library, internal/logger, internal/stencil, internal/stencilstore, per pattern/PATTERN-leaf-packages.md and internal/friction/leaf_enforcement_test.go), so the hub friction lock and its polling wait stay in the caller (battenshed's Land and the dobby step), never in internal/friction."
prior:
  - id: F1
    status: resolved
    answer: D4 now names the starter's worktree in the record, lets only the starter settle while that worktree exists, has any dobby clear the record once it is gone or 24 hours past its deadline, adds exitWorktreeGone, and criterion 3 carries the non-starter row.
  - id: F2
    status: resolved
    answer: D2 makes the copy an internal/friction function wired as a LandDeps seam, and the Constraints bullet names it as the writer of the hub directory's copies.
  - id: F3
    status: resolved
    answer: D4 adds a runs/<slug>/ scan that feeds the count, the covered list and the prompt list, and the attempt directory keeps that layout; D5 reads the grouped scan.
  - id: F4
    status: resolved
    answer: D4 orders copy, record, start, then the strand write, stops the strand when that write fails, and settles a record with no strand by report or deadline.
  - id: F5
    status: resolved
    answer: D4 adds the retry state with a doubling backoff capped at 24 hours, reset by a report, and the Bound names that the backoff limits how often a failed attempt files again.
  - id: F6
    status: resolved
    answer: D2 runs the hand-off first in Call, before acquireLandLock, polling with its interval and pause check and giving up after 10 minutes; D4 releases the lock before the start.
  - id: F7
    status: resolved
    answer: D2's mark lists handed-on names, each added after its rename, leftover temp files are removed, and the Bound names the lost-mark case.
  - id: F8
    status: resolved
    answer: The D6 predicate reads the current row only, and criterion 5 carries the goto row.
  - id: F9
    status: resolved
    answer: Fixed differently, and the rebuttal is accepted. tmux(1) states no exit status for an attach ended by detach-client, and raw tmux runs are refused to the writer, so no run can be recorded. D6 names the 0 exit unverified, the tmux-tier criterion asserts it, and the psmux, optional-subcommand and native-Windows parts are made.
  - id: F10
    status: resolved
    answer: D6's Bound names the operator's terminals and switched-in clients and bounds the verb by the row's place; the help criterion says it detaches the operator's terminals too.
  - id: F11
    status: resolved
    answer: D2 places the hand-off first in Call, before the land lock and the landing check.
  - id: F12
    status: resolved
    answer: D6 names only reopenWindow as the reader of the predicate.
  - id: F13
    status: resolved
    answer: D1's Rationale names live old drivers and batten passes, and Open risks gains the old batten pass case.
---

### [BLOCKING] D4's attempt-directory copy is a second writer of friction-note copies

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** `PATTERN-run-records` names `internal/friction` as the one writer of a run's friction note.
Round 1's F2 held that copying the notes into the hub directory is a write under that rule, and the record took that reading.
D2 now makes its copy an `internal/friction` function, and the Constraints bullet names that function as the writer of the hub directory's copies.
D4's start bullet copies the same notes again, into a fresh attempt directory under the dobby's `.lym`, keeping the `runs/<slug>/` layout, but names no writer.
That copy text changed this round, through the round 1 F3 fix.
Under the record's own reading the dobby step is a second writer, and the bullet's claim that the overview line's one writer is unchanged does not cover it.
`internal/friction` is also a leaf with a closed import set (`internal/friction/leaf_enforcement_test.go`, `pattern/PATTERN-leaf-packages.md`).
A plan that moves the hub-lock wait into the copy function along with the copy would fail that leaf test, so the record should say where the lock stays.

## Rejected

Each item below is a new finding in an incremental round, and the round's rules allow a new finding only at BLOCKING.
Where the defect is real, the reason says so and why it does not reach BLOCKING.

- interactions 1 and walkthrough 1, D2's rename overwrites a same-named copy when a slug is reused: real but MEDIUM. It needs a slug reused through `lym batten cleanup --apply` while its earlier copies still wait unreflected. The lost copy is only a cache, because the note stays in its run's records archive (D3), so nothing a run or record depends on is lost.
- existing-paths 1, a re-seeded child reuses names the mark already lists: MEDIUM at most, and resting on an unverified premise. The fork did not establish that a goto back to `Run-Shed` re-seeds the child. The worst case is notes left unreflected, which D2 already accepts for a failed hand-off.
- walkthrough 2, which directory the prompt's scan reads: LOW. D4 already says the agent starts over the attempt directory's copies and reads only inside its own worktree.
- bound-breaker F-BB1, the `exitWorktreeGone` stop through the prime's runner reaches no beam strand: the code reading is correct (`Runner.StopStrand` falls back to the prime session's `removeStrandIfPresent`, which skips an untracked GUID). But it is MEDIUM: the record already marks the stop unverified and states the outcome as an Open risk. That outcome is an agent left with no attempt directory and no report, and every note kept.
- bound-breaker F-BB2, an orphaned agent's lifetime and the 24-hour clear measured from the raw deadline: real. The timeout is enforced by `run.Wait` in the starter's process (`internal/beamcli/dobbyagents.go:120-123`), and a usage-limit wait over 24 hours lets a non-starter clear a live reflection. It is still MEDIUM, because the cost is issues filed twice, with no record or run state harmed.
- bound-breaker F-BB3, a nonzero detach exit leaves a permanent shell window: conditional on the unverified exit status. Criterion 6's tmux-tier test asserts the 0 exit, so the plan stops on it before the row ships. MEDIUM.
- bound-breaker F-BB4, `lym reed detach` is callable outside the row: LOW. D6's Bound already states what the verb lets through.

## Focus verdicts

Every focus entry got a verdict:
- D4's starter and worktree loss: two agents can overlap (F-BB2), which is MEDIUM and rejected above.
- D4's start and retry: every crash step is bounded by the record or by the backoff.
- D2's hand-off: it runs before the land lock and waits at most 10 minutes, holding up no other landing. Its writer split is F1.
- The `runs/<slug>/` layout: count, covered list, attempt directory, prompt list and cleanup all read the one new scan.
- D6's predicate: it holds after a goto, `reopenWindow` alone reads it, the exit status is unverified and left to criterion 6, and the Bound names every client the detach reaches.
