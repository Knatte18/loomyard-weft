---
dispositions:
  - id: F1
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (`10a79ef5c`): the `records` and `records_git_dir` placeholders now get the paired records worktree.
  - `shuttleengine.Config.RecordsDir` is set from `dirs.Records` in `LoadConfig`.
  - The runner, `CodeRunConfinement`, `RevivalWrap` and `operatorLaunchInTenter` pass it.
  - `tenting.forAgent` refuses a declared records placeholder when the root is empty.
  - The comments that tied the records worktree to the anchor are rewritten.
  - The fact the review left unverified holds. The shuttle config loads feeding a hub's `NewRunner` calls use `fabricengine.ConfigDirs`.
    The standalone loads set no Bolt checkout, so `forAgent` returns before it reads the records root.
- **F4** (`1b6171d3b`): the `internal/lymtemp/` line of `docs/overview.md` names the unswept session directory.
- **Self-check follow-ups** (`3cc956807`, `3ad8ba401`):
  - The new refusal's way forward now also fits a start from a checkout that is no code worktree.
  - `codeRunConfinement` and `revivalLine` take the loaded `Config` instead of separate Bolt and records paths.
  - `TestCodeRunConfinement`, `TestRevivalLine` and `TestOperatorLaunchInTenter` pin the `records` value.
    The last is the renamed `TestOperatorLaunchInTenter_AShuttleConfigThatFailsToLoadRefusesTheStart`, with its assertions kept.
- `_lym/landing/summary.md` is updated to match; `lym loom validate-description` passes.

Red checks, each with the code broken and then restored to an empty `git diff`:

- `TestRunner_StartsSessionsInTenter`: with the runner passing its anchor, the hub rows failed on `records_git_dir`.
- `TestLoadConfig_TemplateDefaultsResolve`: without the `RecordsDir` assignment, it failed on an empty `RecordsDir`.
- `TestForAgent/ADeclaredRecordsWorktreeThatIsMissingFails`: with the refusal disabled, it got an empty `records` value and no error.
- `TestCodeRunConfinement` and `TestRevivalLine`: with the worktree root passed as the records root, both failed on the `records` value.
- `TestOperatorLaunchInTenter` (tier 1): with the anchor passed, it failed on the `records` argument.

## Self-check

- fix-code-consistency, MEDIUM, stale change description: fixed.
- fix-code-correctness, LOW, no test at three call sites: fixed.
- fix-proposal, MEDIUM, way forward that cannot be followed from `_bolt` or a weft sibling: fixed.
- fix-proposal, MEDIUM, stale change description: fixed, the same defect as the consistency finding.

## Disputed

## Deferred

## Rulings
