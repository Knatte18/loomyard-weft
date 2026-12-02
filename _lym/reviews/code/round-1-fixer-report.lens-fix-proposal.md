```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F3, F4, F9–F13), as outsider.

**Findings**

1. LOW — F3, `internal/dobbyengine/land.go` `landBeam`: `if record.Land != nil && (record.Land.ReviewWait || !record.Land.Refused) { return nil }`
   - The closed-episode guard makes an awaiting reading permanently inert once the landing was asked for.
   - Case: the landing is asked for, the episode closes, and the run later returns to Beam-Await with a new head, for example after Finalize merged the parent in again and the approval no longer covers it. Under review the operator's approval is then owed again, and the dobby posts no notice.
   - The path that clears an episode (`!reading.Passes`) sits after the awaiting branch, and an awaiting reading never reaches it.
   - Whether the run can re-enter Beam-Await after a closed episode is unverified. If it cannot, there is no defect.

2. LOW — F12, `internal/hubgeom/tasksetting.go` `parentOfChain`: the `MergeTask` mark is dropped.
   - Case: a beam's merge task whose board entry is gone, for example removed by tidy, with its pair still present.
   - That chain is now `{head Entry, parent beam, prime}` with `MergeTask` false, so the merge task reads the beam's mode, usually review or trail. It lands by squash and PR instead of the true merge.
   - The review's own premise says the task is normally on the board, so this is an edge. The proposal swaps one wrong landing (a task pair taking a true merge) for another (a beam merge task losing it).
   - It is not distinguishable here: `parentOfChain` cannot tell a beam from a task pair, because every place after the head has `Entry` false.
   - The fix lies in accepting that, or in marking only when the next place is known to be a beam. The latter was not verified to be possible.

3. LOW — F4, `internal/dobbyengine/reinterpret.go` `RenameRunSettingsValues`: `delete(beam, PullRequestKey)` can leave an empty `beam: {}` in run_settings.
   - The added carry row pairs merge-in with autonomy, so the case where merge-in is the only beam key is not exercised.
   - Whether `configreg.PrepareRunSettings` accepts `{"beam":{}}` is unverified.

F1, F9, F10, F11 and F13 held up under challenge.
- F1: the dobby passes `""`, and a prime orch (`ly:orch`) parses and is admitted.
- F11: a draft stays updatable, a closed or merged pull request reaches its own refusal, and the extra `Status` call is harmless against the scripted fake.
- F13: `PullRequestValues` already excludes merge-in, as the existing reinterpret test expects `<review|off|trail>`.

Tool calls: none. My context already held every file and test I needed.
Throwaway repositories: none created.
