---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit 507a00e1a: `contracts/orchrole/role-autonomy.md`, Releasing every other note, now takes every note the section can build,
  and a bug note still a note past the prime's `beam.triage_wait_h` is taken like any other note.
  A younger bug note stays with Triage of bug notes.
  `_lym/landing/summary.md` carries the same rule in its Design decisions bullet.
  `lym loom validate-description` passed.
- Self-check fixes, commit 4ec7ec7d8: a bug note whose fix needs more than darn `light` or `solid` stays a note in this section too.
  `_lym/landing/summary.md` line 9 no longer says the section covers only notes not labelled `bug`.
- No test added or changed, so no red-check applies.

## Self-check

- fix-consistency, MEDIUM: `summary.md:9` still said the section covers every note not labelled `bug`. Fixed.
- fix-affected-set, LOW: the same `summary.md:9` line. Merged with the finding above and fixed.
- fix-proposal, MEDIUM: a bug note the triage left a note for a fix wider than darn would be released as `solid`. Fixed with a sentence in the section.
- fix-code-correctness, LOW: the "dobby lists every bug note it does not hold as due" claim.
  Fixed as it stands: triage.go:194 supports it, and the "held or passed over" wording covers a note passed over after listing.
- fix-code-correctness, LOW: `lym config beam --resolved` printing `beam.triage_wait_h` is unverified by the fork.
  The key is declared at `internal/dobbyengine/config.go:119` as a beam key, and the review names this read. No change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
