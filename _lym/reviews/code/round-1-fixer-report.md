---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Kept the proposed pid check with proc.IsRunning, and also record and compare the process start time, so a recycled pid never blocks a start; a self-check fork showed the bare pid check can refuse behind an unrelated process."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

F1 is a `decision`-class finding held by the parent; this report leaves it out.

## Changes

- F2: `ABeamStartFromAHostShellRelaysTheRunInsideTheArea` now also reads the output file `areaengine.BeamStartOutput(hub, prime name)` and asserts the relayed output holds its last line.
  **Not red-checked:** `TestArea` is skipped by the gate on this kernel (`--- SKIP: TestArea`, it needs an area), so the subtest never ran and its failure with `ran=false` is unverified.
- F3: `beamStartInArea` sets `Timeout: bootAnswerTimeout` on its request.
- F4: the start command's RunE refuses `all && slug != ""` before `BeamStartFromHost`; `start` no longer holds the check.
- F5: `supervisor.beamStart` keeps the latest start per worktree name under `beamStartsMu` and refuses a second request while that process runs.
  The record holds the pid and start time, so a recycled pid is no match.
- F6: `warnUnusedAreaFile` warns once per hub path in a process, through a `sync.Map`.
- F7: the way forward of `refuseBootWithoutAreaFile` names `lym beam start`, and so does the sibling refusal in `RefuseSpawnOutsideArea` (a self-check finding).
- F8: the wakeups background lists the host's wait on a beam start.
- F9: `relayEnvelope` reads the file's last `maxEnvelopeBytes` through `readEnd`.

The tier 0 gate passed for the four touched packages, and the tier 1 run of `./internal/areacli`, `./internal/hubgeom`, `./internal/beamcli` and `./internal/areaengine` passed with `TestArea` skipped.
`lym loom lint-comments` is clean.

## Self-check

All four forks returned a report.

- fix-code-correctness, LOW, pid recycling in the F5 guard: fixed (start time compared).
- fix-code-correctness, LOW, F2 subtest unverified because `TestArea` skipped: not red-checked, as above; no change to make.
- fix-proposal, LOW, pid recycling in the F5 guard: fixed, duplicate of the first.
- fix-consistency, LOW, `RefuseSpawnOutsideArea` still names `lym area start`: fixed.
- fix-consistency, LOW, `internal/areacli/init.go:61` names `lym area start`: disputed, premise false; `lym area init` there is followed by turning the switch on, and `lym area start` is the verb that starts the area, with no tmux attach route replaced (`internal/areacli/init.go:61`).
- fix-affected-set, LOW, same `RefuseSpawnOutsideArea` text: fixed, duplicate.

## Disputed

- Self-check finding on `internal/areacli/init.go:61` (fix-consistency, LOW): premise false.
  The `next` text there tells the operator to turn the area on and start it, which `lym area start` does; F7's replaced route was the pair that started a tmux server for a reed attach.
  Evidence: `internal/areacli/init.go:61`.

## Deferred

Nothing deferred.

## Rulings

No ruling reached this round.
