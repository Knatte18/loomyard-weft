```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked that each refusal, way forward, row and test the fix added can be reached and leads somewhere that makes progress.

Four ways forward the fix introduced do not lead to progress, and one new criterion row can't run where it is placed.

1. **MEDIUM. D7, "It refuses with nothing changed when the target does not contain both, or when origin cannot be read."**
   - **Problem:** every ref-moving reset now needs a live read of origin. A hub with no reachable origin, or a branch origin does not hold, can never rewind its own unpushed commits. The refusal gives no way forward except a retry that cannot succeed.
   - **Evidence:** D6 still defines a floor for a branch with no tracking ref ("or its merge base with its parent branch when no tracking ref exists"), so branches with no remote are an expected state.
   - **Evidence:** `ListRemote` contacts the remote, and an unreachable remote returns a transport error (`internal/gitrepo/remotelisting.go:54-58`).
   - **Gap:** D7 does not say what "contain both" means when origin advertises no tip for the branch.

2. **MEDIUM. Host-execution criterion, the new rows "a stage succeeds under the host-git policy …" and "an operation under an unapproved host-git policy refuses … naming the approval".**
   - **Problem:** the criterion places these rows in "the tier the `gitrepo` tests of commits run in", but both rows need tenter to start a confinement.
   - **Evidence:** no `internal/gitrepo` test references tenting or tenter.
   - **Evidence:** the record's own tenter-driven test is a separate tier-1 test (D8's criterion, "The tier-1 tenter-driven test of the start's grants").
   - **Fix direction:** name a tier that runs tenter for these rows.

3. **LOW. D7, while the policy is unapproved, "the broker refuses each operation … naming that approval (`tenting.Confinement.ApproveLine`) as the way forward".**
   - **Problem:** on a hub where `_tenter-git/` was never created, the approval alone does nothing. The policy must first be copied from `internal/tenting/hostgitpolicy/grants.yaml`.
   - **Evidence:** D9's refusal names both steps ("copy the shipped policy into `_tenter/` and run `lym tenter approve`"). D9's start check also does not probe the host-git policy, so a session starts and only hits this refusal at its first commit.

4. **LOW. D6, the new Decide row "a reset that moves no ref while HEAD is a symbolic ref whose commit is not the target".**
   - **Problem:** the record says "Each refusal names its rule and the way forward", but this row names none. The natural way forward, `git checkout --detach` or switching to the own branch first, is not stated.

5. **LOW. D10, "The host also refuses a target that is neither an ancestor of the own branch's tip nor in its trusted reflog."**
   - **Problem:** Master reaches this reset only from a head-mismatch refusal. Its runbook allows the reset once and no other reset (`contracts/stencils/webster/webster-template-master.md:197-199`).
   - **Problem:** a legitimate report head this check refuses, which the fix itself leaves unverified, gives Master no way forward. The refusal should name one, for example recover-batch or the operator's host shell.

I created no throwaway repository.

Calls beyond my context:
- One grep. It read the Master stencil's report-head lines, to see how Master reaches the reset and what it may do after a refusal. It checked whether `internal/gitrepo` tests reference tenter, to see whether the new rows can run in that tier. It read `ListRemote`'s contract, to see what an unreachable or absent origin does. My context held none of these.
