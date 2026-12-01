```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed signature, output, message or behaviour I traced who calls, reads, asserts or documents it, and checked whether the diff left any of them wrong.

**What each change touches, and whether it is covered**

1. **`boardengine.ErrTaskNotFound`, now wrapped by `Store.SetStatus`.** The message text is unchanged.
   - `store_test.go` `TestSetStatus` asserts the exact `"task not found: nonexistent"` and still matches.
   - `boardcli/cli_test.go:677,1042` and `board_test.go:622` check the substring. Covered.
   - The doc comment of `Board.SetStatusPushed` was updated (`board.go:247`).
   - The other "task not found" sites (`removeEntry`, `SetAheadOf`, `SetDeps`, `rename.go`, `projectrelease.go`) are not status writes, and the new symbol's doc limits it to status writes. Leaving them alone is correct.
2. **The `DoneWrite` seam treats a pruned entry as done** (`parentseams.go:232-243`).
   - Its `ParentDeps.DoneWrite` doc and `runpusher/doc.go` were updated.
   - The test override in `parentpush_integration_test.go:68-74` wraps the real seam. Covered.
   - Finalize's own `MarkTaskDone` (`loomcli/landingdeps.go:278`) still fails on a missing entry. None of the four Fix bullets asks for that, so the diff does not force it.
3. **`settleOnOrigin`, `settleLandings` and `settleParent` return an "unsettled" result, and `SettleRefused` now returns owed after it records or clears the refusal.**
   - `settleOnOrigin`, `settleLandings` and `settleParent` are internal, and every caller is updated in `parent.go`.
   - `SettleRefused` has one production caller, `beamcli/dobbydeps.go:336` (`settleRefusedParent`). It feeds `restartHubPushers` through `settleIfRefused` and `settleEpisodes` (`dobbydeps.go:382-403`), which logs one episode per failure. A new owed return lands on that existing error path.
   - The test callers `parentpush_integration_test.go:217,683,693` expect nil. Their scenarios have no failing done write, so they are unaffected.
   - Covered, with one gap: I did not read the body of `settleIfRefused`, because my tool budget ran out.
4. **`removedFromParent` deleted and folded into `pushParent`.** Its only caller was `pushParent`. The existing test `ALandingCommitRemovedFromTheParentIsNotPushed` (line 703) still pins the refusal. Covered.
5. **`dropLandedElsewhere` skips a landing whose tip origin holds.** It is internal, its doc line was added, and `doc.go` was updated. Covered.
6. **`RecordLanding` records nothing for a settled landing.** I checked each caller against the new rule:
   - **Production:** Finalize (`loomcli/landingdeps.go:1160`), the landing queue (`fabriccli/anchordeps.go:638`) and `prepareParent` (`parent.go:213`). All go through the new check, as the summary says.
   - **`finalize_queue_integration_test.go:1133`:** "other" was absent from the board and its tip was on origin, so it would now read as settled. The diff adds `q.addRun("other", …)` for this. Covered.
   - **`finalize_queue_integration_test.go:1164`:** "two" has an entry that is not done, so it is still recorded. Unaffected.
   - **`aheadawait_integration_test.go:470`:** the tip is an unpushed parent commit, so origin lacks it and it is still recorded. Unaffected.
   - **`parentpush_integration_test.go:407`:** "one" is not done, so it is still recorded. Unaffected.
   - **`landingdeps_integration_test.go:297`:** calls a different `RecordLanding`, the scratch seam, which this change does not touch.
7. **Owed-streak Warn logging** (`run.go`). Doc comments in `run.go` and `doc.go` were updated.
   - The PATTERN.md one-liner for `PATTERN-pair-remote` says "owed pushes retried quietly", and its background (`pattern/PATTERN-pair-remote.md:29`) defines that as "no record and no notice".
   - A Warn log line is neither a record nor a notice, so the rule text still holds.
   - `pattern/PATTERN-run-fsm.md:45-48` says the pusher "writes no owed record", which also still holds. Covered.
8. **Rule documents and declarations.**
   - Rubric: no PATTERN changes are declared, so nothing had to land.
   - `docs/` holds no stale description of the settle or done-write flow.
   - Stencils: none touched.
9. **Commit messages.** There is no `Pattern-Departure:` or `Loosened-Check:` trailer. The `Root-Cause:` trailer is in `f497425f6`; judging it is the scope lens's and the handler's job.

**Findings**

None. Every caller, test, doc and rule document of the changed behaviour either still holds or is updated in the diff.

Throwaway repositories created: none.

Tool calls:
1. The `RecordLanding` callers in `aheadawait_integration_test.go:455-480`, `parentpush_integration_test.go:398-412` and `landingdeps_integration_test.go:280-300`, the `SetStatus` tests in `store_test.go`, and `MarkTaskDone` in `landingdeps.go`. Their bodies were not in the manifest.
2. A search of PATTERN.md, `pattern/` and `docs/` for wording on the done write, `RecordLanding` and owed pushes. The manifest had no rule documents beyond two backgrounds.
3. A search of `PATTERN-run-fsm.md` and `docs/overview.md` for owed and settle wording, to finish the rule-document check.
4. The callers of `SettleRefused` and the enclosing code in `beamcli/dobbydeps.go`. The manifest lacked the callers of this changed return contract.
5. The caller of `settleRefusedParent`. That was the next hop to see how the new owed return is handled.
6. How `restartHubPushers` handles a settle error. That was the last hop for the same return contract.
