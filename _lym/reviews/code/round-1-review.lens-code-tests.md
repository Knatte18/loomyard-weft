```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I looked for the test row that fails if that behaviour breaks.

**Behaviour list**

1. **A listed lock file at the root of each store is skipped** (`clone.go:1196`, list at `clone.go:54-64`). This is pinned by `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft` (`clone_singlerepo_integration_test.go:493-513`), which puts files in the prime root, the Bolt root and the records root. Without the change, the reset is refused over `.gitrepo-push.lock`, the swap locks and `settle-record.json.lock`, so the test would fail.
2. **`board.lock` and `board.push.lock` at the Bolt root are still skipped after they move from `written` to the list** (`clone.go:1053`). This is pinned by `ResetProceedsOverTheIgnoredFilesLymWrites` (`:477`), through `leaveLymsIgnoredFiles` (`:96-97`).
3. **A listed name is matched by its base name at any depth.** The `path.Base(trimmed)` call at `clone.go:1196` is the reason the design note gives for this ("review-record locks sat beside their records under `_lym`"). No test pins it. Every file the new subtest writes sits at its store's root, so changing `path.Base(trimmed)` to `trimmed` still passes.
4. **A directory entry whose name is on the list is not skipped** (the `!strings.HasSuffix(entry, "/")` guard at `clone.go:1196`). No test pins it. The refusal table in `ResetOfAHubHoldingWorkOriginLacksIsRefusedAndKeepsTheHub` (`:345-~390`) has no row for an ignored directory such as `board.lock/`, so dropping the guard passes every test.
5. **The `written` list for Bolt is now only the render manifest.** This is pinned by `leaveLymsIgnoredFiles` (`:96-97`, `.board-rendered.json`).
6. **Prose changes in `doc.go`, `SANDBOX-FABRIC-SUITE.md` F12 and the comments.** These are static prose and exempt.

No test assertion that exists at the review base is removed or loosened. The diff to the test file only adds lines.

**Findings**

- **MEDIUM | design | `internal/fabricengine/clone_singlerepo_integration_test.go:493`**
  - Summary: the nested-location match is not covered. No row places a listed lock file below a store's root, such as beside a tracked record under `_lym/...`. A regression from `path.Base(trimmed)` to `trimmed` would pass, and that would break the old-hub records case the design note gives as its reason.
  - Evidence: `clone_singlerepo_integration_test.go:499-503` (every path is at a root) and `clone.go:1196`.
- **LOW | design | `internal/fabricengine/clone_singlerepo_integration_test.go:345`**
  - Summary: the guard that keeps a directory of a listed name counted as work is not covered. No refusal row writes an ignored directory named like `board.lock/`, so removing `!strings.HasSuffix(entry, "/")` goes undetected. The summary claims "A directory entry never matches", and no test checks it.
  - Evidence: `clone.go:1196` and the refusal table at `clone_singlerepo_integration_test.go:345-390`.

Tool calls:
- One grep of the subtest names and lock fixtures in `clone_singlerepo_integration_test.go`. My context had the new subtest and the helpers, but not the list of reset subtests and refusal-table rows.
