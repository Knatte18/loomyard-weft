```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changes (fix-code-correctness lens).

**Findings**

1. LOW — `carriedHandedReason` / `withCarriedHanded` (`internal/shedadapters/bouncerdecision.go`) can make a finding count as handed when the earlier round's fixer-report handed it but its review marks a different class.
   - `handedByRoundsFixer` filters on design class only in the earlier review. The later finding keeps its class through `carries`, so this cannot go wrong in practice.
   - I found nothing to change.

2. LOW — `withCarriedHanded` writes into the map it receives.
   - `BuildRoundContext` passes `burlerengine.HandedToParent(...)`, which returns a fresh map, and `handedFindings` passes a fresh or nil map. No caller shares the map, so there is no aliasing bug.

**Walkthroughs**
- F1: a round with a handed F1 and `BlockingEscalates` on, in the soft-cap window.
  - `parentFindings` returns `handed = {F1: reason}`, which `routeDecisions` now passes to `escalateUndecided`.
  - `len(handed) == 0` is false, so the budget branch is skipped and the round escalates with cause decision.
  - The new subtest asserts the cause and the reason in the brief. The fixer's red-check showed it failing with the condition removed.
- F2: round 3 with F3 carrying F1.
  - `carriedHandedReason(runDir, 2, "F1")` reads round 1's review and finds F1.
  - It calls `handedByRoundsFixer` on round 1's report and returns the reason, so F3 is marked held.
  - A missing review ends the chain with false. A missing fixer-report gives a nil map, which indexes safely and continues the chain.
  - The red-check showed the new row failing with the chain removed.
- Callers of the changed `escalateUndecided` signature: the only caller is `routeDecisions`, and it is updated. `RecordInScopeContinue` and `parentFindings` reach the chain through `handedFindings`.
- F5: the `GuardsAccepted` rows each build their own TempDir hub, so they are independent under `t.Parallel`. The red-check with the result inverted failed the scoper-go and scoper-none rows. The no-gate-config row passes either way, because it expects false and the inverted code also returns false there. That row is still correct as a regression row.
- Inline `ParseReview` use: the round-2 review fixture in `roundcontext_test.go` carries a `prior` entry for F1 only. It parsed, and the gate passed.

No BLOCKING or MEDIUM findings.

**Tool calls:** none made. My context already held every file I needed.

No throwaway repositories created.
