## Goal

```markdown
## Aim

Measure whether Septim's WSL2 runs this repository's gate tiers fast enough that the gate farm in `remote-gate-farm` is worth building.
Read `docs/research/gate/septim-farm-study.md` and the `remote-gate-farm` note first; this task measures what they leave open and builds nothing.

## Access

- Septim answers `ssh -p 2222 henri@192.168.1.74` with Neve's key; Go 1.26.8 and git 2.43 are installed, 16 cores, 30 GB RAM.
- Make no git checkout on Septim: send the tree at the task branch's base commit as a tar stream over SSH into a tmpfs under `/dev/shm`,
  as the design in `remote-gate-farm` does, and delete it when the measurement ends.
- Keep the Go build cache for the Septim runs inside WSL2 (a tmpfs path through `GOCACHE`).
- Run tier1 and tier2 on Septim as this hub's gate config defines them, and on Neve through `lym gate test`.
  If a guard refuses the remote command, stop and ask the parent; never work round a guard.

## Runs (exact cap)

- Tiers: tier1 and tier2, nothing else.
- Machines: Septim and Neve.
- Per tier and machine: one cold run (empty Go build cache) and one warm run (right after, same cache). Eight runs in all.
- Plus one timing of the tar transfer of the tree to Septim, and of the cache size after the cold runs.

## Report

Write `docs/research/gate/septim-gate-measure.md`: a table of wall time and CPU time per run;
Neve's load average and the number of other gate runs during each Neve run; the transfer time.
End with a recommendation, from the numbers alone, whether the gate farm is worth building, and the open points the numbers do not settle.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-11-29): No run on Neve

Decision: No measurement runs on Neve; Neve figures come from its gate history.

Rationale: Operator, 2026-11-29: nothing of this task runs on Neve, only on Septim.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
