---
round: 1
focus:
  - "internal/boardengine/ownerplan.go against the removed code in holdwrite.go and ownerset.go: does the in-memory decision code keep every branch, refusal and write order the old code had, with no I/O left in it?"
  - "internal/boardengine/ownerplan_test.go and the shrunken holdwrite/ownerset integration tests: is every behaviour the deleted integration tests pinned still covered at some tier, and do the tier0 rows assert literal expected values rather than values computed by the code under test?"
  - "boltreplay, originreconcile, pushreplay, statuspushed, endedset and registrysetter integration tests: did the sharing of hubs and the parallel runs loosen or drop any assertion, tolerance or limit of a test that exists at the base, and is a Loosened-Check trailer present where one did?"
  - "Shared-rig tests run in parallel: can two tests touch the same hub, branch, clock or environment state, and does any test still check what its name and doc comment state?"
  - "_lym/landing/summary.md and the commit messages: do the before and after tier timings, two runs each, appear, do they come from commands that reached the changed path, and is the Merge danger section's door and blast radius true to the diff?"
  - "docs/research changes: does the report edit stay a measurement record, and does any repository document name the tooling that wrote the change?"
---

Scope is the committed diff over the stated base; the decision record carries only the board entry, with no Scope or Acceptance sections.
