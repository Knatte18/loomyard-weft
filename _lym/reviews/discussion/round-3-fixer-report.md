---
dispositions:
  - id: F4
    disposition: fixed
---

# Fixer report, discussion round 3

## Changes

All in `_lym/discussion/decision-record.md`:

- F4, D3's first bullet: every later connection proves the recorded key, except one that carries signed releases alone (D15).
- F4, D6's opening: each connection opens with the key proof, except D15's release-only link.
  The proposed sentence is split in two to keep each line under 120 characters, and "bar" reads "except".
- F4, the `PATTERN-peer-join` bullet: the rule text is the one the review proposed.
  It measures 278 characters, under `MaxEntryTextChars` (280) in `internal/pattern/check.go`.

No code or test changed, so no gate ran.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
