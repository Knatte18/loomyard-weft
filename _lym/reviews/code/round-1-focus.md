---
round: 1
focus:
  - "internal/gatecli/green.go recordPass and ranAllTargets: with several invocations per module, does a whole entry get written only when every invocation in that module really ran and passed (first-project failure, skipped or re-run invocations)? Are the entry's run logs, args and write count right when the loop visits each invocation?"
  - "internal/gatecli/green.go subtract and carriesOverInert: check the carriedWhole skip across whole, inert and package-part paths and nested modules, and whether judging RanAllTargets over run.invocations (order-sensitive slices.Equal) behaves correctly for explicit targets, args and partial invocations."
  - "Callers that receive the planned invocations (planning, execution, shared_build, farm dispatch, report merging, timeouts, counters): does any of them still assume one invocation per module for a whole run? Check the docs/dotnet-hub.md claim that a run over several projects stays on the calling machine against the code."
  - "internal/gatecli/tiers.go scopeInvocations: is the rule that a word starting with '-' keeps all_targets unsplit correct for the option forms dotnet accepts, and which scope kinds and presets have oneTargetPerInvocation and so change behaviour?"
  - "Comments, doc.go, gatecore/green.go and docs/dotnet-hub.md: do they all describe the same split and whole-record rule the code implements? Does each changed or added test case still check what its name says, including the unsplit and failure cases?"
---

Seeded from the decision record's goal and the single commit c53ac4d30 over 81f3798b9.
The record fixes no decision between splitting the whole run and refusing several projects; the diff splits it.
