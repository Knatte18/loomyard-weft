```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I list what reads, calls, asserts or documents it, and whether the diff leaves any of it wrong.

**Affected set, per change**

- **`relayengine.RunStatus.EscalationDecided` (new field)**
  - Reader `settledStop` (`internal/relayengine/settled.go:67`): covered.
  - Writer `pairRunState`: covered.
  - Test `TestRelay_DropsAForwardWhoseRunLeftItsStop`: covered by the new rows.
  - The other `RunState` reader, `operatorStep` (`internal/relayengine/held.go:137`), does not use the field. It still feels the new error path: not covered, finding 2.
  - `held_test.go` builds `RunStatus` literals, which still compile: covered.
- **`pairRunState` (`internal/beamcli/dobbyrelay.go:142-165`, new reads)**
  - Sole caller is the `RunState` dep at `dobbyrelay.go:96`.
  - No test anywhere drives `pairRunState`: a grep for `pairRunState` in `_test.go` files finds nothing, and the relayer test injects `EscalationDecided` directly. Not covered, finding 1.
  - The row-to-run-directory resolution (`loomrecipe.BouncerRunSubdir` joined with `loomengine.LoomReviewsDir`) matches `arbiterstop.NewReaders` (`internal/arbiterstop/arbiterstop.go:215-230`) and the Bouncer's `RunRoot` (`internal/loomcli/wiring.go:1190`): consistent.
- **`shedadapters.DecidedEscalation` (new)**
  - Caller is `pairRunState`. Test is the `TestPendingCirclingDecision` rows; its doc line is updated (`circling_test.go:466`).
  - The doc-comment contract "A malformed … decision file is returned as its error" has no row: the malformed-decision row (`circling_test.go:493`) has no escalation record, so `DecidedEscalation` returns before it reads the decision. Not covered, finding 3.
- **Relay drop rule (behaviour)**
  - `internal/relayengine/doc.go:85-90`, the `settledStop` doc and `docs/overview.md:2684-2688`: all updated.
  - `pattern/PATTERN-run-relay.md` does not describe the re-read, so nothing there goes stale.
  - No stencil under `_bolt/_lym/stencils` describes the drop: nothing to update.
  - The `RunState` field doc (`relayer.go:76-79`) still holds.
- **Commit messages**
  - One commit, `081ac453`. It carries a `Root-Cause:` trailer and no `Pattern-Departure:` or `Loosened-Check:` trailers.
  - No assertion was widened: the existing relayer rows only gained a `decided` column set to false. Nothing to flag.
- **Declared PATTERN changes**: none are declared, and `PATTERN.md` is untouched. Nothing to flag.

**Findings**

1. **MEDIUM, design.** Location: `internal/beamcli/dobbyrelay.go:156-164`. The new `pairRunState` wiring, which only fills `EscalationDecided` when the run awaits at a Bouncer row and builds the run directory from the row's `run_subdir`, is driven by no test.
   - The relayer test injects the field (`internal/relayengine/relayer_test.go:580`), and the circling test calls `DecidedEscalation` on a bare directory (`internal/shedadapters/circling_test.go:551`).
   - So a wrong state gate, row lookup or directory join would leave the reported bug unfixed with every test green. This is the behaviour the fix exists for, and it broke before.
   - Evidence: `dobbyrelay.go:142-165`, plus the empty grep for `pairRunState` in `_test.go` files.
2. **LOW, design.** Location: `internal/beamcli/dobbyrelay.go:163-164`. Every `RunState` reader now gets an error when the decision file or escalation record fails to read for a run awaiting at a Bouncer row.
   - That includes the hold path's `operatorStep` (`internal/relayengine/held.go:137-139`), which needs only `Halt` and `Error`. It reports `read=false` and keeps the hold's note owed while the file stays malformed, where before it read the step.
   - The same error also drops the halt-key mismatch judgement `settledStop` used to make (`settled.go:59-62`), so an escalation stamped for another stop now goes out instead of being dropped.
   - The change description's "so the item goes out unjudged, as before" (`_lym/landing/summary.md`) does not hold for that case.
   - Evidence: `held.go:134-142` and `settled.go:59-70`.
3. **LOW, consistency.** Location: `internal/shedadapters/circling_test.go:498-511`. `DecidedEscalation`'s documented error contract (`internal/shedadapters/circling.go:285`, malformed decision file under an escalation record) has no row.
   - `pairRunState` relies on that error to let the item go out, so a regression to `(false, nil)` or `(true, nil)` would pass.
   - The fix is a row with `escalationFile: escalationRecord` and a malformed `decisionFile`, expecting an error that names the decision path.
   - Evidence: `circling_test.go:493` (no escalation record) and `circling.go:295-298`.

**Tool calls**

1. Grep of docs and tests for the drop wording and for `pairRunState`/`RunStatus` in test files: the manifest held no test search.
2. Grep of `RunState` readers in relayengine, `pattern/PATTERN-run-relay.md` and the bolt stencils: the manifest lacked the other readers and the pattern background.
3. Read of `internal/relayengine/held.go:120-170`, `pattern/PATTERN-run-relay.md` and `docs/overview.md:2670-2700`: the hold path and the surrounding doc text were not in context.
4. Read of `internal/shedadapters/circling_test.go:463-569`: the full table rows, of which context held only the diff hunks.

No throwaway repository was created.
