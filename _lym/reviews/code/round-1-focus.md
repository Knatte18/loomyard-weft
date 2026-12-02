---
round: 1
focus:
  - "internal/landingshed/finalize.go gateAndFix: in the mergedUpToDate case, is fz.mergeInBase set when changeTrustsNarrowing runs? If it is empty, the check returns false and the over-diff narrowing is lost even for a Go-only change. Settle whether the rule 'Go-only change keeps the narrowed tier0' holds on both switch branches."
  - "internal/gateslot/config.go NarrowingTrusted: the record trusts a change of only .go files outside docs/. The diff also treats a .go file under a testdata directory as untrusted. Settle whether that is licensed by the record, and whether the path.Dir split, the docs/ prefix and the extension check handle root-level files, renames, deletions and paths with odd separators correctly."
  - "internal/landingshed/finalize.go changeTrustsNarrowing: the diff runs from fz.mergeInBase to the task head. Settle whether that range holds every file the landing changes (the run's change and the parent commits merged in), and whether every failure path (nil dep, read error, untrusted) falls to the whole tier0 and never to the narrowed one."
  - "Beam landing rule: a beam landing on its parent must always run tier0 whole. Check that fz.deps.PullRequest.BeamRecord is the right signal for a beam landing and that no other path (Parent-Align, Code-Burler-Fix, Darn-Write, the darn Finalize tree-scoped call) still narrows for a beam or an untrusted change."
  - "Wiring: GateNarrowingTrusted is set in planVerifySource and darnVerifySource. Check that every other construction of the landing deps or verifySource (tests, seams, other cli entry points) either sets it or is safe with it nil, and that the nil case runs whole."
  - "The record's two open questions: tests that build and run the lym binary, and whether the rules also belong in the landing queue's batch gate. Check how the diff and the change description settle each, and whether a landing path that narrows is left outside the new rule."
  - "Test economy in finalize_gate_test.go, gateslot/config_test.go and verifygate_integration_test.go: look for duplicated coverage of NarrowingTrusted across the three files and for tautological expectations."
  - "pattern/PATTERN-gate-slot.md and the landingshed doc.go: check the prose matches what the code does, and that the docs name no tooling, tally or perishable specific."
---

Seed focus from the decision record's operator decision and the diff stat of the three commits in the range.
