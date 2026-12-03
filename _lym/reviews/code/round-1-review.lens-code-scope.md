```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the goal points of the board entry in the decision record.

**Per change**
- **C1:** guard in `setModule`'s `LayerLocal` case (`internal/configcli/configcli.go:276-279`), which covers a local `--set` and `--unset`. Traces to G1. The `--unset` route goes beyond the Fix's literal `--set`. The Seen paragraph frames the defect as a `lym config <module> --layer local` override set while the run starts, and an `--unset` loses its write to the same rewrite. So this is within G1's purpose, not unrequested scope.
- **C2:** guard in `editOne`'s `LayerLocal` case (`internal/configcli/configcli.go:158-161`), the editor save and the menu save through `menu.go:78`. Traces to G1 on the same reasoning as C1: an editor save is a local override the rewrite loses.
- **C3:** `refuseLocalWriteBeforeSeedChild` (`internal/configcli/configcli.go:350-373`). Traces to G1. Its refusal names the row (`Seed-Child`) and says "retry once the Seed-Child row is Done".
- **C4:** `internal/configcli/doc.go:147-150` documents the refusal. Forced by C1–C3.
- **C5:** Seed-Child paragraph in `internal/battenshed/doc.go:82-84,89`. Traces to G2.
- **C6:** `RemoveLocalOverrides` comment in `internal/battenshed/deps.go:377-378`. Traces to G3.
- **C7:** `writeRunSettings` comment in `internal/battenshed/seamchild.go:151`. It drops the same "an override set while the run starts survives" clause that G2 removes from `doc.go`, so it is forced by the same stale claim.
- **C8:** new step in `TestConfigOverRealHub` (`configcli_integration_test.go:779-831`). Forced by C1/C3 as their test. The second commit, a845fca, adds the type label the seeded board task needs, and is part of this test too.

**Per decision**
- **G1** (refuse a local write in a task worktree before Seed-Child is Done, naming the row and saying to retry once Done): built by C1, C2 and C3.
- **G2** (update the Seed-Child paragraph in `internal/battenshed/doc.go`): built by C5.
- **G3** (update the `RemoveLocalOverrides` comment in `deps.go`): built by C6.
- The record has no `Added after Discussion` entries.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

Tool calls: none; the inherited context held the record, the diff pieces and the code.
Throwaway repositories created: none.
