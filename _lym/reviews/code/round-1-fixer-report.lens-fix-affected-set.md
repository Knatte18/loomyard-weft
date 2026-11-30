```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the fixes for the set-premise findings cover every member.

**Unchecked findings:** none. I reran the searches for F1, F2 and F4. F3 is a single site with no set to search.

**Findings**

1. **LOW**: F4's changes in `docs/overview.md` (the "agent strand" wording near lines 1185 and 2075). The same claim is left in the `lym loom start` help text.
   - `internal/loomcli/start.go:593` still reads "the detached Go runner or a Claude strand running the loom driver".
   - The code beside it is engine-neutral: `start.go:83` runs `loomengine.ResolveDriver` over the registry, and `start.go:103` takes the engine from `driverStarter.EngineName(choice)`.
   - The help and the overview now disagree.
   - The parent's earlier grep showed this line, and it was not changed. If it stays out of scope, the fixer-report should say so.

2. **LOW**: the rewritten `_lym/landing/summary.md` does not mention F4's two edits.
   - Its only execution-stack `docs/overview.md` bullet is about the provider-invariant bullet.
   - Neither the `llm` driver sentence in the bootstrap bullet nor the one in the `start` description appears there, and the opening still counts "Four texts".

**Checked, with no finding**
- **F1:** only `NewParentAlign` and `NewFinalize` call `newResolver`. No other comment in the searched packages says `NewFinalize` alone opens eagerly.
- **F2:** no comment in `internal/loomcli` or `internal/shedrecipe` still describes a `Publish` row or `NewPublish` as part of the recipe.
  - `landingdeps_test.go:430,432` names `Publish` only as that test's own row data, which the review's Rejected list already covers.
  - `landingdeps.go:877` refers to the `publish` gate.
- **F4:** no other Claude-only wording about the driver turned up in the execution-stack section.

**Outside this change set:** the reason strings in `internal/loomcli/wiring_seams_test.go` say `Env.Landing` is "assembled in run.go". I did not verify that.

**Tool calls**
- Grep for comments mentioning "publish" in `loomcli` and `shedrecipe`: my context had only the pre-edit match list, without the case-insensitive comment search.
- Grep for eager-open and at-construction remarks: no such search was in context.
- Grep for Claude wording in the overview's execution-stack range and for Claude-driver wording in the loom packages: I needed the post-edit state of F4's search.
