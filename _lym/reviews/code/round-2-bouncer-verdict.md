---
verdict: CONTINUE
rationale: "Round 2 carries BLOCKING F5 (after times measured at fe0fd7b34, before eb6d1f29c and aab582d56 changed the measured tests) and design MEDIUM F1 (.NET farm test CLR crash, one run in three), which is key dotnet-farm-second-run-clr-crash, open since round 1; no relabels."
---

The loop has not converged.

- F5 is BLOCKING, so the round continues on it alone.
- F1 is a gating-class MEDIUM on a key open in round 1.
  The review lowered it from BLOCKING and gives its reason; it names a choice for the run's parent between accepting the crash and removing its cause.

The other round 1 keys are resolved.
The review carries no `## Focus departures` section.
