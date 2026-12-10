---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- **F1** (commit `acd3aa3fd`):
  - `TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped` (`internal/orchengine/watcher_test.go`) now calls `e.withSkills()`.
    After the plugins tick it ends the skills turn with `e.endTurn("skills loaded")`,
    and `wantCalls` starts with `reloadPluginsCall, reloadSkillsCall`.
  - `TestCompact_HookDeliveredPointerIsSkippedAndAStaleMarkIsTyped` (`internal/orchengine/watcher_compact_test.go`) now calls `e.withSkills()`.
    It ends the skills turn after the plugins tick and asserts `e.s.count(reloadSkillsCall) == 1`.
  - Red check of the unverified fact: I inverted the mark-time comparison in `hookDelivered` (`internal/orchengine/watcher.go:1336`) and ran both tests through the tier0 gate.
    Seven of ten subtests failed.
    Skip rows typed the pointer and left the mark (`watcher_test.go:1651`, `:1657`; `watcher_compact_test.go:600`),
    and typed rows went idle without typing it (`watcher_test.go:1646`; `watcher_compact_test.go:600`).
    I then restored the comparison: `git diff` showed no change to `watcher.go`, and the full `./internal/orchengine` package passed (429/429).
- **F3** (commit `3b7b247f0`):
  - `contracts/orchrole/orch-role.md` and `contracts/stencils/orch/orch-template-reload.md` carry the review's replacement text.
  - Each sentence is split at its semicolon onto two lines to stay under the line-length limit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
