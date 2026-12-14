---
verdict: CONTINUE
rationale: "Round 1 carries two gating design findings at MEDIUM: F1 (a re-paired hub stays listed under its old farm machine, so that machine's throttle can apply) and F2 (the throttle is read before the farm wait, not at grant)."
---

The latest review carries no BLOCKING finding, but F1 and F2 are class `design` at MEDIUM, so the loop has not converged.

F3 (MEDIUM, `decision`) is not gating-class, but it stays open: the author must choose how the one-slot lock relates to farm priority and the weighing.

F5 names `PATTERN-cli-cobra` without citing a violation of it. The review says the code follows the entry and that only the `Pattern-Departure:` trailer for the departure from the Goal is missing, so F5 keeps its class and severity.

No finding is relabelled. The review carries no `## Focus departures` section.
