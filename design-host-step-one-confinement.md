# One tenter confinement per host step

`host-step-one-confinement` · Task · enhancement, fabric, gate · draft

Depends on: [`test-prune-heavy-packages`](design-test-prune-heavy-packages.md)

## Problem

`internal/fabricengine` spends most of its gate time in three non-parallel tenter tests:
HostMerge (about 50 s), HostGitRequest (about 27 s) and HostGit (about 5 s), measured on Neve on 2026-12-17.
Every git call in a host step runs under its own tenter start,
so a host step with many git calls pays the confinement start once per call.
Pruning the tests cannot pass that floor; the serial chain alone holds the package near 60 s.

## Change

Make one host step reuse one tenter confinement for all its git calls,
instead of starting tenter once per call.
The confinement's policy and what it allows stay as they are.

## Acceptance

- One host step starts tenter once, whatever its number of git calls.
- `internal/fabricengine` runs within 30 s on Neve, measured with one foreground
  `lym gate test --host local --tier 2 ./internal/fabricengine` before and one after; no repeats.
- Existing host-merge and host-git tests keep passing; extend them rather than adding narrow new ones.
