```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points, for the code-scope lens.

**Decisions.** The answer key is the decision record alone. Its `## Goal` is the board entry, and the record has no `Added after Discussion` entries.
- **G1:** the watcher notices a compact that ended without completing, such as an interrupted `/compact`, and leaves the `compacting` phase.
- **G2:** it marks the cycle aborted and names the reason in `last_abort_reason`.
- **G3:** it takes the next pending request, so a queued refresh then runs.
- **G4:** a compact that has not finished within the handoff timeout counts the same way.
- **G5:** a watcher test shows that an interrupted compact followed by a clear request ends in a clear.

**Per change:**
- **C1: new turn-end abort in `tickCompacting`.** Traces to G1 and G2. It records `State.CompactSendingAt` when the compact is typed. A turn end after that time with no boundary aborts with `abortCompactEnded` (`watcher_compact.go:226-235`, `state.go:104-107`).
- **C2: shared `abort` closure used by the timeout.** Traces to G4. It sets `LastDeferral` and `RestAfterAbort` and keeps `compaction timed out` (`watcher_compact.go:190-196,237-238`).
- **C3: `RestAfterAbort` and `requestAtRest` in `tickIdle`.** Traces to G3. A pending request starts after an abort without a fresh turn end (`state.go:134-136`, `watcher.go:978-979,993-996`).
- **C4: a held hard cap yields to a pending request in `tickIdle`.** Traces to G3. Without it, the held hard trigger after the abort shadows the queued request (`watcher.go:980-1001`, doc.go hunk at 99-101).
- **C5: the new fields are reset in `enter`, in `tickIdle`'s cycle start and in `ResetForFreshLaunch`.** Forced by C1 and C3 (`watcher.go:897,1055`, `state.go:503`).
- **C6: the compacting phase moves to `watcher_compact.go`, and the `watcher.go` ratchet entry drops from 1669 to 1463.** Forced by C1. PATTERN-file-length lets a listed file only shrink, so adding C1 to `watcher.go` would breach its entry (`cmd/lym/filelength_test.go:52`).
- **C7: package doc updates in `doc.go`.** Forced by C1, C3 and C4, whose behaviour the doc describes (doc.go hunks at 99-101, 119-124, 147-156).
- **C8: `TestCompact_UnfinishedCompactAbortsAndAQueuedClearRunsNext`.** Traces to G5, and its timeout row to G4 (`watcher_compact_test.go:637-689`).

**Per decision:**
- G1: C1.
- G2: C1 and C2. The abort mark is the return to idle with `LastAbortReason` set; `orchcli/status.go:65` shows it.
- G3: C3 and C4.
- G4: C2, and C8's timeout row.
- G5: C8.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point has a change that builds it.

Outside this lens: C1 detects an interrupt only through a later turn end. An interrupt the operator follows with nothing typed is caught only by the handoff timeout, as the change description admits. That is a correctness question for the handler, not a scope gap.

Tool calls: none. Throwaway repositories created: none.
