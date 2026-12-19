---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed wording (keeps a language row off) left out lifting a kept-off row, which the row also refuses (internal/shellguard/rows_integration_test.go:406, keep_off_remove). The steer says changes which language rows are kept off instead."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- **F1** (fixed differently): reworded `steerPeerGrantDeny` and its comment in `internal/shellguard/rows.go`, and re-rendered `internal/shuttleengine/claudeengine/testdata/settings-golden.json`, which pins the text (the fact the review left unverified).
  Two commits: the proposed wording, then the correction from the self-check.
- **F2**: `peerengine.SetSlots` returns the cap it replaced, read under the record lock, and `runSlots` reports it as `previous_slots`.
  The question shown before the yes still reads the record without the lock, which the finding's fix did not ask to change.
  Red check: with the assignment of `replaced` removed, `TestPolicyFileFollowsEveryChange/FarmUserMachineKeepsPolicy...` failed with `replaced 0`, want 1.
- **F3**: added rows to the `slots` subtest of `TestPeerVerbs` for other hubs, the cap already held and an unapproved peer.
  Red check: with the three matching conditions of `slotsOnlyWayForward` broken, the three rows each failed; the conditions are restored.
  The pending-offer and `--offer` token conditions have no row, as the finding's fix did not ask for one.
- **F4**: the change description's blast radius is `farm`; `lym loom validate-description` passes.
- **F5**: stated the no `--offer` and differing `--slots` conditions in `docs/gate-farm.md`, `internal/peercli/doc.go` and the `approve` help Long.

## Self-check

- fix-code-correctness, LOW (steer omits lifting a kept-off row): fixed as proposed, merged with the fix-proposal finding.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the same steer gap): fixed with my own wording, changes which language rows are kept off.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
