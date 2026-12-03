```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check (fix-code-correctness lens) of this round's code changes.

Findings:

1. LOW — `internal/battencli/runsettings.go` `layLocalOverride`, `internal/battenshed/seamchild.go` `writeRunSettings`: the merged document is written without being re-validated.
   - `prepareRunSettings` validates the settings, and `configreg.LayerRunSettings` runs `checkLocalDocument` again on its own merge (`internal/configreg/runsettings.go`). The new merge with the operator's file has no such check.
   - Concrete input: the operator's `loom.local.yaml` and the profile's block each pass alone, but together they break a cross-key budget rule (`loomengine.ValidateLocalValues` → `reviewbudget.CheckLocal`; I did not read whether it has one that two separately valid halves can break).
   - Seed-Child would then write the file, and the failure would show later as a load error (`ChildDriver` hard error, or in the child) instead of Stuck with a way forward.

2. LOW — `internal/driftengine/verifywindow.go` `changeTime`: the message says "after the guard halted the returned judge session", but `GuardHalt.At` can now be set for a session that never returned.
   - Case: the pass dies mid-judge with no `EndedAt`, a resume check names a change with no live chair and records `At`, and the next check prints "returned".
   - The doc comment and `records.go` were changed to "stopped" / "no longer running"; the string was not. The new `NoLiveChairTellsALaterWriteAsAnotherProcesss` row is exactly this never-returned case and asserts only "so by another process".

3. LOW — `seamchild.go` `writeRunSettings` comment ("A local file this producer never wrote is never removed") and `deps.go` `RemoveLocalOverrides` ("only modules whose file an earlier Call made"): this does not hold after a partly failed write loop.
   - `possiblyWritten` records every owned module before the loop. If writing `beam` fails, `loom` is recorded but never written.
   - An operator `loom.local.yaml` set after that is then in `earlier`, so the next Call skips `LayLocalOverride` and overwrites it, or removes it if the settings no longer name `loom`.
   - The record design predates this round; the new ownership test (`!slices.Contains(earlier, module)`) now also decides key-keeping from it.

No other breakage found:
- All `SeedChildDeps` constructors I saw carry the new seam.
- I found no writer of a task-worktree local file ahead of Seed-Child in the greps below, and the run-settings integration test starts with no such file. Integration tiers were not run by this round's gate.
- The `recordGuardHalt` switch matches the old behaviour for the returned, clean and live-chair inputs; a recorded `EndedAt` still leaves `At` empty.
- The reverted `resumeJudgeSession` order is reached only after `settleOpenSession` has restamped, or with a lost snapshot.
- The file splits vet clean and pass tier0.

Extra tool calls (4):
- grep for local-override writers: the context did not show who else writes `<module>.local.yaml`.
- grep of worktree-creation packages and battencli integration tests for local files: needed to rule out creation-time files that would now win over run settings.
- read of `accountpick_integration_test.go`: its local-file writes were not in context (they target the prime, so no issue).
- read of `lifecycle_integration_test.go` spans and `loomengine` `ValidateLocalValues`: integration assertions on seeded local files and the local value check were not in context.

No throwaway repositories created.
