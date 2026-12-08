---
dispositions:
  - id: F10
    disposition: fixed
---

## Changes

- F10 (`e49c1d305`): the trial 7 clause in the landlock-trials index entry (`docs/research/README.md:320`) and in the study's preamble `outcome` (`docs/research/platform/landlock-trials-2026-12.md:11-12`) now says the area's restriction closed inherited descriptors until it was removed from lym, the confinement moving to the tenter module.
  `status: open` and the index outcome's opening `open;` are kept, and the report's body is unchanged.
  Premise checked: no `closeInheritedDescriptors` or `func Restrict` remains in `internal/areaengine` or `internal/areacli`.
  Docs only, so no test was added or red-checked; `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
