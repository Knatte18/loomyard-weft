```yaml
lens: code-correctness
outcome: reported
```

Task: run every function, branch and error path the diff adds or changes, for the code-correctness lens.

**List**

| Function or branch | Case run | Result |
|---|---|---|
| `ReadRunOutputs`, absent root | no `.lym/shuttle` | correct: nil, nil, then the verb's refusal |
| `ReadRunOutputs`, `ReadDir` failure | permission denied | correct: wrapped and returned |
| Entry filter | plain files, `manifests`, a directory with no `run.json` | correct: skipped |
| Unreadable record | the caller's own `run.json` does not decode | **incorrect**, F2 |
| Own match, reused name | old `died` record and a newer run of the same name | correct: newest `CreatedAt` wins; a live holder makes reed number the new name |
| Own match, terminal outcome | `died` or `stopped` record, agent still writing | correct |
| Own match, relaunched run | record's `StrandName` rewritten | correct |
| Own match, resumed driver | driver woken by `driverResumeLine` | **incorrect**, F1 |
| Own match, equal `CreatedAt` | two same-name records in one second | first in directory order wins; unreachable in practice (5 s retry delay) |
| Empty `strandName` | human shell | correct: the own rule is skipped |
| Tied fallback | no tied run; nil `Step`; two runs of one step | correct: no nil dereference, sorted by name |
| `&rs` pointers | several records | correct: `rs` is declared per iteration |
| `runOutputsOf` | empty `StrandName`, empty `OutputFiles` | correct: guid fallback, and the verb prints `[]` |
| `outputPathsCmd` errors | failed `CwdFrom`, `ResolveInside`, `LoadConfig`, `ReadRunOutputs` | correct: each is reported once with exit 1 |
| `outputPathsCmd`, nothing found | prime with no run | correct: refusal with a way forward |
| `resolvePersistentPreRun`, output-paths | cwd above the anchor; cwd error; cwd outside git | correct: reconciles when it resolves, then returns; the verb reports the error |
| `resolvePersistentPreRun`, other verbs | `lint-comments`, `status` | correct: unchanged |
| `newLoomCLI` `strandName` | variable unset | correct: empty |
| `ResolveWithin` via `resolveTolerant(…, true)` | beside the anchor; sibling | correct: same as before |
| `ResolveInside` | root, beside, below, `_lym` link, sibling, non-repo | correct |
| `ResolveInside` from `.scratch` | link into the records sibling's `.lym/scratch` | correct: resolves to the owner worktree |

**Findings**

**F1. MEDIUM, design, `internal/shuttleengine/runoutputs.go:35` (`ReadRunOutputs`)**
- **Summary:** for a resumed driver, the verb prints the stop-report path of the first attempt, not the one the driver must now write.
- **Trace:**
  1. `driverSpec` records `OutputFiles: [reportPath]` at launch (`internal/loomcli/driverspec.go:58`).
  2. On resume, `resumeReportPath` mints a fresh path and stores it only in the resume-report file (`internal/loomcli/driverresume.go:50-54`). `driverResumeLine` tells the driver to write there (`internal/loomcli/driverresumeline.go:19-23`).
  3. Nothing I read updates the run record, so the verb still returns the launch path.
  4. The edit directive tells the driver to write to the printed path and never to a remembered one. For an unlisted file it points to `prompt_path`, which also holds the launch path.
- **Effect:** a driver that follows the directive overwrites the earlier stop report. The `stop_report` that `lym loom resume` returned (`internal/loomcli/resume.go:202`) then never appears. The driver stencil's `## Resume` section says the opposite of the directive.
- **Possible fix:** update the record's `OutputFiles` on resume, or except a path a later lym message names from the directive. The first needs a check of every reader of `OutputFiles`, such as the completion check.

**F2. LOW, design, `internal/shuttleengine/runoutputs.go:50-54`**
- **Summary:** when the caller's own record cannot be read, the verb answers with other agents' files and reports success.
- **Trace:** with `strandName` = `x:darn` and a `run.json` that fails to decode or lock, the loop logs and continues. `own` stays nil, and the tied fallback returns the other running agents of the newest step with exit 0. The failure reaches only the log. The same happens to any strand with no record.
- **Effect:** the `strand` field is the only sign that the paths belong to someone else, and the directive does not tell the agent to check it.
- **Possible fix:** when `strandName` is set, no record matches and a record was unreadable, return an error naming the run directory.

**Tool calls**
- `state.ReadJSON`, the `.scratch`, `.lym` and `_lym` links, and the readers of `stop_report`: my context lacked the reader's lock failure path, the link targets and who uses the resumed report path.
- Mentions of the run records in the tent code, and the body of `resumeReportPath`: my context lacked both. The search showed no rule on reading run records from a tent, so I did not settle that case.

I created no throwaway repository.
