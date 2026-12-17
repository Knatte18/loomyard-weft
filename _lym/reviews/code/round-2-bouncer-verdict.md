---
verdict: CONTINUE
rationale: "F1 is a design MEDIUM on usage-limit-read-before-transcript-lands, a key open since round 1, so the loop has not converged"
---

The decision rule requires `CONTINUE` while the latest round carries a gating-class finding at MEDIUM or worse on a key that was open in an earlier round.

- **F1** (design, MEDIUM) maps to `usage-limit-read-before-transcript-lands`, open in round 1. A re-sent turn's new failure is still read for the usage limit on the tick its line is read, so it blocks convergence.
- **F2** (decision, LOW) maps to `usage-limit-stall-unbounded`. It is not gating. The review reports the arbiter's ruling to accept the gap and keep the code.

The other ten keys open after round 1 are resolved by the latest review's prior list. `api-error-end-unrecognized-by-producers` stays resolved.

No finding was relabelled. No finding cites a `PATTERN.md` or `PATTERN.local.md` entry. The review has no `## Focus departures` section, so there is no departure to ratify or reject.
