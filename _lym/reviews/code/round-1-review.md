---
verdict: APPROVED
---

The review range `bc805978b9d3e61ea46ecad190f7e487edb24df2..HEAD` holds one commit, `12885ad1`, which extends `operatorStepLine` in `internal/dobbyengine/autonomyfold.go`.
The Goal asks that the reconcile notice tell the prime orch that both levels now post the operator-step user note, and the new line does so.

## Focus entries

- **The line against `internal/relayengine/held.go` and `usernote.go`.**
  At every level, `holdOperatorHalt` holds a run over a `settle: operator` halt;
  it checks no level, and `internal/beamcli/dobbyrelay.go` wires `Hold`, `Verb` and `RunState`.
  For a halt of class operator-step whose status names a step, `fileUserNote` files one note per run and halt key.
  The note's body names the step, the `lym board set-status` close command, `lym tender resume <slug>` and `lym loom resume`.
  In three cases no note is filed, or it is filed late:
  a hold refused with `ErrRunOwnedElsewhere` gets no note, but the line's existing "is held" clause already excludes it;
  a status that names no step is no step only the operator can take, so the line's subject excludes it;
  a status not yet read leaves the note owed for a later tick, and the line promises no timing.
  The line promises the operator nothing the code does not do. Not a defect.
- **Commands and agreement.**
  The line says the note names the commands that close the note, lift the hold and resume the run.
  The note body holds those commands, so a reader learns where to find them.
  This agrees with `contracts/orchrole/orch-role.md:200-201`, with `operatorStepWay` in `internal/dobbyengine/chaseline.go` and its entry at `internal/dobbyengine/doc.go:343-344`,
  and with `internal/relayengine/doc.go:73-74` and `docs/overview.md:2735-2738`.
- **Scope.**
  A grep for the old wording across `internal`, `docs` and `contracts` finds only the changed line,
  and no test pins the notice's wording.
  The reconcile notice was the only text left naming just the hold and the Slack post.

The change description matches the diff.
Its `**Door:** one-way` and `**Blast radius:** reconcile` lines are well formed and fit a change to the wording of a notice already sent.
The commit needs no trailer.

## Rejected

- The note's resume command is always `lym loom resume` (`internal/relayengine/usernote.go:71`), while the knock-off names `lym batten run <slug>` for a batten run's own stop and the pair directory for a pair run (`internal/dobbyengine/chaseline.go:119-125`).
  This code predates the diff, and the diff does not touch it.
  The Goal asks only for the notice's wording, so a fix here is unrequested scope.
  It suits a board note for a later task.
