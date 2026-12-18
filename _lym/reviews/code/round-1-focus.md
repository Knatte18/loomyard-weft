---
round: 1
focus:
  - "internal/raddleparser/check.go dependencies(): for a `<hub>:<slug>` wait, only the hub listing and the slug's presence are checked. Settle how an entry that is already done on the other hub, or gone or pruned from its board, should fare at propose, approve and filing time. Compare with the local rules (depends-landed, board_checked gone passes as landed) and with ForeignRecord's done/gone states in internal/boardengine/foreign.go."
  - "Filing path (internal/loomcli/raddlewiring.go openHubBoard, internal/boardengine/raddlefile.go): trace a foreign wait from the approved proposal through Raddle-File's board write. Settle whether the write's check can refuse a filing that the proposal check passed, what that does to the run, and whether the new seams change behaviour for the other openHubBoard callers (also in internal/loomcli/decision.go)."
  - "Every other reader of a part's DependsOn (cycle detection, reachable, depends-missing, packages-shared, RecheckBoard's Dropped list, rename or repoint of filed slugs): settle whether each treats a `<hub>:<slug>` value correctly."
  - "Malformed or edge forms of the value (empty hub or slug, a handle where a slug is expected, the run's own hub shortname): compare what CheckForeignDependency in internal/hubboard/foreignhub.go admits with what `lym board set-deps` admits."
  - "Tests: check.go's tests use a stub ForeignDependency. Settle whether CheckForeignDependency itself, its wiring in raddlecontext.go and openHubBoard's seams are exercised by any test."
  - "contracts/stencils/raddle/raddle-template-agent.md and the other places that tell an agent what depends_on may hold: settle whether any is stale or leaves the agent unable to find another hub's entry, and whether the spec and commit message match the code."
---

Seed pass: no round has been judged. The decision record holds only its Goal section, so the Goal is the answer key.
