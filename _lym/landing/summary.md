# Start a new beam with pull requests off

A new beam now starts with `beam.pull_request: off` in its own `beam.yaml`, whatever its parent or the prime has set.
Until now it set no value, so its tasks took the nearest one up the chain, or the shipped `review`.
Every task landing could then open a pull request that nobody had chosen for the project,
and GitHub mails the people watching the repository about each one.

- Beam-Up writes the value before it first marks the pair a beam, in the same commit that drops the forked account keys.
  A value set on the beam later stays, also when Beam-Up runs again.
- Existing beams, the prime's value and the shipped default are unchanged.
- `off` still opens a pull request where GitHub's branch rules require one, and `lym beam pr open` works as before.
- A beam's landing leaves `beam.pull_request` out of its config-change notice,
  also when the value was set on the beam after creation.
- A key held in the worktree's local config file is left there and still wins over the tracked `beam.yaml`.

The help of `lym beam create`, `README.md`, `docs/overview.md`, the package docs and the orch role state the new start value.

## To check by hand

- How far a later change of the start value reaches, as told in `contracts/orchrole/role-beams.md` and `README.md`.
  A task's worktree forks the beam's `beam.yaml`, so setting `pull_request` on the beam misses tasks already started.
  That forked value also wins over `run_settings` of a grouping project under the beam.
  Check that the text in both places gives an operator the right steps.

## Merge danger

**Door:** two-way
**Blast radius:** beam
