---
verdict: CONTINUE
rationale: "Round 1 carries two BLOCKING findings (F1 unix-socket forwarding left open by the sshd drop-in, F2 TestFarmPair starting a farm server outside lymbin against PATTERN-test-isolation) and design-class MEDIUMs F3-F8 and F10, so the loop has not converged."
---

Round 1 is the first round and no prior ledger exists, so nothing can have converged.

Gating findings: F1 (BLOCKING, design), F2 (BLOCKING, decision), F3, F4, F5, F6, F7, F8 and F10 (design, MEDIUM). F9 is a MEDIUM decision finding and F11 to F14 are MEDIUM consistency findings. They are not gating by class, but the BLOCKING and design findings already force CONTINUE.

F2 cites PATTERN-test-isolation, which the declared changes do not list. It is an ordinary finding, with BLOCKING as the reviewer labelled it. I relabelled no finding and departed from none. The review has no Focus departures section.

No PATTERN-gate-farm violation was cited, so the declared-change weighting did not come into play.
