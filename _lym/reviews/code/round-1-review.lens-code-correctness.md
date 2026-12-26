```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `noChangeCheck.Call`, entry | context already cancelled | Correct: returns the `entryErr` error and reads nothing. |
| `Call`, read | cancelled during the read, with and without a read error | Correct: the cancel error wins, the run pauses, and a resume calls the row again. |
| `Call`, read error | git or fabric open fails | Correct: the error is wrapped with `%w`, there is no verdict, and a resume repeats the read. |
| `Call`, read error | pair with no origin record, no merge record | Returns an error and does not pass, but the way forward is wrong (finding 2). |
| `Call`, empty result | nil or empty slice | Correct: Done. |
| `Call`, non-empty result | `["a.go","b.go"]` | Correct: Stuck with `Halt`, every path named. |
| Resume after the halt | removal committed, then `lym loom resume` | Correct: `persistHalt` keeps the entered row, so the check runs again. The net diff is empty, so it returns Done. |
| `taskChangedPaths` | no merge record | Correct: the base is the merge base with the local parent, so commits only the parent has are left out. |
| `taskChangedPaths` | merge record present, after a goto back from `Finalize` | Correct: the base is the merge base with the merged tip, so the parent's paths are left out. |
| `taskChangedPaths` | unreadable merge record | Correct: logs a warning and falls back to the parent branch. |
| `taskChangedPaths` | rename, or a change and its revert | Correct: a rename reports both paths, and a reverted change reports none. |
| `taskChangedPaths` | `fabricengine.Open` or the diff fails | Correct: the error is passed up. |
| `dossierFileDeps` after the extraction | same inputs as before | Correct: same behaviour. |
| `wireDarn` | darn seed; config load failure | Correct: the seam is set after a successful load, and a failure returns before it. |
| `noChangeCheckEntry` | nil seam; unknown config key | Correct: each is refused. |
| Entry gate `darn.no_change` | false, true, key missing from the hub file | Correct: skipped to `PR-Review`, called, and filled as false from the template. |
| `darn.dossier` and `darn.no_change` both on | unchanged and changed branch | Correct: `Dossier-File` halts first on a change. Otherwise both rows pass and the landing rows skip. |
| `Config.NoChange` with `ReportDir` set | hub sets `darn.report_dir`, run uses profile `evaluation` | Wrong combination (finding 1). |
| `darnPhases`, `InterruptPolicies` | the new row name | Correct. |

**Findings**

1. **MEDIUM, `design`, `internal/runprofile/template.yaml`, `evaluation.darn.darn`: on a hub whose `darn.yaml` sets `darn.report_dir`, the writer's prompt tells an evaluation to commit a report, and the new row then halts the run for it.**
   - The profile sets only `writer` and `no_change`, so the hub's `report_dir` stays in force.
   - `reportPassage` tests only `Dossier` and `ReportDir` (`internal/darnengine/spec.go:316-329`), so the prompt says to commit the report on the task branch (`darn-fragment-report.md`).
   - `internal/loomshed/nochangecheck.go:44-46` then halts the run.
   - `board-policy-evaluation-spec.md` says its own "commit nothing" wins, so a writer that follows it passes. The conflict is therefore likely to halt runs, not certain to.
   - The shipped default for `report_dir` is empty, so only hubs that set it are affected.
   - Fix: set `report_dir: ""` in the `evaluation` block, and update the row in `TestTemplateDarnOnlyProfiles`.

2. **NIT, `design`, `internal/loomshed/nochangecheck.go:42`: every read failure is called transient with the way forward "re-step".**
   - A pair with no fabric origin record fails the same way on each re-step (`internal/loomcli/start.go:166-168`).
   - `Dossier-File` uses the same wording (`dossierfile.go`, `fail`), and the run stops without passing, so nothing wrong lands.
   - I did not check whether an earlier row already stops such a run.

**Tool calls:** none. No throwaway repository was created.
