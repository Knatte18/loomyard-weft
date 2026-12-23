```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the two reviewer proposals the fix carried out, R2-1 in D10 and R2-2 in D17.

**1. MEDIUM — D17 Bound: "Finalize's gate judges the result."**
- **Summary:** For an import removal, Finalize's gate can carry an earlier pass over and run nothing. The sentence comes from R2-2's `fix` key and now covers a code change, not only formatting.
- **Evidence:**
  - `internal/unusedimports/doc.go:8` says of the removal commit: "The commit joins `internal/sourceformat`'s formatted-trees record, so a gate carries its pass of the earlier tree over."
  - `internal/gatecli/green.go:462` includes the gate Finalize uses: "Finalize's gate key carries only a pass that ran on its tree or on a tree the format step turned into it."
- **Case:** The coordinator's gate passes at `HEAD`, as `finish` requires. The format step then removes an import and commits. If the tree is otherwise unchanged at Finalize, every tier that passed before the removal is carried. The removal has then been checked by its one build alone.
- **Limit:** A tier with no earlier pass, or a tree that changed by other means, still runs. I read the comments of `green.go`, not its code.
- **Possible change:** Say that Finalize's gate may carry the pass of the tree before the step, so the one build can be the removal's only check.

**2. MEDIUM — D10: "a rename block's files are only those of the scope that git shows as changed" and "The gate that D14 runs after the renames judges the result."**
- **Summary:** Check 1 no longer detects an unfinished rename, and the gate does not detect every one.
- **Evidence:** The list is compared with what the worker changed, so a worker that stops early and lists its three changed files passes. D10's Rationale says the check exists for this: "Without the completeness check a worker that stopped after three of forty files would pass every other check."
- **Case:** On loomyard `language.rename_tools` is empty, so the rename runs through edits. The worker adds the new name, keeps the old one as a wrapper and moves three of forty callers. The tree compiles, the gate is green and the block settles. Old names left in comments or strings pass the same way.
- **Possible change:** Have check 1 also require that the old declaration is gone, or state the gap in D10's Bound.

**3. LOW — D10: "since a rename tool changes files through a shell command."**
- **Summary:** The reason does not cover a rename through edits, yet the read requirement is waived for every rename block.
- **Evidence:** D14 says "where that is empty, as on loomyard, it renames through edits". The waiver itself does little harm there.

**4. LOW — D17 Bound: "the step first removes unused imports from them, and then it formats them."**
- **Summary:** The step formats nothing where the hub's `gate.format` is false.
- **Evidence:** `internal/loomcli/formatstep.go:78` formats only when `absent || cfg.Format`.

Throwaway repositories created: none.

Further calls:
- A grep of `sourceformat`, `gateslot`, `gatecli`, `unusedimports`, `loomcli` and `loomengine` for how a pass carries over: my context held only the `unusedimports` statement, not what Finalize's gate does.
- `internal/sourceformat/doc.go`, and a grep for the `Build` checks in `internal/unusedimports`: my context lacked the format step's own contract. I did not read what the step does when no build command is set.
