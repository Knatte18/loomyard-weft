```yaml
lens: code-scope
outcome: reported
```

I traced the diff to the decisions under the code-scope lens. No scope finding.

**Decisions**
- **G1 — Move the cases that check tmux's answers onto real tmux in the tmux tier.** Built by C1, C2, C3 and C5.
- **G2 — Keep `fakeTmux` only where real tmux cannot be driven into the case, or remove it.** Built by C3 and C4.
- **G3 — Time cap: the moved cases share servers and sessions where they can, and growth stays at 30 s or less.** Built by C1 (the shared server fixture and unique session names, commit `3ec804ed3`). The cap itself is a measurement, not a diff change.
- **G4 — The change description states the tier-2 time before and after.** Built by `_lym/landing/summary.md` `## Time`: 39.8 s before, 53.3 s after.
- **A1 — Two tier-2 measurement calls, with both times and the load caveat in the change description.** Built by the same `## Time` table: load averages per run and the 20–120 s variance caveat.
- **A2 — Run the moved tests filtered before the after-measurement.** This is a process step that leaves no trace in the committed diff, so no change builds or contradicts it. That is no finding.

**Changes**
- **C1 — Shared-server fixture** (`realtmux_helper_test.go` `newSharedServerEngine` and `recordTmuxCalls`; `serverconfig_integration_test.go` `newOwnServerEngine`; the helpers in `serverpanes_integration_test.go`, `strand_integration_test.go`, `window_integration_test.go` and `windowtarget_integration_test.go`). Traces to G1 and G3.
- **C2 — Cases moved to `*_integration_test.go` on real tmux.** Covers attach, bindings re-pin, boot window log, endsession, follow, generation, lifecycle (Status, Down, revival), listreconcile, namerepair, overlay (ListSessions and reap), ownwindow join, reconcile, remotecontrol, selvage, probe, serverpanes, spawn, status, strand, tmuxconf identity and guard, window, windoworder shell check, and windowtarget. Traces to G1.
- **C3 — Fake-side tests narrowed** to injected failures, answers real tmux never gives, and calls-only checks. The rows deleted from `*_test.go` include `nosession_test.go` (removed whole), the `oneAttachListPane` const and the unused attach listing (commit `97e3687da`). Traces to G1 and G2.
- **C4 — `faketmux_test.go` header** naming what the fake still serves, plus the cross-reference header lines in the `*_test.go` files. These are doc edits forced by C2 and C3, under G2.
- **C5 — `windoworder.go:256,261` changes the episode option's target from `exactSessionTarget` to `exactSessionWindowTarget`, plus the `doc.go:187` rule line.** This is a production behaviour change. The answer key does not ask for it by name, but it is forced by a traced change: the moved case `TestEnsureShellWindow_ASucceedingCheckClosesAnOpenFailureEpisode` (`windoworder_integration_test.go`) asserts the option is unset on a real server, and it cannot pass without the fix. The `doc.go` line is the doc the fix makes stale. So it is forced, and not a scope finding. Whether it needs a `Root-Cause:` trailer is the rubric's root-cause bullet, which this lens does not own.
- **C6 — `TestLoadOrInitStateLocked` gains `t.Parallel()`** (`spawn_test.go`). Its logcapture rows moved to `spawn_integration_test.go`, so the test no longer touches the process-global logger. The change is incidental and forced by C2.
- **C7 — `bindings_test.go` `OpLockLeavesTheBindingsAloneWhenTheStampReadFails`**: the kept `ReadFails` row, rewritten as a standalone subtest. Forced by C2 and C3.

Findings: none.

One thing outside this lens, for the handler. The summary says "each such deletion names its covering test in its commit". Commits `f42d30a9c` and `1ea67aa1c` only say "Cases an existing tier2 test already pins are dropped" and name no covering test. That falls under the rubric's "The change description" bullet.

Tool calls: none. No throwaway repositories created.
