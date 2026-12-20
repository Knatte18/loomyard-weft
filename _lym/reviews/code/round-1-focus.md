---
round: 1
focus:
  - "internal/orchcli/start.go orchReceiver and internal/orchcli/cli.go wiring against the record's Idea, which names orchroute.StrandOf while the diff calls orchroute.FixedStrandName: settle whether the two differ in any state a bring-up can reach (orch state recording a GUID that reed's state holds under another name while the listed-strand lookup misses it, no orch state at all), and whether the receiver is the right one in each, and whether the departure is recorded where the rubric expects it."
  - "internal/orchroute/walk.go FixedStrandName as the new source of the name: it tells a beam from the prime through fabricengine.PrimeName and errors where that fails, which the replaced code never did. Settle what relaunchStrand (start.go) and its callers now do on each error path, and whether every such error still carries a way forward that tells the operator what to run next."
  - "Callers and siblings of the changed name: settle whether any other site still builds an orch or creel receiver name for a beam without its slug, or depends on the old prime name (creel steps, notices, remote-control naming, comments and docs describing the unlisted name)."
  - "internal/orchcli/start_test.go TestStart_Refusals, harness_test.go and beam_integration_test.go: the refusal case now injects its error through a stub and the harness stubs the name as a constant. Settle whether any test still covers the real wiring's missing-shortname refusal and the prime's unlisted name, whether the new beam assertion fails on the old code and exercises the production closure, and whether the integration-tier test it sits in is run by the gate that covers this change."
---

Seed for round 1: the diff is small (a production change in `orchcli`, its tests and a ratchet entry), so the entries centre on the choice of name source, its new failure paths, missed siblings and what the changed tests still pin.
