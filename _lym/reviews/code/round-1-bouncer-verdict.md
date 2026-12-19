---
verdict: CONTINUE
rationale: "Round 1 carries one BLOCKING design finding (F1) and three MEDIUM design findings (F2, F3, F4), so the loop has not converged."
---

This is round 1 with no earlier ledger. The latest review has 10 findings: 1 BLOCKING, 6 MEDIUM and 3 LOW.

The gating findings are:

- F1 (BLOCKING): a down or build-mismatch cause is dated from the connection's start, so a farm-first run can go local at once during a deploy.
- F2 (MEDIUM): a farm wait behind a draining listener moves to this machine.
- F3 (MEDIUM): `FarmFirstWait` bounds each call, not the whole run.
- F4 (MEDIUM): the change description does not name all the changed tier1 tests left unrun.

No finding was relabeled. No finding cites a `PATTERN.md` or `PATTERN.local.md` entry. The review has no `## Focus departures` section, so there is nothing to ratify.
