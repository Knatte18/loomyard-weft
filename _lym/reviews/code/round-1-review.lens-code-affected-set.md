```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I checked everything that calls, reads or describes it, and whether the diff left any of it wrong.

**Per change, the set found, covered or not**

- **`BatchState.BegunAt` / `EndedAt` (`begunAt`, `endedAt` keys).**
  - Readers: `runplan.Progress` (covered) and `CarriedBegunAt` (covered).
  - Writers: Webster `BeginBatch`, `recoverSpawn`, `RecordBatch`, `RecheckFailedBatch`, `PersistRecoveryTerminal` and `failBatch`, plus Weaver `beginBatch`, `checkRecordable` and `recordDoneWithoutSpawn`. Every terminal write now goes through `MarkTerminal`; grep finds no other `.Terminal = true`.
  - Docs: `contracts/specs/implementer-spec.md:12-14` and the `internal/runplan/doc.go` paragraph (covered). No spec or doc lists the batch-record keys (`spawnedAt` appears only in `docs/research`), so none goes stale.
  - Rules: PATTERN-tolerant-records holds, since the keys are optional with `omitempty`. PATTERN-sole-parsers is untouched, since no new on-disk format is added.
  - Covered.
- **`pairImplementer` signature (now returns `*runplan.State`).** Callers are `wire.go:826` (`fixerTimeout`) and `overview.go:408` (`resolveChildImplementer`). Both are updated. Covered.
- **`DobbyRunCells.childImplementer` signature.** Its only assignment is `overview.go:320`, and grep finds no test that replaces it. Covered.
- **`RunCells.Batches` and the `DobbyLines` output.** Covered, with one gap:
  - `DobbyLines` and its doc comment (covered).
  - Callers `overviewDobbyLines` and `beamcli` `statusCmd` (`cli.go:410`). The behaviour is covered, but the `lym beam status` help is not updated (finding 2).
  - Tests `overviewdobby_test.go` and `overview_test.go` (covered).
  - Docs: the `docs/overview.md:835` tapestry paragraph (covered), but the batten-overview pane paragraph at `docs/overview.md:1819-1824` is not updated (finding 1).
- **`overview` command help.** Updated at `overview.go:671-676`. Covered.
- **Named constants (PATTERN-code-conventions).** The batch state words and the count format are named constants. Covered.
- **Tests and tiers (PATTERN-test-speed).** The new tests carry `tiergate.Require(t, 0)` and `t.Parallel`. Covered.
- **Declared PATTERN changes.** The directive declares none, so nothing is owed.
- **Commit messages.** The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is owed: the answer key asks for no bug fix, and no assertion was loosened. The `fix:` commit `4d2a8e0` only rewraps comments. Covered.

**Findings**

1. **LOW, consistency.** `docs/overview.md:1819-1824`: the batten-overview pane paragraph lists what each run line draws but leaves out the batch lines the diff now draws under a run at the Weave row. They are described only at `docs/overview.md:835`.
   - Evidence: `docs/overview.md:1819-1820` ("It draws each run it drives once, with its state, stage, time in stage and last pass.") against `internal/battencli/overviewdobby.go:90-92`.
2. **LOW, consistency.** `internal/beamcli/cli.go:339-350`: the `lym beam status` help lists what each run shows (state, stage, time in the stage, last pass, landing notice). `DobbyLines` now prints the batch lines under the run as well, so the help leaves them out.
   - Evidence: `internal/beamcli/cli.go:339-342` and `internal/beamcli/cli.go:410` against `internal/battencli/overviewdobby.go:90-92`.

**Tool calls**

1. Grepped `.md` files for `spawnedAt`, overview and beam-status mentions, and test files for `RunCells`/`DobbyLines`. The manifest had not covered docs, specs or fixtures that describe the record keys and the overview output.
2. Read the `docs/overview.md` overview-pane paragraph, the `beamcli` `statusCmd` help and spec mentions of batch-record fields. The manifest held the `beamcli` caller but not its help text, and not that doc paragraph.

I created no throwaway repositories.
