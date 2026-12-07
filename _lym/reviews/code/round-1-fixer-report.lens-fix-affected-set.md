```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F7 changes, rerunning each finding's search for missed members.

Unchecked: F2 and F5 (each a single site, not a set). F7's wider twins were covered only by the raddle-wide search.

1. **MEDIUM**: the stale-text set behind F3, F4, F6 and F7 still has a member that states the wrong rule.
   - Changed text it reaches: F3/F4's correction that under autonomy the run's parent approves.
   - Sites: `internal/beamsetting/beamsetting.go:275`, `internal/dobbyengine/config.go:54` and `internal/dobbyengine/template.yaml:8`.
   - Evidence: all three say that at `halts` the orch "reaches the operator only for a knock-off, a merge-ready beam or a raddle split's approval". At `halts` the mode is now `parent`, so the orch approves the split itself (`contracts/orchrole/orch-role.md:238-239`).

2. **MEDIUM**: `contracts/specs/raddle-proposal-spec.md:140`, a sibling of the F6 "three modes" set.
   - Evidence: it says "`raddle-approve` records it, and in interactive mode Raddle-File files only a proposal whose hash matches the recorded approval. Auto mode files with no approval match." Parent mode also requires the match (`RaddleMode.AwaitsApproval`, `internal/loomengine/raddletable.go:42`), and the spec leaves it out. The raddle agent is pointed at this spec.

3. **LOW**: `contracts/recipes/raddle-recipe.yaml:1`, two lines above the F4 edit.
   - Evidence: it still says "splits a Sketch into the board entries the operator approves", which disagrees with the new line 3.
   - The same wording is in `internal/shedrun/seed.go:86` ("the entries the operator approves") and `docs/reference/weaving-glossary.md:152` ("files what the operator approves").

F1's own set has no further member: no other autonomy stencil or role file gives a raddle approval to anyone but the orch or the operator.

Tool calls (no throwaway repositories created):
- grep for `raddle` and question routing in the autonomy stencils, role files and engine: my context did not hold those matches.
- grep for raddle text naming the operator or a mode across `internal`, `contracts` and `docs`: the parent's search matched only a few exact phrases.
- grep for "split's approval" and a read of the spec around line 140: my context held neither the full site list nor the spec's surrounding lines.
