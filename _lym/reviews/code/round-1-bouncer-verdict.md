---
verdict: CONTINUE
rationale: "Round 1 carries two design-class MEDIUM findings (F1 extra-language dependency loop in runFarmAttempt does not fall back past the dependency deadline; F2 DependencySource.run sets no WaitDelay so a pipe-holding child keeps the gate call hung), both gating; F3 is scope-class MEDIUM and non-gating. No relabels; no focus departures to ratify."
---

Round 1 is the first round; there is no prior ledger.

The review's top-level `verdict: APPROVED` is not a convergence signal; the decision is taken from its findings.

- F1 (design, MEDIUM): the extraGroups loop in `internal/gatecli/farmattempt.go` around line 546 logs and continues on a deadline error instead of returning a fallback, contradicting the new `runFarmAttempt` doc and `farmdoc.go`. Gating.
- F2 (design, MEDIUM): `DependencySource.run` in `internal/farmlisten/dependencies.go` around line 483 sets no `cmd.WaitDelay`, so the deadline does not end a stall held by a grandchild's inherited pipes. Gating.
- F3 (scope, MEDIUM): the decision record's fourth section asks for a fetch client with a timeout; the diff adds only the deadline. Non-gating by class; it leaves a choice for the author or the parent.

No finding cites a `PATTERN.md` entry, so no constraint weighting applies. The review has no `## Focus departures` section.

Two gating findings at MEDIUM remain, so the loop continues.
