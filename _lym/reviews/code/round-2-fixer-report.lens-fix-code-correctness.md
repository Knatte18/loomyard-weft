```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed by the F11 fix.

**Finding 1 — MEDIUM**
- **Changed text:** `internal/gatecli/doc.go`, `# Inert paths` section: "No landing gate or landing batch's chain commit stands on a pass of a tree that differs by more than formatting."
- **Summary:** "No landing gate" claims more than the code does. Only the `finalize` key refuses the inert carry.
- **Evidence:**
  - `OpenGreen` sets `ExactTreeOnly: facts.FinalizeKey` only (`internal/gatecore/green.go`), and `gateslot.FinalizeGateKey = "finalize"` (`internal/gateslot/tiers.go:177`).
  - The same doc uses "landing gate" for other calls too ("A landing gate takes it when its merge-in brought no parent commits"). Its Bound says "a Finalize row whose `gate_key` names another key takes the carry of that key".
  - The text before the fix said "the gate that lands a change, or a landing batch's chain commit". Restoring that subject fixes it, for example: "So the gate that lands a change, like a landing batch's chain commit, never stands on a pass of a tree that differs by more than formatting." Wrap it to satisfy the comment lint.

**No code or test defects found.**
- `formattedCarries` has one caller, `openGreen`.
- The copies live only in `g.record`, which `covered` and `newestWholeAncestor` read; neither writes them back to disk.
- A copy of a real pass now counts for the exact-tree lookup. A copy of an inert carry still does not.
- Both new assertions were red-checked, with the flag forced to `false` and then to `true`.
- `Step.Run` records `from` and `to` around a commit of the rewritten files only.

Throwaway repositories: none created.

Tool calls:
- Read `internal/sourceformat/step.go`: my context lacked it, and the exact-tree lookup now relies on its recorded tree pair.
- Grep for the gate key constants and "landing gate" in `internal/gateslot` and `internal/landingshed/doc.go`: my context lacked the value of `FinalizeGateKey`.
