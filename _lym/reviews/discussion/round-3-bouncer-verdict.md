---
verdict: CONTINUE
rationale: "F6 is BLOCKING (design): D2 states no frame-ancestors, so D15's bound does not stop an old dev-mode tab framing the replacing server; it is a new key, and the only carried finding, F7, is LOW, so the loop is progressing and not circling."
---

Round 3 has two findings: F6 (BLOCKING, design) and F7 (LOW, design, carries F5).
F1 to F4 are reported resolved, and F5 stays open as F7.

F6 gets a key of its own, `dev-mode-tab-frames-successor-server`.
Its route is framing and an operator's click, which is a different defect from the old tab's own POSTs that `dev-mode-unbounded` recorded, and the review does not carry it from an earlier finding.

F7 maps to `reexec-idle-exit-vs-child-in-flight`, open in rounds 1 and 2.
At LOW it is not a gating finding for the circling rule.

No finding is relabelled or departed from.
No finding cites a PATTERN entry, and the review has no focus departures to ratify.
