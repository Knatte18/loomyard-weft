```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths lens over D1 to D20, tracing which code that already runs also writes, resets or reads what each decision introduces.

**Paths traced**

| Decision | Existing path | Result |
|---|---|---|
| D2 | `boardengine.UpsertTask` gives a new task the draft status, and `lym review` releases with a second write that `file` leaves out | survives |
| D4, D15 | `StopStepRuns` and `StopOrphanedStepRuns`, run after a driver crash or watchdog kill, stop only runs tied to the step. The tie is set on loom's own runner. A lead started from the coordinator's Bash has none in the record, so it would be listed as untied and left running | survives |
| D4, D15 | `sweepOrphansOpportunistic` at each start removes only run directories whose strand reed no longer tracks, and keeps the resumed run's own | survives |
| D15 | A covered pause stops the coordinator through the Sampler-Session row (`stopLive`) and resumes it with `ensureSession` | survives, stated in D15 |
| D15 | `Spec.validate` refuses an output file that exists | survives through the raised attempt |
| D5 | `PrepareRunSettings` runs `checkLocalDocument` on the layer | consistent with the Guard-key rule; I did not read that function's body |
| D8 | The standing subagent passage in lead and coordinator launches | survives, stated in D8 |
| D10 | `fabric.commit` refuses while a merge is in progress | survives, since `refresh` refuses while a block is claimed |
| D15, D16 | The merge dirt guard reads tracked code paths only, so uncommitted `_lym/rewrite/` state does not block `refresh` | survives |
| D16 | `MergeAbort` refuses once the conclude may have landed | survives, stated in D16 |
| D17 | `judgeDone` clears the done flag on a dirty checkout and mails the session. The commit it asks for moves `HEAD`, so the pass lapses and `finish` runs again | survives |
| D17 | The format step after the Sampler-Session row | **breaks**, finding 1 |
| D18, D19 | The gate's `LintCommitRange`, the gate failure report's `Lint` and the `lint-comments` verb | survives, stated in D19 |

**Findings**

1. **MEDIUM, design**, `_lym/discussion/decision-record.md:527` (D17, Bound)
   - **Summary:** D17 says the format step after the pass may commit only whitespace changes, but the same step first removes unused imports where the hub's gate config asks for it. That commits a code change after the text campaign's proof has passed.
   - **Evidence:**
     - `internal/loomcli/formatstep.go:24-88`: `formatStepOf` runs `removeImports` and then `format`, the first whenever `gate.unused_imports.remove` is true.
     - `internal/unusedimports/doc.go:4`: "A removal is a lint fix, not formatting: it changes code, and a wrong one breaks the build."
     - The same doc: a removal is checked by one build and no test run, and can take an import that only code the build skips needs.
     - `internal/langtable/languages.yaml`: the `dotnet` row has `import_remover: dotnet-style`.
   - **Counterexample:** a text campaign in a .NET hub with the key on. It touches comments in a `.cs` file that already has an unused `using`. `finish` passes, the row ends, and the step commits the removed `using`. The landed diff then holds a code change, which the comments-only proof exists to rule out. D17's rationale, "A formatter keeps behavior", does not cover it.
   - **Fix:** in D17's Bound, name the import removal beside the formatting, with its key and its build check. Then either accept it for both campaigns with Finalize's gate as the judge, or have the step skip the removal in a worktree with a text rewrite.

**Tool calls**

1. `mergeguards.go` and `readGuards`: my context showed the call to `pairDirtyReasonThrough`, not whether it counts the records side.
2. `run.go` and `stepstop.go`: the orphan sweep and the step stops were named in `doc.go` only.
3. Callers of the step stops, the sampler recipe's rows, and users of `sourceformat` and `unusedimports`: not in the manifest.
4. `loomcli/formatstep.go` and `unusedimports/doc.go`: one hop past the row's format step.
5. `loomcli/looparm.go` and where the step tie is set: needed to tell whether a lead is tied to the row's step.
6. A search for pause, usage-limit and records-cleanup writers: it turned up no further path that touches the rewrite's state.

I created no throwaway repository.
