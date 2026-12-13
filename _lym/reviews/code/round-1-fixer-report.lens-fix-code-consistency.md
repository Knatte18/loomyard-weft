```yaml
lens: fix-code-consistency
outcome: reported
```

Fork task: checked that the fix change set agrees with its sibling docs, tests and callers.

Sets left unchecked: none. F2 had no new search, because the fixer's own tree-wide `tender approve` / `tenter approve` grep already showed every site.

1. **MEDIUM**: F1, `docs/overview.md:2460-2464` was left stale. It still says each dobby's autonomy module "offers the orch every draft task under its worktree that stands under no park," bar one the raddle store lists as filed. `release.go` now also leaves out a draft task labelled `feature` while the `feature-note` row keeps it, and holds its whole project with it. `internal/autonomyengine/doc.go` and the `offerDrafts` comment were updated, but this twin was not.

2. **LOW**: F1, `release.go` comment "A project's label names no release of its own", against `contracts/stencils/autonomy/autonomy-kind-draft-offer.md:11`.
   - The stencil says "A draft labelled `feature` is held the same way while the `feature-note` row … reads `operator`", and its line 1-2 counts a project with its draft members as a draft.
   - The module now deliberately offers a project labelled `feature` whose members are not (`proj` in `release_test.go`), and the orch may read the stencil as telling it to hold that offer.
   - Saying "A draft task labelled `feature`" in the stencil would make the two agree.

Outside my lens: if a hub's `beam.triage_types` names `research`, the note is covered, so the triage line path (not only the sweep) still hands it to the triage agent. The default is `bug`.

Tool calls:
- grep for sweep and research-note statements: my context held only the fixer's edited sites.
- grep for follow-up note and coverage claims (F4, F6): the tree-wide sites were not in context.
- grep for `release-draft`, `task-from-note` and `orch-choice` statements (F1, F5, F7): the tree-wide sites were not in context.
- grep for draft-offer descriptions and `role-triage.md` sweep and feature lines: neither was in context.
- read the `docs/overview.md` draft-offer passages (around lines 510, 1050 and 2460): those spans were not in context.
