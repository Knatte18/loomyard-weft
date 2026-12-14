---
dispositions:
  - id: F7
    disposition: fixed-differently
    reason: "The description is rewritten as proposed, with one claim narrowed. The proposed bullet said a hub with the old approved policy refuses every tented start; it says every tented start in a linked worktree. tentGuards adds the code store's objects, refs and logs probes only for a linked worktree (internal/shuttleengine/tenterreach.go), so a code run in the prime under the old policy is not refused by them."
  - id: F8
    disposition: fixed
---

## Changes

- F7: `_lym/landing/summary.md` — What changes names the policy change and the tenter bump;
  the Design decisions bullet that said they were missing now states them and what a tented hub's operator has to do;
  Tests names the prime-refusal row and the three new test functions.
  `lym loom validate-description` reports no finding.
  The file is a run record, so no commit of mine holds it.
- F8: `internal/shuttleengine/tenterreach_test.go` — a comment above each of the two without-Landlock rows of `TestTentReach`.
  No assertion changed, so there is nothing to red-check.
  Committed as `c0a2e2e90`, after `lym gate test --guards ./internal/shuttleengine` passed;
  `lym loom lint-comments --base 7629bfb84` reports no finding.

## Self-check

No fork finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
