---
dispositions:
  - id: F1
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1, commit `29d04cb32`, with follow-ups in `aa6a43a6f`: `lym config area` over an area hub from a host shell no longer reaches `newHubCommit`.
  - `internal/areacli/configarea.go` adds `ConfigAreaFromHost`, which answers ran=false off Linux, inside the hub's own area and over no area hub, and refuses from inside another area as `BeamStartFromHost` does.
  - Over an area hub it accepts a single `--set enabled=true` or `--set enabled=false` and refuses every other form with a way forward.
  - It rewrites the switch file beneath the hub through `yamlengine.SetValues`, which keeps any other line of the file, and runs no git.
  - `internal/configcli/configcli.go` calls it from the `RunE` of `config` before `runResolved`, when the module is `area`.
  - The exemption entry in `internal/areacli/guard.go` stays.
  - `internal/areacli/doc.go` and `docs/overview.md` describe the host-shell form.
  - The one read of "unverified": `SetValues` keeps other lines through its orphan-key graft, and `Bolt.Commit` stages every change, so the next board sync commits the file.
  - Test: `TestAreaCLI/TheSwitchAloneIsSetFromAHostShellOverAStoppedAreaHub` now also refuses `config area --layer local --set enabled=false`, asserts the Bolt checkout's HEAD did not move after the accepted set, and asserts the file holds `enabled: false`.
  - Red-checked: with the `ConfigAreaFromHost` call switched off in `configcli.go`, that subtest failed on the refusal text and on the moved HEAD through `lym gate test --tier 2 ./internal/areacli -- -run 'TestAreaCLI|TestArea$'`. The break was restored and `git diff` was empty.
- F5, commit `46aa05de2`: each beam start has an output file of its own.
  - `BeamStartOutput` takes a run number and names `beam-start-<worktree>-<run>.json`.
  - `supervisor.beamStart` takes the next value of `beamStartRuns` under `beamStartsMu` and answers the file's path in the new `Answer.Output`.
  - `beamStartInArea` relays that path instead of recomputing the name.
  - Test: the `TestArea/ABeamStartFromAHostShellRelaysTheRunInsideTheArea` subtest finds the file by a glob and requires exactly one.
  - Red-checked: with the run number dropped from the file name, that subtest failed with "left the output files [], <nil>; want exactly one".
  - Removal of a finished run's file: not made, see Self-check S6.

## Self-check

Forks: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set all returned reports.
Their reports are saved beside this one as `round-2-fixer-report.lens-<lens>.md`.

- S1, fix-consistency, LOW, fixed: the `VerbBeamStart` comment in `internal/areaengine/protocol.go` named the worktree's output file (`a27cdea4f`).
- S2, fix-consistency and fix-affected-set, LOW, fixed: `docs/overview.md` described the full verb from a host shell (`95cbfc237`).
- S3, fix-code-correctness and fix-proposal, LOW, fixed: a supervisor from an older binary answers no `output`, so the host now refuses with a restart way forward (`1996733fc`).
- S4, fix-proposal, LOW, fixed: a missing switch directory made the host write fail with a misleading way forward, so `writeSwitch` creates it with `mkdirBeneath` (`aa6a43a6f`).
- S5, fix-proposal, LOW, fixed: the truncate then write left a window with an empty file, so `replaceBeneath` writes a temp file and renames it over (`aa6a43a6f`).
  Covered by the same subtest, whose accepted set now goes through that write and whose file assertion read it back.
  Not red-checked on its own: the atomicity is not observable from the test.
- S6, fix-code-correctness and fix-proposal, LOW, deferred: see the deferred section.
- S7, fix-code-correctness, LOW, disputed: see the Disputed section.
- fix-proposal also noted that the `TestArea` glob would match a sibling worktree named `<prime>-x`; it reported no defect and no worktree of that name starts a beam in the test.

## Disputed

- S7, ground `every fix worse`: `ConfigAreaFromHost` fails with exit 1 when `findAreaHub` errors, where the exemption alone once skipped that call.
  Ignoring the error would run the verb over a hub that could not be classified, which is the hole F1 closes;
  `BeamStartFromHost` treats the same error the same way.
  Evidence: `internal/areacli/beamstart.go:55`, `internal/areacli/configarea.go:56`.

## Deferred

- S6, LOW: the per-start output files are never removed, so one small file per start stays under the hub's area scratch directory.
  A removal after the host's relay is possible with `unix.Unlinkat` on a descriptor from `OpenBeneath`, but it deletes the file that `TestArea/ABeamStartFromAHostShellRelaysTheRunInsideTheArea` reads to pin that the start ran inside the area.
  What would close it: the parent decides to accept the accumulation, or to have the removal made together with a replacement pin of that test, such as the supervisor's own record of the start.

## Rulings

None reached this round.
