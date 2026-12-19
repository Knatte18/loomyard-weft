```yaml
lens: leanness
outcome: reported
```

Task: leanness review of the decision record and support log. I looked for content to move or cut.

**Findings**

1. **MEDIUM, `## Auto-mode assumptions`: it mostly restates decisions.**
   - Evidence: its bullets on "No core package", "tier2 counts are reported" and "tier3 tests are kept" repeat D1, D8 and D6 almost word for word. The prose rule says a point is stated once.
   - Fix: keep only the new content, which is the bound that Plan may merge families but never split one back into per-file tests. Move that bound into D5/D6, and let the section point at the decisions instead.

2. **LOW, D1 rationale: it argues against an alternative that was not chosen.**
   - Evidence: "Fabric needed `fabriccore` because … a second package would add a layer and an import edge with no test it enables". This repeats the support log's rejected alternative, and the compaction rule says Decisions carry no rejected alternatives.
   - Fix: keep one clause ("reed's rules are already reachable at tier0 in place, and the entry allows either place"). The fabric comparison already lives in the support log.

3. **LOW, `## Constraints`, PATTERN-test-speed bullet: it restates tier rules the PATTERN files already pin.**
   - Evidence: four sub-bullets copy the tier-purity, tiergate and `t.Parallel` rules from `pattern/PATTERN-test-speed.md`, which Plan and the gates hold anyway.
   - Fix: keep what is specific to this cut ("a flow that boots tmux is tier2, one over a hub without tmux is tier1", and that no baseline raise is expected). Replace the rest with the entry name.

4. **LOW, `## Goal`: it pins line tallies that will go stale.**
   - Evidence: "about 32,000 lines against about 18,000 lines". D8 already owns the measured figures and their source.
   - Fix: drop the tally, or point at D8.

5. **LOW, D3 rationale: it repeats a figure D8 owns.**
   - Evidence: "(655 git calls in reedcli's latest tier1 run)" duplicates D8's table.
   - Fix: refer to D8.

6. **LOW, `## Scope` Out vs `## Constraints`: the `tmuxrec` rule is stated twice.**
   - Evidence: Scope Out says tmuxrec is "used as they stand, not changed". Constraints, under PATTERN-test-stand-ins, says "tmuxrec stays the recorded stand-in, and this task records no new scenario".
   - Fix: keep it once, in Scope.

7. **LOW, `## Constraints`, PATTERN-reed-panes bullet: it constrains nothing the plan acts on.**
   - Evidence: "the guarded paste-submit, interrupt and wait-mark rules are unchanged. Their pinning tests … live in `internal/shuttleengine`". Scope already says reed's behaviour does not change, and those tests are outside scope.
   - Fix: cut it. It is safe to cut because Scope Out already carries "Any change in reed's behaviour" (completeness-before-leanness test).

8. **LOW, `## Open risks`, second bullet: it is a plan instruction, not a risk.**
   - Evidence: "Plan reads each test before deleting it, under D7's conditions."
   - Fix: move it into D7 as a condition, or into Notes for the plan writer. It carries a requirement, so it must not simply be dropped.

9. **LOW, first Open risk: it is answered by its own bound.**
   - Evidence: "D5 keeps the contract tests … which bounds this." A risk the record already settles is narrative.
   - Fix: keep it as one line or drop it. Nothing in it is a requirement the plan needs.

**Other (emphasis)**

- D8's proof that the run reached the changed tests is that the `measured` time is later than the head commit. That is weak, because `latest` can come from any whole-package run on either host. This belongs to another lens. A tighter proof would be a non-zero `tmux_servers` count for the head's run of that package.

**Tool calls:** none. My context held both files, the rubric and the discussion spec.
