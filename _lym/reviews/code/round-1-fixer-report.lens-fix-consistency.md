```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the fix's change set. No throwaway repositories created.

1. **MEDIUM**: `contracts/stencils/autonomy/autonomy-kind-triage.md` (F12, "A note that needs a Discussion becomes a draft motif task of its own")
   - **Summary:** the twin rule in `role-triage.md` still forbids that write.
   - **Evidence:** `contracts/orchrole/role-triage.md:68` says "Never make a motif task, a project or a raddle split from a triage line". Line 48 of the same file says the recipe is "`darn`, or `motif` for a note that needs a Discussion". The orch handling a hand-on now has the stencil and one rule telling it to make a motif task, and another telling it never to.

2. **MEDIUM**: `internal/autonomyengine/held.go` and `module.go` (F1: a failed or refused hold returns false, so the item gets its row's frame and the orch should hold the run)
   - **Summary:** `role-autonomy.md` does not tell the orch to hold in this case.
   - **Evidence:** `contracts/orchrole/role-autonomy.md:172-179` says lym holds these two runs and "Such a notice reaches you for information: take no step on it". It then limits the orch's own hold to "one whose accept the verb refuses, and a run halted at Finalize…". A hold lym failed to place is in neither case. The sentence should cover a notice that does not arrive as information, meaning lym's hold did not succeed.

3. **LOW**: `internal/heddleengine/board-policy.md` (F6, "A note that waits on something outside lym … stays a note")
   - **Summary:** nothing that now does the bundling is told this.
   - **Evidence:** the sweep's skip list (`sweepCandidates`) has no such case. `beam-template-triage-agent.md` step 7 only skips a note that "needs much manual input from the operator or is not for now" and never names another machine or a credential. Any draft the agent makes from such a note is then released by lym.

Tool calls:
- One grep over `contracts/orchrole`, the autonomy stencils, `docs`, `internal` and `README.md` for twin statements on holds, unread inputs and bundling or release. My context held only the diff hunks and selected files, not every other mention.
