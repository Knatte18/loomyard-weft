---
dispositions:
  - id: F5
    disposition: fixed
---

## Changes

- F5: `pattern/PATTERN-test-speed.md`, section `## A package holds to its test count`, last bullet, now says `The rise also drops the package's cost baselines until the landing sets them again.`
  The premise holds: `gateslot.RaiseBaselines` replaces a package's `PackageBaseline` with the raise alone.
  No test was added or changed.
  Commit `a1c3f0e45`, after a passing `lym gate test --guards`.

## Self-check

No fork finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings

No ruling message reached this session.
The arbiter's ruling quoted in F5's `fix` key is carried out by the change above.
