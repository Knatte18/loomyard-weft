```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F2–F7 that the fixer carried out (F1 is held by the parent).

**Findings**

1. **LOW**, `internal/raddleparser/check.go`, the `Filing` field's doc on `BoardContext`.
   - The doc still reads "A filing run skips the checks of a part's edges to other work, which the approval already weighed."
   - The F6 change makes a filing run also skip the `cost-line-sum` findings in `partSizes`. That is a cost-line check, not an edge check.
   - A reader of `BoardContext` learns the wrong skip set. Only the spec and the `partSizes` comment were updated.
   - Evidence: `case statesSum, c.board.Filing:` in `partSizes`, against the unchanged `Filing` doc.

2. **LOW**, `contracts/specs/raddle-proposal-spec.md:102`, the `depends-missing` entry.
   - It says "no `depends_on` path from the part reaches that task", and the fix did not touch it.
   - After F7, `reachable` also follows a board task's own `depends_on` when a slug names no part. A part that depends on board task X, which depends on overlapping task T, now passes.
   - The spec reader would still expect a refusal. Only the `reachable` doc comment and the `EdgeThroughABoardTasksOwnEdgePasses` row record the new behaviour.
   - Evidence: the `else if entry := slices.IndexFunc(c.board.Entries, ...)` branch in `reachable`.

**Proposals I tried to break and could not**

- **F7, cycle risk:** a board-task cycle cannot loop, because `seen` guards `visit`. A slug that is both a part and a board entry resolves to the part, because `isPart` is tested first. `sharedPackages` and `criteriaNameDecisions` also call `reachable`, and the extra board edges only add reachable slugs there. They do not add findings.
- **F3:** a warning is logged for every open run in flight whose pair worktree is absent, including a run on another machine. That is noisy but is what the finding asked for.
- **F4:** the row failed with its break in place, as the fixer showed.
- **F2:** the fixer put the sentence after the checks sentence instead of in the proposed spot. It reads correctly there.
- **F5:** the summary text is accurate.

**Tool calls:** none. My context already held every changed file.

**Throwaway repositories:** none created.
