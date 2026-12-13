```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F4 fix (commit 0a1e5e1e5) against sibling callers, tests, docs and cross-references.

**Findings whose set I left unchecked:** none. F1–F3 were re-searched; F4's wording was checked against the grep hits already in context.

1. **LOW**: `contracts/orchrole/role-triage.md:26`, "Each group becomes one task on the line that lists it:"
   - The same level-less claim F3 corrected in README, overview and template.yaml still stands here, and the fix did not change this line.
   - It sits in the general section, which also covers levels below `full`. There the orch only proposes: line 16 says "otherwise you propose the tasks to the operator", and the proposal section says "Make, merge and release nothing."

2. **LOW**: `contracts/stencils/autonomy/autonomy-kind-triage.md:11`, "Give a why on each write naming the notes bundled."
   - This is the twin of the F4 wording the fix changed at `role-triage.md:49` to "naming the task's notes". It was left as it was.
   - A group of one reaches this mail ("bundle each group into one draft darn task") with no notes bundled.

The F2 change agrees with the rest:
- No test pins the removed or added stencil sentences.
- `dobbyengine/doc.go:910` and `docs/overview.md:2423` ("each package group ... becomes one task") still hold, since a `depends_on` note now joins no group.

Tool calls (no throwaway repository created):
1. grep for `depends_on` handling in the dobby and board docs and prompts. My context had only the guard and the stencil.
2. grep for task-claim and proposal wording across the tree (F1, F3). The earlier searches used narrower patterns.
3. Read `docs/overview.md` around line 2423, `dobbyengine/doc.go` around line 910 and the `config.go` `triage_wait_h` comment. My context had only grep lines or nothing for these.
