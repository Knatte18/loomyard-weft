---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1: in `lymnet/testkit/farmkit/probes/sources.yaml`, the `septim-osrelease` entry now says no command ran and the file was rebuilt by hand, is dated 2026-12-19, and its note says the operator recorded the kernel version on Septim on 2026-11-29. The recording itself is unchanged. Commit `83642acfb`.
- No test was added or changed, so there is no red check.
- `lym gate test --guards` passed: every tier line reports exit 0 and no failures.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round. The ruling quoted in F1's `fix` key was applied as that key.
