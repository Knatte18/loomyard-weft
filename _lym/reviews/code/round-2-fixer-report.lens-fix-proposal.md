```yaml
lens: fix-proposal
outcome: reported
```

**Task:** fix-proposal lens, challenging the review's proposals the fixer carried out (F1 option (a), F3, F6).

1. **MEDIUM. F1, `seamchild.go#writeRunSettings` (existing file wins and is never recorded).** From the second Call on, the keys the producer itself added to an operator's file also count as the operator's.
   - **Case:** `loom.local.yaml` holds one operator key, and every profile names `loom`. The first Call writes the merged file with the keys from the profile of recipe X. The row then goes Stuck after the writes, either on `ErrUnsupportedChildRecipe`/`ErrUnknownRecipe` from `WriteSeed` or on a failed `CommitSeed`.
   - **Result:** the parent corrects the task's type, profile or `run_settings` and reruns. `laid = Merge(newPrepared, existing)` lets every old X value beat the corrected one. If the new settings drop `loom`, the old task keys stay for good, because the module was never recorded.
   - **Evidence:** `Call` runs `writeRunSettings` before `ChildDriver`, `WriteSeed` and `CommitSeed`. The summary admits that a corrected setting "does not replace a key such a file already holds", but not that those keys include ones the step added itself, possibly from the wrong recipe's profile. The reviewer's "leave the module out of the record" causes this. Keeping what was laid on the earlier Call, for example stripping it from the file before laying again, would avoid it.

2. **LOW. F1, the ownership test (`!slices.Contains(earlier, module)`).** The new claim "a named module's file that another writer made keeps every key it holds" (`battenshed/doc.go`, `deps.go`, `seamchild.go`) does not hold after a failed Call.
   - `possiblyWritten` records every owned module before any write. If an earlier module's `WriteLocalOverride` fails, a later one such as `loom` is recorded but never written.
   - An operator who then creates `loom.local.yaml` has it overwritten whole on the rerun, or removed if the settings drop `loom`.

3. **LOW. F1, "gains the settings' other keys" (summary, `doc.go`, `seamchild.go`, `deps.go`).** `yamlengine.Merge` with `spec.OpenMaps`/`WholeEntries` carries an open map or a whole entry from the file whole. The task's other entries under that key are dropped, not gained. Only the `layLocalOverride` comment says so.

4. **LOW. F3, wording at the newly reachable halt (`verifywindow.go#changeTime`, `verify.go#changedSince`).**
   - `At` is now also set for a session that never returned, for example when the pass was killed mid-judge. The next reason still says "after the guard halted the **returned** judge session at …".
   - The `changedSince` doc sentence "so a change made after the guard halted a returned session reads as another process's" was left as it was, narrower than the condition added a few lines below it.

**F6:** no findings.

Tool calls (2 of 6):
- Grep for `configengine.LocalFile(` and `runMarkerSuffixes`/`ClearRunMarkers`: my context lacked the other writers of local overrides and whether the written-overrides record is cleared on a fresh seed. It is not cleared, so no finding there.
- Grep for local-override creators in fabric, batten, beam and ide, plus `placeaccount.go`: my context lacked whether worktree creation itself makes local files that would now win over task settings. I found no such creator in those packages.

No throwaway repositories created.
