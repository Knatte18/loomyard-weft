---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (fixed as proposed, commit `ab831c675`):
  the `outcome` of `docs/research/bug-hunt-sessions.md` and the study's `Outcome:` line in `docs/research/README.md` now name five of the twelve filed faults as fixed,
  adding `beam-ready-skips-owner-check` and `beam-merge-parent-after-ready`, and say the other seven stay open.
  The status stays `open` and both texts open with `open;`.
  The preamble's folded scalar is rewrapped onto three lines to keep each under 120 characters.
  `TestResearchPreamble` in `./cmd/lym` passed through the gate (tier0, 20 passed).
  No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
