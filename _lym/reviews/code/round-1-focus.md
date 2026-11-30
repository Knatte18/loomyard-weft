---
round: 1
focus:
  - "Premise and reach of the drop: trace every reader of a profile's block for pawl (Seed-Child, beam project entries with their own `profile` field, a board task naming a profile that runs as a beam, recipe validation of a task's profile) and settle whether removing the blocks changes or refuses any run beyond what the amended board entry asks for, and whether the change description states that behaviour correctly."
  - "Upgrade path on an existing hub: follow the reconcile and then the registered reinterpretations in `internal/runprofile/reinterpret.go` and `internal/configreg/configreg.go` over hub files with shipped, tuned, partly tuned and aliased pawl defaults and blocks, including both an arras and a pawl default needing the drop at once. Settle whether the file always loads or is flagged with a usable way forward, and whether the later jacquard carry still sees what it needs."
  - "Leftover references: search the repository outside `_lym` for places that still say or assume a starting profile or default covers pawl (docs, config specs, help text, stencils, rendered README defaults, test fixtures), and check that the rewritten comments in `internal/runprofile/doc.go` and `reinterpret.go` are accurate against the code, including the claim about which perches read `loom.code`."
  - "Tests against what they claim: in `TestTemplateLadder` and `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop`, settle whether any assertion at the review base was removed or loosened without a `Loosened-Check:` trailer, and whether the pawl cases would fail if the pawl reinterpretation or the template change were missing."
  - "Commit trailers and merge danger: settle whether the amended board entry asks to fix a bug, and if so whether the range's commits carry a fitting `Root-Cause:` trailer; check the `## Merge danger` door and blast radius in `_lym/landing/summary.md` against what the diff changes on a hub that already has a profiles file."
---

The answer key is the board entry alone, with no added entries.
The diff goes past the template edit into a one-time rewrite of a hub's config,
so round 1 should weigh that upgrade path and the reach of the removed blocks first.
