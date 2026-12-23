---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed lines were added, and the self-check then showed two cases they got wrong, so they also name the beam's own landing and a running task whose local file holds the key (--layer local)."
  - id: F2
    disposition: fixed
---

## Changes

- F1, fixed differently: `contracts/orchrole/role-beams.md` says which landings a set in the beam's worktree reaches,
  how to change a running task, and where to set the key for a task not yet started.
  `README.md` says the set reaches the beam's own landing and the tasks started after it.
  Commits `6334a6dd0` and `1ba0550ae`.
  The review left one fact unverified, that a task's own `run_settings` reach its local config file.
  It holds: Seed-Child writes them there (`internal/battenshed/seamchild.go:237-239`),
  and the local file is read before the tracked one (`internal/configengine/layers.go:721`).
- F2: replaced the docstring of `writeNewBeamSettings` with the proposed text
  and moved the reason for the unconditional commit to a comment above `subject`.
  One proposed line break is joined, since the comment linter refused it.
  Commit `b0839cdd7`.
- No test was added or changed, so no red-check was run.

## Self-check

- fix-code-correctness, LOW, a task's local value beats the command for a running task: fixed as proposed.
- fix-proposal, MEDIUM, the new sentences leave out the beam's own landing: fixed as proposed.
- fix-proposal, LOW, the same local-value case: fixed as proposed, with the first line above.
- fix-code-consistency, LOW, a value set in a running task travels back to the beam when the task lands: disputed, premise false.
  A landing never carries a per-worktree config file to the parent
  (`internal/landingshed/finalize.go:878`, `internal/landingshed/deps.go:355`).
- fix-code-consistency, LOW, the same local-value case: fixed as proposed, with the first line above.

## Disputed

## Deferred

## Handed to the parent

## Rulings
