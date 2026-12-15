---
round: 1
focus:
  - "internal/raddleparser/check.go and check_test.go: does the check accept light on any part, solid only on an arras part whose cost_line names a trust or process boundary, and refuse every other profile on a darn part? Does it refuse an arras part whose cost_line gives no reason, per the Rules and the post-Discussion decision?"
  - "internal/boardengine/arrasrelease.go and the call sites in internal/battencli (startguard.go, runsettings.go, accountpick.go, wire.go), internal/orchcli/rolerequests.go, internal/beamcli/dobbytriage.go, internal/battenshed/deps.go: is a recipe arras task with no stored record refused at both release and run start, with a way forward naming motif? Is any entry path (resume, retry, other verbs) missed?"
  - "internal/runprofile/runprofile.go: does a discussed task with no profile resolve to light while non-discussed tasks keep the recipe default? Check every caller of the changed resolution for a path that still yields solid."
  - "contracts/stencils/raddle/raddle-template-agent.md, contracts/specs/raddle-proposal-spec.md and internal/heddleengine/board-policy.md: do they state the rules (motif only for new planned building, arras only after a motif, at most four chained darn parts, light profile with the solid boundary exception) consistently with each other and with the checks' behavior? Check wording criteria and stencil wording."
  - "internal/loomcli (sharedbootstrap.go, raddlecontext.go, wiring.go and their tests) and internal/loomshed: do the edits stay inside the answer key's scope, and do the changed tests still assert what their names say, with no loosened expectations?"
  - "Tests and docs across the diff: do new tests cover the refusal paths and the boundary exception, and do the doc.go comment changes follow the repository's comment conventions?"
---

Seed focus for round 1, derived from the decision record's Change section and the post-Discussion decision on boundary-crossing arras parts.
