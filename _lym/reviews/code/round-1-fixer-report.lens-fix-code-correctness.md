```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed (lens fix-code-correctness).

**MEDIUM**: `internal/loomcli/prcomments.go`, `prCommentsNoPullRequest` and the `number <= 0` branch. A review of a bare branch is told to wait for a step that never happens.

- Input: a review task filed by branch name, which leaves `ReviewPullRequest` at 0 (`reviewtask/file.go`, `taskFields` sets the key only when `filed.PullRequest != 0`).
- `commentedPullRequest` finds no record, finds the entry and returns 0.
- The verb then says "wait until the PR-Review row has opened the pull request, then run lym loom pr-comments again".
- That run is on the sampler recipe, where the review says PR-Review never runs and no record is written, so the way forward cannot be carried out.
- The guard's new steer sends the session to this verb.
- The review's fix said to "refuse as now" at zero, but the message needs a way forward that holds for this case, such as telling the operator there is no pull request the run can read.

I found nothing else wrong in the changed code.

- **Sampler run:** `refuseVerbOffRecipe` does not list `pr-comments`, so arming does not refuse it for lacking a recipe row.
- **Line continuations:** the gap and scan patterns hold for the single-line forms, the continued forms and the other user of `ghArgumentsPattern` (`readOnlyLymIn`).
- **Comments:** the `PENDING` skip and the `InReplyTo` fill behave as described.
- **Tests:** the added assertions fail with their defect in place, per the red checks above.

Tool calls, all for code my context did not hold:

1. Grep of `fabricengine/fabric.go` and `loomcli/cli.go`, for pair opening and the verb's pre-run.
2. Grep for `fabricengine.Open` and `loomCLI.arm`, to see whether arming affects a sampler run.
3. Grep of `arm.go` and `cli.go` for recipe refusals.
4. Read of `armAt` through the functions after it, for the refusal order.
5. Grep for `refuseVerbOffRecipe`, `refuseUnservedRecipe` and `verbUsesLightweightWiring`.

No throwaway repositories were created.
