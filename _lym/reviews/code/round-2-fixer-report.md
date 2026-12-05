---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: `pattern/PATTERN-config-layers.md`, `Local files` bullet on the area file.
  Kept the claim that only `internal/areaengine` reads the area file from outside the area.
  Replaced "no hub layer holds an area setting" with the hub-wide `area` module's switch `area.enabled`, read by `internal/areaengine` with no symbolic link followed, and the rule that the area is on only while the area file exists and the switch is on.
  Fixed as proposed.
  Committed as `0b6d56a41`; `lym loom lint-comments` passed.
  No test added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings; its symlink clause was unverified there and was verified by the next two lenses.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.
F2, F3 and F4 are `decision`-class findings held by the parent, so this report leaves them out.

## Rulings

None reached this round.
