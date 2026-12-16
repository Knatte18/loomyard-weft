---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed first sentence says every leftover entry blocks no resume, but an entry with no procStart that matches a later process holds unproven. The sentence now limits the claim to an entry that records a procStart."
---

# Code review round 1, fixer report

## Changes

- **F1.** `PIDInNamespace` returns `(int, bool, error)` on both platforms, and `innermostPID` returns its read error.
  A status read error is returned only when no other process matches.
  `liveHolder` returns the error as a fourth result.
  `checkResumable` warns, `sessionHolder` sets `unreadable`, and `registryHoldsLiveEntry` reads it as no holder.
  Doc comments are updated to match.
- **F2.** Both comments are replaced.
  The `doc.go` one is two sentences instead of the proposed one, to satisfy the comment linter.
- **F3.** The leftover-entry sentence in `doc.go` is replaced by two, the first limited to an entry with a `procStart`.
- **Change description.** `_lym/landing/summary.md` gains a design decision for the failed lookup; `lym loom validate-description` passes.

No test was added or changed, as F1's `fix` states none is needed, so nothing was red-checked.
The error paths of `PIDInNamespace` have no test.

Verification: `lym gate test --guards` on `internal/proc` and `claudeengine` passed, and the comment lint passed.
`lym gate test --tier 1` on both packages passed, with all cases of `TestClaude_HolderInAnotherPIDNamespace` run and passing.
The one skipped test there is `TestUsageEndpoint_Contract`.
That tier 1 run preceded the self-check's comment-only edits.
`GOOS=windows go vet ./internal/proc` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (change description omits the failed-lookup behaviour): fixed.
- fix-proposal, MEDIUM (`liveHolder` and `PIDInNamespace` comments overstate which lookups error): fixed.
- fix-proposal, LOW (F3's unqualified first sentence): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
