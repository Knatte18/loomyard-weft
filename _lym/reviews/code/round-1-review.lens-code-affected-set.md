```yaml
lens: code-affected-set
outcome: reported
```

I reviewed what the diff's changes force outside the lines it touches. Two findings, both LOW.

**Per change: what reads it, and whether the diff covers it**

- **`tenter.NewEventWriter` gains a label argument.** Its callers are `internal/restorebytes/measure.go:74` and `internal/tenternetdoc/tenternetdoc_test.go:131`. Both are updated. Covered.
- **tenter pin v0.16.0 → v0.17.0.**
  - `go.mod` and `go.sum` are updated.
  - The `cmd/lym/main_test.go:258` usage pin matches v0.17.0's `cli/command.go:233`.
  - The citation in `internal/tenting/missinglayer.go` is updated. v0.17.0's `cli/command.go:601` still prints the line it cites.
  - The remaining v0.16.0 mentions are historical and need no change: `docs/tenter-network.md:126`, `docs/research/tent-grants-by-tool-query.md:9` and `docs/research/README.md:451`.
  - Covered.
- **Pane line shape (`--label` before `--`).**
  - The one reader is `tenting.Unwrap` → `cutTenterStart` → `cutLabel`, called from `shuttleengine/tenter.go:611`. A new `TestUnwrap` row covers it.
  - `pattern/PATTERN-sole-parsers.md:40-41` still holds, since `Line` writes the shape `Unwrap` reads.
  - Tests asserting the shape: `shuttleengine/tenter_test.go` is updated. `accountrelaunch_test.go:267` checks only a prefix and `creelcli/smoke_broker_test.go:812` only `Contains`, so neither is affected.
  - The shellguard strand-name row (`internal/shellguard/rows.go:563-587`) guards agent Bash payloads, not pane lines. Not affected.
  - Covered.
- **`Confinement.Label` and `PaneStrand` in `runArgs` / `Argv`.** The `Argv` callers (`claudecli/machine.go:387` and the check start) take the plain label. A test row is added. Covered.
- **The `label` key on the event record.** `tenterEvent` reads it. Under PATTERN-tolerant-records an older reader ignores the unknown key. Covered.
- **New `internal/tenting` import in dobbyengine.** The `seam_enforcement_test.go` allowlist is updated. The trailer's adequacy is finding 2.
- **`dobbyengine/doc.go` file length.** It stays at 1000 lines, both at base and HEAD, which PATTERN-file-length allows. Covered.
- **What the alert says and when it is skipped.**
  - `docs/tenter-network.md:133-141`, `dobbyengine/doc.go:724-730`, the `tenterbudget.go` header and `rig_test.go:2647` attribution are updated.
  - `docs/overview.md:1177` is not updated (finding 1).
  - The `docs/overview.md:330` package row ("alerts the orch and Slack on tenter's budget events") is still accurate as a summary.
- **Package docs.** The `tenting.go` package doc and `shuttleengine/tenter.go` header are updated. The `docs/overview.md:465` tenting row is still accurate. Covered.
- **Declared PATTERN changes.** None are declared, and `PATTERN.md` is not edited. Nothing to land.

**Findings**

1. **LOW · consistency · `docs/overview.md:1177`**
   - The line still says the prime's dobby sends each budget event of tenter's proxy to the orch, which is no longer true.
   - The diff's `tenterbudget.go:206-209` (`source.foreign(event)`) now skips events whose label names another hub, as `docs/tenter-network.md:136` states.
   - Fix: say the prime sends each budget event of its own hub's starts, and of unlabelled starts.
2. **LOW · consistency · commit f532eec7 trailer (`internal/dobbyengine/seam_enforcement_test.go:52`)**
   - The trailer `Loosened-Check: TestToldGeometryInvariant_AllowlistOnly — internal/tenting added to the import allowlist` gives as its cause that the test reported the import. That is an observation, not a measured cause.
   - Mitigating: the allowlist already admits `internal/shuttleengine` (`seam_enforcement_test.go:44`), which imports `internal/tenting` itself, so the widening adds no new path to geometry resolution.
   - The handler should judge whether an allowlist entry counts as a "limit" under the Loosened-checks rule.
   - If it does, the fix is to name that reason, the existing transitive dependency, in the change description.

**Tool calls**

1. One grep, four parts:
   - where else "another hub's" alert wording appears, which the manifest lacked;
   - every `NewEventWriter` caller, to confirm all are updated;
   - the shellguard row for `LYM_STRAND_NAME`, a reader of the strand-name variable the manifest did not include;
   - the sole-parsers background, for the pane-line parser rule.
2. The sole-parsers pane-line entry and other docs describing budget alerts, to find doc readers of the alert behaviour.
3. `docs/overview.md:1170-1190`, the alert paragraph the search found.
4. tenter v0.17.0's source for the missing-layer line, to check the bumped citation in `missinglayer.go`.

I created no throwaway repository.
