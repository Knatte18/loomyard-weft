```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff back to the goal points and the Added after Discussion entry.

**Per change**
1. **Bus back channel.** `busreport.go` is new. It adds `ReportTarget`, `reportChannel`, `reportInbox` and `openSessionBusReports`. In `runner.go`, `openReports` and `runLocked` open the connection and hand off the destination. The godbus require and its go.sum lines come with it. Traces to the Added after Discussion entry: build the back channel, the godbus dependency is allowed, export one method, pass the unique name into each script. It also covers Goal Idea bullet 1, a `callDBus` on a session-bus name the running lym process owns.
2. **Scripts send the report with callDBus.** `apply.js`, `arm.js`, `query.js`, the script signatures in `scripts.go` and the call sites in `runner.go`. Traces to the Added entry: the script reports with callDBus.
3. **Either channel ends the wait, journal as fallback.** `readReport` polls both channels. The warning in `runLocked` names the journal-only path when the bus fails. Traces to the Added entry: the journal stays as the fallback when the bus connection or export fails.
4. **Unreadable-journal detection.** `journalAccessDeniedHint`, `ErrJournalUnreadable`, the stderr capture in `callCapturing` and `execLogged` with the exec seam's new signature, and the `busErr` wrap in `runLocked`. Traces to the Added entry: fail at once when the bus is unavailable too. It also covers Goal Idea bullet 2.
5. **Docs.** `doc.go`, the file header of `report.go`, the `runner.go` file header and the `ErrScriptTimeout` doc. Forced: changes 1–4 made the old text stale.
6. **Tests and recordings.** The three new subtests and the `recordedExec` extensions in `runner_test.go`, the `scripts_test.go` updates, the bus-only path in `contract_test.go` and the `domain-user-journal` recording. Forced by changes 1–4.
7. **go.sum drops `Knatte18/tenter v0.2.0`.** The base go.mod already requires `v0.2.1-0.20261211110638-0ef5f7ef7fb3`, so these lines were stale. The `go mod tidy` run that adds godbus removes them. Forced by change 1's dependency update.
8. **`internal/shedverbs/loopwait_test.go`** (commit `9e02f9f7c`, "fix: wait for the fresh loop to exit before checking its pid file is retired"). This is a race fix in an unrelated shed test. Traces to no decision, no traced change forces it, and the commit has no `Pattern-Departure:` trailer.

**Per decision**
- Goal Idea bullet 1, the `callDBus` back channel on a name lym owns: changes 1, 2, 3.
- Goal Idea bullet 2, detect the unreadable journal and log one clear reason: change 4.
- Goal Constraint, the fix lies in lym and not in the machine's setup: met by changes 1–4. No change touches machine config.
- Added after Discussion (parent, 2026-12-11), D-Bus back channel with godbus and the journal as fallback, plus fail at once: changes 1, 2, 3, 4.

No decision is left unbuilt.

**Findings**
- **LOW, scope.** `internal/shedverbs/loopwait_test.go:431-432`. The diff adds a `w.exits.Wait()` race fix to `TestUntilStop_EnvelopeCurrency`. No goal point or Added entry asks for it, no traced change forces it, and no `Pattern-Departure:` trailer explains it. Evidence: diff piece `004-internal-shedverbs.diff:9-10`, and `git log` over the range shows the separate commit `9e02f9f7c` with no trailer. Fix: move the change into a task of its own, or have the parent rule it in scope. The edit tightens the test rather than loosening it, so the risk is low.

Tool calls:
1. `git show <base>:go.mod | grep tenter` plus `git log` on go.mod and go.sum. I read these to judge whether the go.sum tenter removal is forced; the manifest did not hold the base go.mod.

I created no throwaway repositories.
