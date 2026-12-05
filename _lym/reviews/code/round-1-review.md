---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/orchengine/watcher_compact_test.go#TestCompact_UnfinishedCompactAbortsAndAQueuedClearRunsNext
    summary: No test pins either guard that keeps the new turn-end abort from firing on a healthy compact, the boundary search running first and a turn end at or before the compact's sending second never counting
    fix: "Add two rows to TestCompact_UnfinishedCompactAbortsAndAQueuedClearRunsNext's table, or to TestCompact_CompletesOnBoundaryAfterEntryAndIdle, in internal/orchengine/watcher_compact_test.go. Row one, after reachCompacting and the tick that sends the compact, lands a boundary after the phase entry with e.landBoundary(entered.Add(2*time.Second), 150) and then calls e.endTurn (whose Stop carries At = now+2s, past the sending time); it expects PhaseResuming and CycleCount 1, so moving the turn-end check ahead of the boundary search in tickCompacting fails it. Row two appends a timed EventStop whose At equals the compact's sending time (the fake creel records the send at the clock's time) and ticks; it expects the phase still PhaseCompacting with LastAbortReason empty, so dropping the At.Unix() > sendingAt.Unix() comparison in turnEndAfterSending fails it. A table row whose expectations differ from the existing rows needs the table's struct widened with the expected phase; unverified that each row fails once the guard it covers is removed."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/orchengine/state.go#State.RestAfterAbort
    summary: The timeout abort sets RestAfterAbort, yet its doc and the package doc say the session then rests with no turn running, which nothing establishes at the handoff timeout, where a slow compact or an operator's turn may still run
    fix: "Reword the claim, keeping the behaviour. In internal/orchengine/state.go, replace the RestAfterAbort doc's second line with: The session made no turn end the watcher could wait for, so a pending request starts without one, and creel's idle check guards the pane. In internal/orchengine/doc.go, replace 'since the session rests with no turn running (State.RestAfterAbort).' with 'since no turn end may follow the abort; creel's idle check still guards the pane (State.RestAfterAbort).' In internal/orchengine/watcher.go tickIdle, replace the comment line 'the session rests with no turn running, and creel's idle check still guards the pane.' with 'no turn end may follow the abort, and creel's idle check still guards the pane.'"
---

The diff makes the change the board entry asks for.
The compacting phase now also ends at a timed turn end read after the typed `/compact` with no boundary, besides the handoff timeout.
Both aborts record their reason in `last_abort_reason`, hold the automatic triggers and let a queued request start.
A held hard cap yields to a request, and the order of the other triggers is unchanged.
The move of the compacting phase into `watcher_compact.go` is a pure move apart from `tickCompacting`, and the ratchet entry matches `watcher.go`'s 1463 lines.
`lym gate test ./internal/orchengine` passed 421 of 421 tests at tier0.

### [MEDIUM] The turn-end abort's misfire guards are unpinned

**Location:** `internal/orchengine/watcher_compact_test.go:641`

**Issue:** A misfire aborts a compaction that completed.
The turn end that caused it is consumed in the compacting phase, so the idle path later sees the boundary as stale and skips the reload.
`CycleCount` and `CompactionBaseline` are left wrong, and the resumed session gets no role file or resume pointer.
Every boundary test drives turn ends through the fake transcript only, and `stop()` builds Stop events with a zero `At` (`watcher_test.go:221-223`).
No test therefore fails when the turn-end check moves ahead of the boundary search, or when `turnEndAfterSending` drops its sending-second comparison.

### [LOW] RestAfterAbort's doc claims a rest the timeout abort does not establish

**Location:** `internal/orchengine/state.go:134`

**Issue:** `abort` in `tickCompacting` sets `RestAfterAbort` for both reasons (`watcher_compact.go:195`).
At the handoff timeout a slow but healthy compact may still run, or the operator may be mid-turn after an interrupt, and no event kind marks a turn start.
The behaviour is sound, since the note request is mail and creel's idle check guards the pane, but the doc's claim of "no turn running" is false on that path.

## Rejected

- Interrupt detection keyed on a later turn end (handler): an interrupt the operator follows with nothing typed is caught only by the handoff timeout. The board entry names the timeout as an equal exit, and the change description states this limit, so it is no defect of the diff.
- Scope (lens:code-scope) and affected set (lens:code-affected-set): both lenses found every change traced to a goal point and every reader, doc and ratchet entry consistent.
