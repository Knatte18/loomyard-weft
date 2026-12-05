```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each changed output, find what reads or asserts it and report anything the diff left wrong.

**What reads each change, and whether it is covered**
- **`renderTargetList`, new in `targetlist.go`:** its only callers are the seven call sites in the diff. It is tested in `targetlist_test.go`. Covered.
- **`narrowedSteps` and `farmRunRequest` "no package of … does not run there" line:** asserted by `internal/gatecli/testtargets_test.go:101,107`, which pass a single target (`./b`). That is below the limit, so the line comes out the same. Covered.
- **`withEditedTiers` "edits test files in" line:** asserted by `cardtiers_test.go:78` (`a, nested`) and `scopes_integration_test.go:1058` (`lib`). Both lists are short and unchanged. Covered.
- **`budgetRerun` re-run line:** only `budget.go` writes it, and no test asserts its text. The grep hits in `gateslot/runlog.go:159,500` and `farmroute.go:338` are comments. Nothing parses the line back out of the run log, which still gets the whole list. Covered.
- **`budgetRerun` failure cause:** read by `failurereport.go:391`, which prints it in the stderr failure report. It does not reach a run record. Covered.
- **`tiers.go` refusal wording:** asserted by `tiers_test.go:584`, which the diff updates. A grep of `.go`, `.md`, `.tmpl` and `.yaml` finds no other quote of the old `so the targets X reach` wording. Covered.
- **`only.go` marked-scope refusal and `narrowedLine`:** asserted by `only_test.go` (in the grep hit list) with short lists. Covered.
- **`tierSite` label:** written into the holder and wait records at `run.go:866,892` and `farmchoice.go:286`. It is read for display only by `fabriccli/anchordeps.go:239`, `beamcli/dobbydeps.go:123` and `loomcli/reviewstatus.go:63,97,138`, and logged by `gateslot/pool.go:188,194,233,252,259`. Tests at `test_integration_test.go:1622,1650,1751` use short labels such as `lym gate test tier0 ./held`. Nothing compares, parses or keys on the label's target text. Covered, except for the doc and log points under Findings.
- **`doc.go` paragraph:** a grep of PATTERN.md, `pattern/` and docs finds no rule document describing the site label or these lines, so nothing there is left stale.
- **`fslink` and `lymcwd` allowlist entries:** both keys exist on disk as `docs/research/platform/account-dir-trials/{session,grants}/main.go`, so no stale key.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Commit messages:** neither commit carries a `Pattern-Departure:` trailer.

**Findings**

1. **LOW, consistency, `internal/gateslot/wait.go:23` (and `internal/gateslot/pool.go:79`).** The `Site` field doc still says "Site is the `lym gate test` command". A `lym gate test` call over more than eight targets now writes a summary such as `lym gate test tier0 9 targets under ./internal`, which is no longer the command. Evidence: `wait.go:23-24` and `pool.go:79-80` as grepped; `run.go:886` (`tierSite`) now uses `renderTargetList`.
2. **LOW, consistency, `internal/gatecli/run.go:886` (`tierSite`).** The summarized label reaches lym's log through the pool's wait-start and wait-end log lines, which log `h.Site`. The decision record says "No change to logs or run records", and the new `doc.go` paragraph says only that "the run log and the run record keep every target". That is true of the gate run log, but lym's own log now gets the summary for slot waits. Evidence: `internal/gateslot/pool.go:188,194,233,252,259` log `h.Site`; decision record line 19; `doc.go` diff lines 49–52.

No throwaway repositories created.

Tool calls:
1. Grepped tests, docs and stencils for every changed line's wording, plus tests of the `tierSite` label. The manifest had not searched the tests and stencils that assert these lines.
2. Grepped the `runlog.go` and `farmroute.go` hits and every "over its time budget" site, to check whether a non-test reader parses the budget line.
3. Grepped PATTERN.md, `pattern/` and docs for rule documents describing the site label.
