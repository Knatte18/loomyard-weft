---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- **F1** (commit `c012a2974`): `docs/research/llm-code-run-unconfined.md` keeps `status: open`.
  Its preamble `outcome` now opens `open;` and says proposed changes 2 and 8 are made:
  `GOTOOLCHAIN=local` and `-mod=readonly` on the gate's prebuild, source key and package expansion and on `impactset`'s `go list` calls,
  and `GOTOOLCHAIN=local` on the farm's hub-side Go calls.
  It ends by saying the other proposed changes are not made.
  `docs/research/README.md`'s index entry carries the same outcome on one line.
  The review's parenthetical names the unmade changes as 1, 3-7, 9 and 10, but the study lists 15, so the outcome says "the other proposed changes" instead of naming them.
  `TestResearchPreamble` passed through the gate (tier0, 20 passed).
  No test was added or changed, so no red-check was needed.

## Disputed

None.

## Deferred

None.

## Rulings

None.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal: no findings.
