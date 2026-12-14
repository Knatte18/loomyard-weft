```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the decision record and the decision record's `Added after Discussion` entries.

**Decisions**
- G1 (Goal): the entry should say the gate binds path and branch deletions. Built by C1.
- G2 (Goal): the entry should name the rule that the ref, index and worktree primitives meet in the gate's place. Built by C2.
- `Added after Discussion` entries: none. The record has no such entries and no `## Rulings` section.

**Changes**
- C1, `pattern/PATTERN-fabric-boundary.md:104-107`: the gate-scope sentence that replaces the old "Every executor checks…" bullet. It traces to G1.
- C2, `pattern/PATTERN-fabric-boundary.md:124-136`: the new bullet on the ungated primitives, with its list of guards. It traces to G2.
  - The ref, index and worktree categories are named in G2 itself.
  - The "write or remove a git dir's file" category traces to G2. The Goal's own list of host forms includes `removeMergeState`, `removeTentFile`, `writeDetachedHead` and `replaceIndex`, which write or remove git dir files.
  - The worktree-registration prune and the host stage-directory removal are forced by C1. Once the gate is bound to path deletion, an ungated path removal such as `removeStageDir` (`destroy.go:1760`) and the prune (`destroy.go:1099`) need a place in the section, or the section contradicts the code.
  - Guard items the Goal never names trace to G2. They cover the base primitives the Goal names, such as `updateLocalRef` (`destroy.go:1139`) and `switchWorktree` (`destroy.go:1162`), and cover `unstageTree` and `pushOwnBranchLeased`:
    - a caller that writes or deletes only a ref lym owns;
    - a worktree state the caller ensures;
    - git's own refusal, or its prune rule;
    - a lock the caller holds;
    - a lease on the remote tip.
- The commit message carries no `Pattern-Departure:` trailer, and none is needed.

**Findings**
None. Every change traces to G1 or G2 or is forced by C1, and the diff builds both Goal points.

Tool calls: none. Throwaway repositories created: none.
