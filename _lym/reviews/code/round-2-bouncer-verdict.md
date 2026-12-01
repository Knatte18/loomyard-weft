---
verdict: CONTINUE
rationale: "Round 2 F1 and F2 are design-class MEDIUM findings that map to keys open since round 1 (down-farm-probe-reason-not-in-gate-status, probe-exit-5-untested), so the decision rule gives CONTINUE; F1 was relabeled from decision to design as the review's own entry shows."
---

Round 2 carries two MEDIUM findings, both of class `design` in the review.

- F1 maps to `down-farm-probe-reason-not-in-gate-status`, open in round 1 and unchanged: `State.DownReason` was not touched.
- F2 maps to `probe-exit-5-untested`, open in round 1 and unchanged: no seam and no test for exit 5 of `lymfarm --probe`.

Both keys are open in an earlier round and the latest finding on each is gating-class at MEDIUM, so the loop has not converged.
Round 1's F2, F4 and F5 are resolved; the review shows each one's fix passing.

Class relabel: the ledger carried both keys as `decision` in round 1; the round 2 review files them as `design`, and the ledger now copies that class.
No BLOCKING finding is relabeled.
No `## Focus departures` section is in the review.
