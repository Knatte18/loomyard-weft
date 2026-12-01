---
verdict: CONTINUE
rationale: "F1 cites a violation of PATTERN-test-speed (tier0 tests stay serial without t.Parallel or a comment naming process state), so it gates despite its LOW/scope label; I relabel F1 to design/BLOCKING. F2 is a non-gating NIT."
---

The review's verdict is `APPROVED`, with F1 at LOW/scope and F2 at NIT/consistency.
By the class and severity labels alone, the decision rule would give `CONVERGED`.

F1's review entry cites `pattern/PATTERN-test-speed.md` as requiring `t.Parallel`,
with a comment naming the process-global state of a test that stays serial, and reports tests that have neither.
The constraints make a finding that cites a violation of a listed entry gating.
Where that conflicts with the decision rule, the entry rule wins, so F1 is relabelled from LOW/scope to BLOCKING/design.
The background file's "Tests run in parallel" section carries the rule as F1 cites it.
The review's note that the wall-time effect is small does not let me downgrade it.

F2 keeps NIT/consistency and does not gate on its own.
The review has no `## Focus departures` section, so there is none to ratify or reject.
This is round 1, so no key recurs and no fix counts as convergence.
