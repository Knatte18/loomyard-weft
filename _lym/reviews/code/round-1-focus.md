---
round: 1
focus:
  - "internal/shedadapters/capgrant.go and every cap reader (circling verb cap check, Bouncer atHardCap, Harden-Bouncer cap reader, arbiterstop budget, driver awaits-operator fact, arbiter eligibility): does each read the per-segment grant, and is a grant never recorded twice per segment per run, including after a restart or handover?"
  - "internal/shedadapters/circling.go and internal/loomcli/circling.go: does the in-scope check admit an escalation at the hard cap whose segment holds a grant, of any cause (budget as well as decision), and does continue below the raised cap work after an earlier budget continue in the segment?"
  - "internal/shedarbiter/rulings.go, call.go and internal/loomengine/arbiter.go: do the ruling paths follow D3 for each case (continue --in-scope below the cap with fixer work, accept below the cap with no fixer work and a green gate, accept at the cap) and does each hand-on case still hand on, in particular accept over an open BLOCKING finding or a red gate, a held or operator row, and a scope change?"
  - "Decision-for note slug and title in internal/sheddriver/arbiternote.go and the stencil: is the slug built from run slug, perch, round and finding id so a relaunch rewrites the same note, and does the note name the arbiter as the one who ruled?"
  - "Event actor wiring in internal/loomcli/events.go, internal/battencli/events.go and drive.go: does every call the arbiter takes, a ruling or a grant, record a hub event with actor arbiter and class lym-settle, and does the hub events doc match?"
  - "Raised-cap stop: at the raised cap is the stop still the operator-step severe halt, with no accept passing over an open BLOCKING finding?"
  - "contracts/stencils/loom/loom-template-arbiter.md against the amended D3 and D4 entries: does the stencil drop, weaken or contradict a rule the entries did not ask to change, and does repository text name the tooling that wrote the change?"
  - "Test economy: new tests in circling_test.go, call_test.go, bouncer_escalation_test.go and arbiterstop_test.go against existing coverage, and any tautological expected values."
---

Seed focus for round 1, drawn from the decision record's D3, D4 and the amended entries on the arbiter's extra round and actor naming.
