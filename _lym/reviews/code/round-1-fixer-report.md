---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed wording is kept but broken differently: the two proposed lines run past the 120-character limit on comment lines, so they are split, and the since-clause of the second is its own sentence."
---

## Changes

- F1 (fixed differently): `internal/configcli/doc.go` now says a config-change event names the key, the layer and the actor, that a default or worktree layer event also names the old and new value, and that a machine or local layer event carries no value because those layers stay off git and the event record is pushed.
  Not done as proposed: the two-line layout, since both lines would have broken the line-length limit.
  Premise read in `internal/hubevents/configchange.go`: `ConfigChangeDrafts` withholds the value for the machine and local layers only.
  Commit `751ca92cd`.
- Self-check fix: the last added line was still 120 characters, so it is now two sentences on two lines.
  Commit `cb341459c`.

No test was added or changed, since only a package doc comment changed.
`lym gate test ./internal/configcli` exited 0 after the last edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (`internal/configcli/doc.go` line over the length limit): fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
