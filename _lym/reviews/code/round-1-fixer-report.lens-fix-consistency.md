```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix set (stencil exception line, new `TestGoDriver_Settle` row, `summary.md` edits) for agreement with its surroundings.

**Findings**

1. LOW — `_lym/landing/summary.md`, `## Tests` section, first bullet.
   - The bullet lists the `TestGoDriver_Settle` rows added for hand-backs: arbiter resume, hand-on, refusal, tackler's own hand-back, and `halts`.
   - The new row isn't there: at `full`, a seam without `TakesHandBack` keeps the hand-back with the parent and makes no arbiter call.
   - The `## What changes` > `Wiring` bullet states the batten behaviour, so a reader would expect the test list to match.
   - Evidence: summary lines 63-66 have no mention of the new row.
   - Proposed change: add a clause such as "A seam without `TakesHandBack`, at `full`, goes to the parent with no arbiter call."

2. LOW — `contracts/orchrole/orch-role.md:175`.
   - It restates the same rule as the arbiter stencil's `## When you hand on`: "Only a design question goes to the operator: … or a choice between designs the board entry leaves open".
   - The stencil's fix adds a tackler's hand-back exception, but this twin is unchanged.
   - It is about what reaches the operator from the orch, not about the arbiter's own call. The orch still sees a hand-on only for the cases the stencil's section names, so it does not contradict the stencil.
   - Worth a glance only.

**No inconsistencies found in:**
- The stencil exception line (`loom-template-arbiter.md:183`): it agrees with `## A tackler's hand-back` (lines 158-166).
- The Blast radius edit.
- The "moves, with this change's edits, into" edit. `validate-description` returned ok.

**Tool calls**
1. `grep -rln` for the phrase "choice between designs the board entry leaves open": to find twins of the changed rule that my context did not show.
2. `grep -n -B3 -A3` on `orch-role.md`: to read the context of the second hit.
