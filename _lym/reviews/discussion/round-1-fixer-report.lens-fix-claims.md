```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: whether the fix's new claims about the code hold at this worktree's HEAD.

**[MEDIUM] "HEAD is then the merge base" holds only when the local parent branch equals the merged tip**

- **Changed text:**
  - D5 step 4: "Its HEAD check stays as it is: the fast-forward leaves HEAD at the parent's tip, which is then the merge base."
  - D3 Bound: "Drift-Baseline's capture passes after the merge, because the merge-in fast-forwards B's commit-free code branch, so HEAD is the merge base."
  - The new Constraint fact on `internal/fabricengine/merge.go` and `internal/gitrepo/merge.go`.
- **Problem:** Parent-Align's merge step merges the parent's upstream tip, not the local parent branch. `parentMergeTip` returns `tips.Upstream` for the ParentAhead, Equal, Behind and Diverged relations (`internal/landingshed/parentalign.go:258-273`), and nothing on that path moves the local parent ref.
- **Why that breaks the check:** the branch point `CheckMainCapture` compares HEAD with comes from `pairMergeBase`. That calls `Fabric.MergeBase(parent)`, which resolves the recorded parent branch name with `ResolveSHA(ref)` and takes `merge-base(HEAD, ref)` (`internal/fabricengine/warpforward.go:45-54`, `internal/loomcli/darnwiring.go:65-76`).
- **Result:** when the local parent is behind origin, the fast-forward leaves HEAD at origin's tip, but the merge base is the stale local parent tip. HEAD then differs from the branch point, and both the Dependency-Await re-capture and D3's Drift-Baseline capture are refused.
- **What would fix it:** the record would have to state that the catch-up fast-forwards the local parent branch to the merged tip before the capture, or compare HEAD with the merged tip. The claims assume one of these without saying so.

**[LOW] D5 step 5's "not yet marked merged" is false on the resume the fix added**

- **Changed text:**
  - D5 step 8, third branch: "A resume finds the record merged and not settled, so it re-runs step 5's gate and step 8 alone."
  - D7: "The resume re-runs only D5's step 5 gate and step 8".
- **Problem:** step 5 still says "The record is not yet marked merged, so the exemption is off for this run only". On these resumes the record is already marked merged, so the exemption is off because D4 ends it at the merged mark, not "for this run only".

Claims checked and found to hold:
- The status file is committed on the records side, so B's code branch carries no bootstrap commit (`internal/loomcli/landingdeps.go:147`).
- Parent-Align reaches `mergeIn`, which runs `MergeStart` with `--ff --no-commit`, through `mergeresolve` (`internal/fabricengine/merge.go:255`, `internal/gitrepo/merge.go:60`).
- The reroute cap is counted per row (`internal/shedengine/reroute.go`).
- `internal/sheddriver/doc.go` says a yield ends the driver with `ExitYield`.
- `tapestry.plan.reviewer_model` is an existing key.
- `decisionByArbiter` is in `internal/loomcli/decision.go`.
- Placing `Parked` below Paused and above Halted makes a cancel or pause read as such.

Tool calls:
1. grep for `CommitStatus` wiring and `MergeIn` callers: the record claims B's code branch holds no commit and that Parent-Align uses merge-in, and my context had neither the status commit site nor the merge callers.
2. `landingdeps.go` `CommitStatus`, plus `mergeresolve` use in landingshed: to find which side the status commit lands on, which my context lacked.
3. `parentMergeTip`, plus amendment record removal: my context lacked which tip the merge takes and when the amendment record goes away.
4. `Fabric.MergeBase` and the amendment settle site: my context lacked which ref the branch point resolves.
