```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set for agreement with its surroundings (fix-code-consistency).

Sets left unchecked: none. F1, F3, F4 and F7 were searched; F2, F5, F6 and F8 were checked from context.

**LOW**: the F6 behaviour change updated `internal/loomcli/doc.go` but not the two sibling statements of the same fallback.
- Changed text: `ReadRunOutputs` now returns an error to a named strand that no readable record names, when any record is unreadable. An orch standing in the worktree is such a strand.
- `docs/overview.md:1779` still says "A caller that is no agent of the worktree gets the runs of the row in progress."
- The verb's `Long` help in `internal/loomcli/outputpaths.go` still says "Run by anyone else, it prints every agent run of the row in progress."
- `internal/loomcli/doc.go` was qualified with "unless it is a strand and a record does not read".

Tool calls:
1. grep for `handoff` in `contracts` and `internal`, to check the F7 set, which my context did not list.
2. grep for the read-only allow list and its refusal text, to find copies of the F1 verb list that my context did not show.
3. grep for resume-line and stop-report statements in the stencils, to find F3 siblings beyond the `## Resume` section.
4. grep for `prompt.md` and `output-paths` in contracts and docs, to find F4 and verb cross-references my context had not shown.
5. read `docs/overview.md` around line 1776, because the grep showed only the first line of the verb's paragraph.

No throwaway repository created.
