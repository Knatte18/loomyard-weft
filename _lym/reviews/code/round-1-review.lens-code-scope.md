```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions** (from the board entry under `## Goal`; the record has no `Added after Discussion` entries):
- **G1 (#326):** a run agent can filter tier 2 in a hub without tmux tests.
- **G2 (#332):** an `[Explicit]` test can be selected under a tier filter.
- **G3 (#338):** the failure report shows every finding, or counts the cut lines and says where they are.
- **G4 (#347):** an over-limit kill line splits binary from descendants, names the largest executables with process counts, and says subprocesses count toward the limit.

**Per change**
- **C1: the tmux-tier refusal moves after config load, go scoper only, for a tier that takes targets.** Traces to G1. Files: `internal/gatecli/run.go` (`tmuxTierRefusal` and the call at line 80; removed from `flagShapeRefusal`), `internal/gatecli/cli_test.go` (`TestTmuxTierRefusal`), `internal/gatecli/doc.go` (refusal paragraph), and `internal/gateslot/startedlines.go` (`TmuxTier` doc, a doc this change forces).
- **C2: a caller's `--filter` replaces the tier filter.** Traces to G2. Files: `internal/gatecli/tiers.go` (`filterArgument`, `renderTierCommand` doc), `internal/gatecli/tiers_unix_test.go` (rows forced by the change), plus docs the change forces: `internal/gatecli/cli.go` help text, `internal/gatecli/doc.go` filter paragraph, `docs/dotnet-hub.md`, and the `gateslot.Tier.Filter` field doc in `internal/gateslot/tiers.go`.
- **C3: failures keep up to `failureKeptLines` lines, count the rest, and the report shortens to `failureShownLines` only when it would overflow.** Traces to G3. Files: `internal/gatecli/counters.go` (`keptLines`, `appendKept`, the vstest `observeFailure`), `internal/gatecli/trx.go` (`nonEmptyLines` replaces `firstLines`), `internal/gatecli/failurereport.go` (`reportLines(shortened)`, `hiddenLinesLine`, the two passes in `renderFailureReport`), tests in `counters_test.go` and `failurereport_test.go`, and the `internal/gatecli/doc.go` failure-report paragraph (forced).
- **C4: the over-limit kill reason gets `treeSplit` and `processCount`, `testTree.started`, and a widened way forward.** Traces to G4. Files: `internal/gaterun/memoryguard.go`, `internal/gaterun/memoryguard_test.go`, `internal/gaterun/doc.go` (forced). The way-forward addition "in the binary or in the processes it starts" traces to G4's "say in the line that subprocesses count toward the limit".
- **C5: commit 2be68ab88 breaks two comments at sentence boundaries.** Forced by the comment lint over C1 to C4's comments.

**Per decision**
- G1 is built by C1.
- G2 is built by C2.
- G3 is built by C3.
- G4 is built by C4.

No change traces to nothing, and no decision is left unbuilt.

**Findings**
1. **LOW, class `scope`.** Location: `internal/gatecli/tiers.go:467-472` (`filterArgument`).
   - Summary: any caller `--filter` now drops the tier's filter, not only a name filter selecting a test. A caller filter such as `Priority=1` on a landing tier silently loses the tier's `Category!=Slow` exclusion.
   - Evidence: the board entry's suggested fix reads "let `lym gate test` run a name-filtered explicit test without the tier's category filter" (`_lym/discussion/decision-record.md:22`). The code replaces the tier filter whenever `callerFilters` is non-empty (`tiers.go:468-471`). The change description defends the wider reading under "Design decisions" (`_lym/landing/summary.md:35-37`), but the entry licenses only the name-filtered case.
   - Fix: either keep it and state the wider behaviour in `docs/dotnet-hub.md` and the help text (both now say "a call that names one test", which describes only the narrow case), or narrow the replacement to a name-selecting filter.

No tool calls made. No throwaway repositories created.
