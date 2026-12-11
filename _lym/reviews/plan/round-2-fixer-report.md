---
dispositions:
  - id: F11
    disposition: fixed
---

## Changes

- F11: fixed as proposed in `_lym/plan/07-readers-carry-the-reading.md`, `File length.` paragraph.
  It now names `internal/sheddriver/drive.go`, `internal/loomcli/wiring.go` and `internal/beamcli/dobbydeps.go`,
  and routes `runAutonomyStamps.reading` into `internal/beamcli/dobbyevents.go` beside `readLevelOrError`.
  `dobbydeps.go` keeps `readLevel` and `readLevelInTick` at their present length or shorter, and the card lowers the ratchet entry to the `wc -l` count where the file ends below 1306.
  Read: both files are `package beamcli`, `dobbyevents.go` is 65 lines and not in `fileLengthRatchet`, `dobbydeps.go` is 1306 lines with entry 1306.
- Self-check follow-ups, same paragraph: the route sentence now also widens the `dobbyevents.go` header, and says `readLevel` and `reading` share one read so `tellRefusal` runs once per read.
- No test added or changed, so no red-check.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW: `dobbyevents.go` header does not describe an autonomy reader — fixed as proposed (header widening named in the card).
- fix-proposal, LOW: `readLevel` and `reading` must share one read — fixed with an own change: the card says they share one read, without fixing a helper's name or location, which the implementer decides.

## Disputed

None.

## Deferred

None.

## Rulings

None on a review finding.
A decision notice, "Drop the slack-operator-only narrowing", reached the round after the fix.
It removes the `slack-operator-only` row, its Slack wiring and the D5, PATTERN, orch-role, stencil and glossary text,
so it recasts several plan cards beyond any finding's site.
Left undone; the parent was told once, with a request to return the run to Plan-Write.
