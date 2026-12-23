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

# Round 1 fixer report

All six findings are fixed.
Each fix that changes a tracked file passed `lym gate test --guards` before its commit.

## Changes

- **F1** (`0c9f9b544`): `runFarm` in `cmd/lym/farm.go` tests the length before it reads `args[0]`, and its comment says what empty args get.
- **F2** (`_lym/landing/summary.md`, not committed here): the door is `one-way`, and the `WindowsSetupRevision` bullet says what a revert leaves behind.
  `lym loom validate-description` passed.
- **F3** (`d523f66cf`): the peers directory list in `pattern/PATTERN-lym-files.md` names the farm window's script.
- **F4** (`69d1f269a`): the window says the farm starts only once the machine's setup steps have run.
  Red-checked `TestTheFarmWindowSaysWhetherTheFarmRunsWhenItsServerIsGoneOrItsRecordIsBroken` with the line removed:
  it failed because `WatchLines()` with no server returned the first line alone.
- **F5** (`ad76137a4`): `docs/gate-farm.md` says the view reports a farm without the status directory as not running.
- **F6** (`e7c210545`): the three comments name the connected peers as well as the runs.
  The comment on `FarmWatchMode` is two sentences rather than the one the finding sketched, since the comment lint refused the wrapped form.

## Self-check

No fork reported a finding.

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings, and no set left unchecked.
- `fix-proposal`: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
