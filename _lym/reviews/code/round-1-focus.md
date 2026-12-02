---
round: 1
focus:
  - "internal/loomcli/circling.go: does the one-settler-per-Code-Review-stop admission refuse the orch while the arbiter holds the stop, and the arbiter while the orch holds it, naming the holder? Check that a refusal writes nothing, and that the hold is released on every exit path, including errors."
  - "internal/loomcli/circling.go and decision.go: can two concurrent callers both pass admission (check-then-act race), or can a stale hold lock a stop out for good? Does the decision.go change keep the existing in-scope recording behavior intact?"
  - "internal/shuttleengine/gatehold.go with run.go, session.go and wait.go: is a writer's typed input and mail held for the whole gate entry and its gate-fixer, and released on every path (gate pass, gate fail, fixer stop, run cancel)? Look for a hold that can deadlock the writer or drop mail instead of delivering it afterward."
  - "The gate-hold against the record's scenario: an expect-reply turn end followed by a LOOM mail while the gate-fixer runs. Does the diff stop the writer from committing the fixer's uncommitted edit, and does it handle the acknowledgement-only parent reply case the record names?"
  - "Test economy in circling_test.go and gate_test.go: do the new tests cover what broke (the race, the overlap) without duplicating each other or asserting static prose?"
  - "contracts/orchrole/orch-role.md and the doc.go changes: do they follow the repository's own comment and doc rules, and avoid naming the tooling that wrote the change in repository documents?"
---

Seed focus for round 1 over the diff `856e0c1d1..HEAD`, which holds both tasks from the decision record's `## Goal`.
