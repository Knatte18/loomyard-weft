```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of this round's fixes for F1, F3 and F6.

Findings left unchecked: none. F5 is decision-class and was not changed.

Coverage:
- **F1:** every `SeedChildDeps` construction site gets `LayLocalOverride`, either as a literal or through `withNoRunSettings`, and the `wiring_seams_test.go` row is there. The search for statements about seeding overrides showed no remaining one that the new behaviour makes false.
- **F3:** `changedSince` has two callers and `recordGuardHalt` one, and all are covered.
- **F6:** one sibling statement about the kept ask copies is stale (finding 1).

Findings:

1. **LOW**: `internal/driftengine/judgesnapshot.go`, `TakeJudgeSnapshot` doc comment (around lines 161-162).
   - It still says "So does a copy of the decision record … and a copy of the kept parent-review ask record of Deps.JudgeParent when the records checkout holds one."
   - The code no longer makes that second copy: the function body copies only the untracked files and the decision record, and commit `35dd28422` says "the snapshot no longer copies the ask record".
   - This round edited the neighbouring kept-ask comment (`keptAsksDir`) and the `doc.go` twin, but left this sentence. The fix is to delete that clause.

2. **LOW**: `internal/driftengine/verifywindow.go`, the `changeTime` message "after the guard halted the returned judge session at %s".
   - With this round's `endsWindow = !live` path, `GuardHalt.At` is now also set for a session that never returned, such as a pass that died mid-judge with no chair live and no `EndedAt`.
   - In that case the halt text calls the session "returned". The `changeTime` and `GuardHalt.At` comments were reworded to "no longer running" or "stopped", but the message was not.
   - The new `NoLiveChairTellsALaterWriteAsAnotherProcesss` row drives exactly this case and asserts only "so by another process".
   - The `changedSince` doc line "so a change made after the guard halted a returned session reads as another process's" (`verify.go`, around line 697) is narrow in the same way, though the two sentences added below it cover the new case.

Tool calls (4):
- grep for `SeedChildDeps{`, `WriteLocalOverride:` and `LayLocalOverride`: my context did not show the full set of construction sites after the edits.
- grep for statements about seeding or overwriting local overrides across code and docs: my context had only the `battenshed` ones.
- grep for `changedSince`, `recordGuardHalt` and window or halt wording: my context lacked a repository-wide list of callers and descriptions.
- grep for kept-ask copy and rewrite claims: my context lacked a repository-wide list.

No throwaway repositories created.
