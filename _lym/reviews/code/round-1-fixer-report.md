---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

Each finding is its own commit; no two share a changed file.

- F1 (`887b3ee6c`): `Watcher.tick` calls `oweRoleReread(&st)` where a fresh auto-compaction boundary is read, so the owed flag is saved before the hold is taken. The refused-hold row of `TestWatcher_AutoCompactionReloadsOnlyAFreshBoundary` now asserts `RoleRereadOwed`.
  Red-checked: with the call removed, that row fails at `watcher_test.go:1833`.
- F2 (`e562df54b`): the idle subtest of `TestResetForFreshLaunch` seeds both reread fields and asserts the reset keeps `RoleRereadOwed` and clears `RoleRereadOnLaunch`.
  Red-checked: with `ResetForFreshLaunch` also clearing `RoleRereadOwed`, it fails at `state_test.go:295`.
- F3 (`48688d14c`): `adoptStrand` sets `next.RoleRereadOwed = true` after the reset, and its doc comment says so. No test added: the review asked for none.
- F4 (`9bbd515ed`): the `State.RoleRereadOwed` comment and `doc.go` name the session-start hook delivery as a settle. The comment is reflowed into one sentence per line, since the comment lint refuses a mid-phrase break.
- F5 (`203f309fe`): the restart stencil header and the `RenderRestartPrompt` doc name an earlier unread reread as a cause. The stencil carries no `lym-stencil:` build header, so nothing to regenerate.
- F6 (`61b73c604`): `TestCompact_CycleReloadsPluginsThenPointerNamingTheNote` asserts `RoleRereadOwed` while resuming and its clear after the pointer's turn end.
  Red-checked: with `oweRoleReread` removed from `reloadAfterCompaction`, it fails at `watcher_compact_test.go:524`. The clear assertion after the turn end was not reached in that run, so it was not shown to fail on its own.

The package gate (`./internal/orchengine`, `./internal/orchcli`, tier0) passed after the changes: 734 passed, 21 skipped, 0 failed. `lym loom lint-comments` reports ok.

## Self-check

- fix-code-correctness: returned no findings.
- fix-consistency, LOW: `resetForOtherStrand` (`internal/orchengine/watcher.go:862`) moves `LaunchedAt` through `ResetForFreshLaunch` without owing a reread, the same shape F3 closed for the adopt. Disposition: deferred, see below. The finding is a further improvement the fix did not make worse, and the fork did not establish that the session at that point differs from one this start launched.
- fix-consistency, LOW: `doc.go` and the `State.RoleRereadOwed` comment list a launch, a clear and a compaction as setters and omit the adopt. Disposition: not a contradiction of the code; no change.
- fix-proposal: returned no findings.
- fix-affected-set: returned no findings.

## Disputed

None.

## Deferred

- Self-check finding on `resetForOtherStrand` (`internal/orchengine/watcher.go:862`): whether the watcher's reset onto another strand owes a role reread is a call about a path the review never raised and no test pins.
  What closes it: the run's parent decides whether the reset owes the reread, and a later task changes `resetForOtherStrand` to set `RoleRereadOwed`.

## Rulings

None.
