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
    disposition: fixed-differently
    reason: "The proposed name, a head with no board entry, states the opposite of the code: parentOfChain builds a head the board lacks with Entry true (internal/hubgeom/tasksetting.go:100). The row builds Entry false on a worktree head, so it is named after a beam's head instead."
  - id: F7
    disposition: fixed
---

## What changed

- F1: `pattern/PATTERN-config-layers.md`, `## Per-task beam settings`: the exception names `beam.window_placement` beside the account keys, with the reason.
- F2: `configcli` refuses a worktree or local `--set` of `beam.window_placement` where the worktree's place in the chain is an entry's (`refuseUncountedSet`), and `doc.go` says so.
  The fact the fix left unverified was read in `internal/hubgeom/tasksetting.go`: `TaskSettingChain`'s head has `Entry` false for a beam and true for a task, note, plain project or a slug the board lacks.
  A subtest of `TestConfigOverRealHub` covers the refused task worktree and local files and the allowed prime local file.
- F3: `mode_from` reads `desktop.window_placement on this machine`.
- F4: the outer way forward names the task's or project's `run_settings`, or the beam's or prime's file the error names.
- F5: the two entry-place rows moved to `TestLookupTaskSettings_BoardEntryPlaces`, now checking the source index too; the added fields are gone from the subtest.
- F6: the row is renamed to `a beam's head takes its local file over its parent's worktree file`.
- F7: the unreachable `TemplateSource` case is gone.
- From the self-check: a bad `window_placement` gets its own refusal text in `dobbyengine`'s `checkTaskSetting`, naming `run_settings`, a set in the beam or prime, and `--unset`.
  The `--set` refusal also names `--unset` and says the upsert adds a missing entry.
  The `setModule` doc comment names the one key refused.
- Comment layout: the comments added to `setModule`, `refuseUncountedSet` and `configcli`'s `doc.go` are rewritten
  as one sentence per line, each under the line limit.

### Red checks

- `TestLookupTaskSettings_BoardEntryPlaces` (tier0), with `readsOwnFiles` passing over no key: both moved rows ran and failed, answering `off` from source 0 where they want `next` from 1 and `same` from 0.
- `TestConfigOverRealHub` (tier1), with the refusal disabled: the new subtest ran and failed, `dispatch of the set (the task's worktree file) = 0; want 1`.
  Its first red run failed by a panic on a nil sync, so the test now passes a fake sync.

### Gate

`lym gate test --tier 1` over `configcli`, `dobbyengine`, `reedcli` and `configreg`: 1704 passed, 0 failed, 16 skipped.

## Self-check

- fix-code-correctness, MEDIUM, a bad `run_settings` value's way forward names the refused set: fixed-differently.
  The message changed; the `RefusedTaskMode` assertion stays, since the command it matches is still printed, now scoped to the beam or prime.
- fix-consistency, MEDIUM, `dobbyengine`'s way-forward texts name a refused command: fixed.
- fix-consistency, MEDIUM, the `setModule` doc comment overclaims: fixed.
- fix-consistency, LOW, the refusal names an entry that may not exist: fixed.
- fix-proposal, MEDIUM, the F6 row name states the opposite of the code: fixed.
- fix-proposal, MEDIUM, a bad `run_settings` value gets a refused way forward: fixed.
- fix-proposal, LOW, the F2 refusal names an entry that may not exist: fixed.
- fix-affected-set, MEDIUM, the load refusal's repair command is refused and `--unset` is unnamed: fixed, by naming `--unset` in both refusals.
- fix-affected-set, LOW, the `run_settings` way forward names the refused command: fixed.

## Disputed

## Deferred

## Rulings
