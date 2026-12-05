```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness (checking the F1–F6 change set): no findings.

- **F1 (`watcher.go`):** `oweRoleReread(&st)` runs in `tick`'s fresh-boundary branch. The `readingChanged` save writes the flag, and `settleLaunchReread` can't clear it because `oweRoleReread` already zeroed `RoleRereadOnLaunch`. A same-tick restart passes the flagged `st` into `run(st)` (`restart.go:81`), so `ResetForFreshLaunch` carries the flag over. The existing `oweRoleReread` in `startAutoReload` still sets it again harmlessly.
- **F1 test:** the refused-hold subtest now asserts `RoleRereadOwed`, and the fixer's red-check shows it failing with the line removed.
- **F2 (`state_test.go`):** the red-check showed the new assertion failing (`state_test.go:295`) when `ResetForFreshLaunch` also cleared `RoleRereadOwed`.
- **F3 (`start.go`):** `adoptStrand` sets `RoleRereadOwed` after the reset, and `saveFreshLaunch` (`start.go:362-373`) persists `next` unchanged. `RoleRereadOnLaunch` stays false from the reset. `adoptStrand` has a single caller (`start.go:1022`). No test pins the adopt flag; the review's `fix` asked for none, and the rubric doesn't call it a finding.
- **F4/F5:** comment, doc and stencil text only; `lint-comments` reported `ok:true` and the gate passed.
- **F6 (`watcher_compact_test.go`):** the red-check showed the first new assertion failing (`watcher_compact_test.go:524`) with `oweRoleReread` removed from `reloadAfterCompaction`. The post-`endTurn` clear assertion wasn't reached in that run, so I didn't check that it can fail on its own. It still passes with the fix in place.

Tool calls:
1. `grep` of `restartOnTurnEnd` in `internal/orchengine/restart.go`: my context held only the call site, not whether the restart path carries the flagged `st` forward.
2. `grep` of `saveFreshLaunch` and `adoptStrand` callers in `internal/orchcli/start.go`: my context didn't show whether `saveFreshLaunch` overwrites the new flag or how many callers `adoptStrand` has.

No throwaway repositories were created.
