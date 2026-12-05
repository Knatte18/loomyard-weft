```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked which test pins each critical behaviour the diff adds or changes.

**Critical behaviours and the tests that pin them**

1. **Listed note becomes a draft darn task:** pinned by `TestTriageStrandGuard`, in rows `MergeIntoADarnTaskInNoProject` and `UpsertWithANullStatusInALiveProject`. Both call `wantDraftTask`.
2. **Merge side effects pass:**
   - Issues carried, project taken from a removed note, priority cleared and order rewritten: pinned by `TestTriageStrandGuard/MergeKeepingAPrioritisedNoteFoldingAnOrderedNoteWithIssues`.
3. **`mergedOrder` refactor leaves `MergeTasks` unchanged:** pinned by `TestMergeTasks` in `internal/boardengine/store_test.go:865`. It checks the order rewrites `[z y]`, `[z]` and `[y]` at `store_test.go:947-965`.
4. **No task carries outsider text:** pinned by `TestTriageStrandGuard`, rows `MergeRemovingAnOutsiderNote` and `PromoteOfAnOutsiderNote`.
5. **No task leaves `draft` or gains `depends_on`:** pinned by rows `StatusOtherThanDraft` and `DependsOnSet`.
6. **Only darn with profile light or solid:** pinned by rows `RecipeMotif` and `ProfileWide`.
7. **Removes are bounded and no release passes:** pinned by rows `BareRemove`, `ReleaseOfATaskTheWriteDidNotCreate`, `ProjectRelease` and `ClearedProject`.
8. **Skip write over a set reason is refused:** pinned by row `SkipOverASetReason`.
9. **A strand the record does not name writes nothing:** pinned by rows `RecordGone` and `RecordNamesAnotherStrand`.
10. **A refused write leaves `board.json` byte-identical:** every refused row of `TestTriageStrandGuard` asserts it.
11. **`checkTaskCreation` passes the named strand:** the passing rows of `TestTriageStrandGuard` pin it. `triageStrand` carries a slug, so without the exemption those rows would be refused.
12. **`checkTaskCreation` still refuses other run agents:** pinned by the existing `TestTaskCreationGuard` rows at `taskguard_test.go:35-51`.
13. **A triage strand's `run_settings` or `account` change is refused:** no test pins this (finding 1).
14. **`ReadTriageRecord` JSON keys `strand` and `listing`:** none. A break fails closed, because every triage write would be refused, so it is not critical and raises no finding.
15. **boardcli wires `TriageListing` for a triage-role session:** none. A break fails closed, because `checkTaskCreation` refuses the slug-carrying strand, so it raises no finding.

**Findings**

1. **MEDIUM, design:** no test pins that a triage strand's `run_settings` or `account` change is refused.
   - **Location:** `internal/boardengine/triageguard_test.go:532-593`, the rows of `TestTriageStrandGuard`.
   - **Why it matters:** the diff removes boardcli's run-settings caller check for every triage-role session (`internal/boardcli/runsettings.go:179-182`). The board guard's `judgeTriageCreate` default branch (`triageguard.go`, the `changedFields` switch) and `judgeTriageSkip` are now the only barrier against a cold agent setting `run_settings` or `account` on an entry. A break there would let the agent change another task's run state, and no row would fail.
   - **Fix:** add one row to `TestTriageStrandGuard`, such as a create write on `kept` naming `run_settings` or `account`, expecting a refusal.
2. **LOW, consistency:** the new `TestTaskCreationGuard` row is redundant.
   - **Location:** the row "a triage session with no triage record reader upserts a new task", at `internal/boardengine/taskguard_test.go:55-59`.
   - **Why it's redundant:** with no record reader, `triageStrand` is `""`, so `checkTaskCreation` takes the same branch as the existing row "upsert a new task" at `taskguard_test.go:35`. The new row covers no other path.
   - **Fix:** drop the row. The existing run-agent rows already cover the refusal.

Tool calls:
1. Read the row names of `TestTaskCreationGuard` and searched for merge-order tests. The context held only the diff hunk of that test file.
2. Searched for the `TestMergeTasks` functions, to find which test covers `mergeOrders`.
3. Read the order assertions inside `TestMergeTasks`, to confirm that test pins the `mergedOrder` refactor.

I created no throwaway repositories.
