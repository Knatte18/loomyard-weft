---
dispositions:
  - id: F3
    disposition: fixed-differently
    reason: "The limit is stated at the places the fix names, but not with its wording that surviving commit times move to the folded group's commit. A store added in the baseline, the root commit, gets no filing time, because listStoredSketches skips a commit with no parents (internal/reportengine/raddle.go). The fix's list of missed stores also leaves out a store whose slug a later group removes and files again, which the walk sees as a rewrite. The text states both cases."
  - id: F8
    disposition: fixed
---

## Changes

- F3: stated what a squashed board history no longer yields in `docs/overview.md` (both raddle passages), the `# Raddle` section of `internal/reportengine/doc.go`, the `ComputeRaddle` doc comment and the `lym report raddle` help.
  The help text is one place more than the fix names.
- F3: replaced "lists every Sketch ever stored" in the `lym board raddle` help and its unknown-slug refusal (`internal/boardcli/cli.go`).
- F8: added the folded-read-tip case to the `Bolt.Squash` doc comment.

No test was added or changed, so none was red-checked.
The gate passed for `internal/reportengine`, `internal/reportcli`, `internal/fabricengine` and `internal/boardcli`.

Commits: `100a886e6` (F3), `d61d6d48e` (F8), `a18d61078` (F3, from the self-check).

## Self-check

- fix-code-correctness, LOW, a slug removed and filed again within one group is not named: fixed.
- fix-code-consistency, MEDIUM, `internal/boardcli/cli.go` still promises every Sketch ever stored: fixed.
- fix-code-consistency, LOW, the same re-filed slug case: fixed, merged with the correctness finding.
- fix-proposal, MEDIUM, a store added in the baseline has no filing time: fixed.
- fix-proposal, LOW, the same re-filed slug case: fixed differently.
  Its wording, a store removed within a folded group whether or not its slug is filed again, would claim that a store added in an earlier group and only removed later is missed, and the walk reads that one.

## Disputed

## Deferred

## Rulings
