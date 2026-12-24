```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs and covering sets.

Sets left unchecked: none. F1 and F2–F5 callers were checked against the context, the green gate and searches. F7 and F10 are single sites; the F10 search found no other incomplete list.

Findings:

- **MEDIUM**: `internal/boardengine/doc.go:102-103`, "So does the move a raddle filing makes of a wait onto the filed parts" (F5): the filing's move passes the locks only on the direct write, not in the replay.
  - `board.go` accepts every slug when `isFiling` is true.
  - The replay's `replayedOwnWaits(parentTasks, commitTasks)` accepts only removed or renamed slugs, and a filing commit removes and renames nothing.
  - So when a filing's push is rejected and origin's action is running, `changeEntry`'s `checkRunLocks` refuses the action's repointed `depends_on`. The parts still land, and the action keeps its wait on the run entry.
  - `doc.go:115-116` says the locks hold in the replay too, so the new sentence reads as holding there as well.
  - F5 makes this reachable: before it, the filing was refused locally and never reached a replay.
  - Either teach the replay the filing's move, or say in that sentence that only the direct write passes it.

No other stale sibling found. F9 has no other "tasks, notes and projects" definition outside `docs/research` in `.go`, `.md` or `contracts`. F8's other `set-deps` mentions are task-specific uses that stay true.

Tool calls (none created a throwaway repository):
1. `git grep` for board definitions, failed on the `:!_lym` pathspec; my context held no repo-wide search.
2. `git grep` for `set-deps` descriptions, failed the same way; same reason.
3. `git grep` for incomplete kind lists (F10); context showed only `owners.go`.
4. `git grep` for docs on `actionconfig` and action locks, failed the same way; same reason as 1.
5. `git grep` rerun for board definitions and `set-deps` descriptions (F8, F9); context showed only the fixed sites.
6. `git grep` rerun for `actionconfig` and lock docs (F1, F4, F5); context showed only `doc.go` and the `PATTERN` section.
