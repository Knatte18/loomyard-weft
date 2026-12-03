```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find everything outside the touched lines that reads or describes it, and report any member the diff leaves wrong.

**Affected set, per change:**

1. **`doc.go:520-521`, when the stays-local line prints.**
   - `farmroute.go:162-164` (`asksForFarm` comment): updated in this diff, and it agrees with the new doc text.
   - `run.go:614-615` (the print site): the doc text matches it.
   - `doc.go:505` and `doc.go:509`: not changed, and still accurate.
   - `internal/gateslot/template.yaml:17` (the tier `farm` key help, "whatever beam.gate_host says, while a call's --host farm still sends them"): describes placement, not the line, so it stays correct.
   - `docs/research/farm-dotnet-live-trial.md:9` and `docs/research/README.md:241` ("prints why a tier run that --host farm or beam.gate_host asks the farm for stays on this machine"): these are study outcome preambles that record history, and "asks the farm for" is still true under the narrowed reading. No change is forced.
   - `dobbyengine/template.yaml:13` (`gate_host` help, "tier runs of the task's worktree"): a task worktree is a hub worktree, so this is consistent.
   - `cli.go:224` (`testRequest.host` field comment): left wrong. See the finding below.

2. **`farmroute.go:162-164`, the `asksForFarm` comment.**
   - Its only caller is `run.go:614`, which is consistent. No test or doc quotes the comment.

3. **`run.go:495-497`, the `placeOn` field comment.**
   - Writer: `run.go:198-199`, which matches the comment.
   - Readers: `farmroute.go:136` and `:166`, and `farmchoice.go:110` and `:199`. All are consistent with "empty, read as auto".
   - Test field comment at `farmroute_integration_linux_test.go:103` ("where the call's beam.gate_host places its tier runs"): it sets the field directly, which is still accurate.
   - Sibling comment `cli.go:224` makes the same claim about the empty `--host` value. It is not updated (see the finding).

4. **`TestRunFarmFallsBackAndRerunsLocally`, the two added rows plus the `hostFlag`, `farmDisabled` and `silent` fields.**
   - Only this test reads the new fields. No fixture or other test asserts these rows.
   - The existing assertions are unchanged. `Enabled: !tt.farmDisabled` keeps `true` for every existing row, so nothing is loosened and no `Loosened-Check` trailer is needed.

**Rules and commits:**
- No PATTERN changes are declared, and none land.
- `PATTERN-config-key-names`: the new comments name `beam.gate_host`, `gate.farm.enabled` and `--host` in full.
- Commit messages: the range carries no trailers and none is required. The record says no bug is fixed, so no `Root-Cause:` trailer is needed. The claims in b71ce7aab match the diff.

**Findings:**

- **LOW, consistency.** `internal/gatecli/cli.go:224`: the `testRequest.host` comment says "empty reads beam.gate_host". The code reads the setting only when the call runs in the hub's own worktree with both farm keys set (evidence: `internal/gatecli/run.go:198-199`). The diff corrected this same over-claim in the `placeOn` comment (`run.go:496-497`) and in `asksForFarm` (`farmroute.go:163`), but left this sibling comment saying more than the code does.
  - Fix: "empty reads beam.gate_host in the hub's own worktree with the farm on, and places as auto otherwise", or similar.

Tool calls:
1. A grep over the repository's md, go, yaml and template files for the stays-local line text and `gate_host`. My context lacked the docs, templates and specs outside `internal/gatecli` that describe the changed text.

No throwaway repositories were created.
