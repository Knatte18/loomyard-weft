```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour, find the test that pins it.

**Per critical behaviour, the test that pins it**

1. **The replayer claims every listed Bolt file at the root and nothing under a subdirectory.** Without this, a commit of a new file would replay as a plain cherry-pick and could conflict. Pinned by `TestReplayer/NameAndClaims` (`internal/heddleengine/replayer_test.go:74-85`). It checks a literal list of all six names, so its expected values do not come from the code under test.
2. **Replayer `Apply` renders every file, and reports `Empty` over the store plus all of them.** Pinned by `TestReplayer/CommitWithNoEntryChangeWritesNoStoreAndIsEmptyOnceTheOverviewStands` (`replayer_test.go:160-170`): the first apply is not empty and the second is. `seedOrigin` (`replayer_test.go:45-50`) renders every file, so a replay that changes nothing stays empty.
3. **The heddle write path (`saveLocked`) renders the new files.** Pinned by `TestHeddleCLI` (`internal/heddlecli/cli_integration_test.go:252-266`). It reads `AGENT-FILES.md` and `SESSION-PROMPTS.md` after a set, and expects the Bolt status to show `AGENT-FILES.md` and `HEDDLE.md` modified (`:634-636`).
4. **Reconcile snapshot and restore-on-failure cover each listed file.** Partly pinned by `TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater` (`internal/hubreconcile/ensure_integration_test.go:846-872`).
   - Only `HEDDLE.md` is checked by name as removed after the failed walk.
   - For the other new files, the check that `statusBefore` is unchanged (`:870`) catches one the walk left behind, as long as the porcelain status lists untracked files.
   - After the walks, every file in `BoltFiles` renders unchanged (`:911-915`).
5. **Every target except a shared one is shown by exactly one file**, so no entry drops out of every file. Pinned by the loop at the head of `TestRenderBoltFiles` (`internal/heddleengine/overview_test.go:517-532`), which runs against `targetTable`. A new target row fails it.
6. **An entry reaching targets of several files gets a row in each index section, and shows once within each file.** Pinned by `TestRenderBoltFiles`: the two `split-rules` rows in the wants for `HEDDLE.md`, the "once" counts (`overview_test.go:630-637`), and `Say it twice.` absent from the index (`:648`).
7. **`boardPolicyBody` renders the skill as a worktree receives it.** Pinned by `TestRenderBoltFiles` through the `BOARD-POLICY.md` wants (`overview_test.go:597-601`). The empty case and the panic branch have no test. Neither is a critical break, so this is no finding.

**Findings**

- **LOW · design** · `internal/heddleengine/overview_test.go:618-626` (`TestRenderBoltFiles`): the index section order is checked against a value the code itself computes.
  - The expected order of the `## `&lt;file&gt;`` headings comes from iterating `targetViews`, the same table `overviewText` iterates (`overview.go:129-130`). Reordering or dropping a view passes the test by construction.
  - The change description says this test "pins the index sections in order".
  - Fix: assert a literal list in place of the `targetViews` loop: `AGENT-FILES.md`, `SESSION-PROMPTS.md`, `ORCH.md`, `BOARD-POLICY.md`, `CLAUDE-SETTINGS.md`.

No narrow-test finding: the diff adds no new top-level test beyond renaming `TestRenderOverview` to `TestRenderBoltFiles`, and the two other overview tests already existed at the base.

Tool calls:
1. Read `ensure_integration_test.go:840-920` and grepped `replayer_test.go` for its file and `Empty` assertions. My context held only the diff hunks of these tests, not the restore-on-failure and replay-emptiness assertions.

No throwaway repositories created.
