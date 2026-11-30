```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set against its surroundings.

1. **LOW** — `internal/boardengine/raddlefile.go` `EndRaddleEntry` (F13): the same fix is missing from its twin.
   - `ClearProjectRunStatus` (`raddlefile.go:458`) sets `store.tasks[i].Status = nil` directly and skips `clearEndedRunFacts`.
   - `internal/boardengine/doc.go:215` says "any write that leaves the entry with no run status clears it".
   - A project carries no mark today, so only the doc's promise is broken, which is the same ground F13 was raised on.

2. **LOW** — `internal/fabricengine/recordsreads.go` `pairRecordsTip` (F7): the sentinel's doc is now stale.
   - A failed task-branch read of a standing worktree now wraps `ErrRecordsTipUnreadable`.
   - The comment at `recordsreads.go:24-26` still lists only "The branch is absent where the read looks, or origin cannot be asked or fetched from."

3. **LOW** — `internal/shedrecipe/seam_enforcement_test.go`, the new allowlist comment (F11): "imported for the told Role of a seat table" misstates the use.
   - "Told" in the neighbouring entries means a value the caller passes in.
   - Here `AheadCheckTable` sets `agentconfig.RoleAheadCheck` itself; no caller tells it a role.

4. **LOW** — `_lym/landing/summary.md` (F11): the change description does not mention the new `ahead-check` role and its `agents.yaml` skill list. That is a new config key an operator can set, while the "Settings" section lists only the `tapestry.yaml` keys.

Extra tool calls:
- grep for plan-approval and snapshot-plan wording across docs, recipes and packages: my context lacked those sites.
- read `docs/overview.md`, the jacquard recipe comment, `tapestry.yaml`, `boardengine/doc.go` hits and `ErrRecordsTipUnreadable` hits: the twins of the changed text were not shown.
- grep the package docs for Ahead-Check and read `pairTaskBranchLocal`: neither was in context.
- grep direct `.Status =` writes in `boardengine` and read the `loomshed` and `shedrecipe` doc sections: needed for twins of F13, F1 and F6.
