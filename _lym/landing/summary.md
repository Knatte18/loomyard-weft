# Start a new beam with pull requests off

A new beam now starts with `beam.pull_request: off` in its own `beam.yaml`, whatever its parent or the prime has set.
Before, it set no value of its own, so its task landings took the nearest value above it, or the shipped `review`.
On a shared repository every such landing could open a pull request nobody had chosen, and GitHub mailed everyone watching.

- `Beam-Up` writes the value in the step that already drops the account keys the file forked with, before the pair is first marked a beam.
  A marked beam is left alone, so existing beams keep their setting,
  and a value set on a beam later stays when `Beam-Up` runs again.
- A beam's landing no longer names `beam.pull_request` in its config-change notice.
  The notice already left the key out when the parent set none.
  With a parent that sets `trail` or `review`, every new beam would otherwise have been reported as a change to re-apply on the parent.
- The help of `lym beam create`, the README, the overview, the package docs and the orch's beam instructions state the start value.

The shipped default, the prime's value, `lym beam pr open` and the pull request GitHub's branch rules can require under `off` are unchanged.

## Design decisions

- A value set in the pair before its first mark is overwritten, as the account keys already are:
  it cannot be told from the copy forked from the parent.
  This can happen only while the beam's setup is halted.
- A value in the worktree's local config file still wins over the written `off`.
- The setting also decides the beam's own landing, so a new beam flagged ready lands without waiting for a review
  until the operator sets `review` on it.
- The commit of the beam's `beam.yaml` has a new subject, since the file now holds more than the dropped accounts.

No test function is new: the existing beam-mark, notice and commit-subject tests cover the change.

## Merge danger

**Door:** two-way
**Blast radius:** beams
