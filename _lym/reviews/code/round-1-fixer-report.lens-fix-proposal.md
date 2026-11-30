```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that were carried out as written.

**LOW: F3's fix (the `scope.go` notice and the new `PATTERN-gate-slot.md` sentence) leaves Finalize still claiming a narrowing on a darn tree-scoped call.**
- **Case:** a darn Finalize's tree-scoped call, with a key of scope `all` and a locked merge-in that brought parent commits. `gateAndFix` still sets `tier0Base` and logs at Info "the gate runs tier0 over the diff from the task's merge base with the parent before that merge and its other tiers whole" (`internal/landingshed/finalize.go`, the `case fz.mergeInBase != ""` branch). The child call then prints "so --tier0-base narrows nothing", so the two lines contradict each other.
- **What the finding said:** F3's Issue text named this Info line as describing a narrowing that did not happen. Its proposed fix changed only `computeScope` and the pattern, and the fixer carried out only those.
- **Siblings that still state the narrowing without the exception:** the `gateAndFix` doc ("The gate narrows tier0 alone when the merge-in brought parent commits and the key has scope all") and `internal/landingshed/doc.go` ("When the merge brought parent commits and the key has scope all, the gate runs through `gateslot.Tier0BaseCall`. … tier0 then runs over the packages … reach"). Only the pattern and `_lym/landing/summary.md` got the darn exception.

I built no breaking case for the other proposals carried out as written (F1's wording, F2's rows, F4's restored sentence, F5's `one-way` door). On F3 I also checked that an empty tree-scoped call does not become a bare `--tier0-base` command: `gateCall` returns on `command == ""` before it appends the flag.

Tool calls (1 of 6):
- Read `internal/landingshed/verifygate.go` `gateCall`, with greps for `darnTreeScope` and `computeScope(` callers. My context held only the diff hunk of `gateCall`, not its empty-command check, and not the callers of `computeScope`.
