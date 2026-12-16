---
round: 1
focus:
  - "internal/gatecli/targetpath.go rerootTarget: does the root-versus-run-dir rule hold for `./...`, `...`, a bare package word, `../x`, and a path that exists in both places? Is the `/...` and `./` handling right on Windows separators and for a target equal to the run dir (rel `.`)?"
  - "internal/gatecli/run.go, changereach.go and only.go: is every path where explicit targets reach a tier (listed plan, targetsReach importers, markedScope, `--card`/`--base` forms, the refusal 'no listed tier takes the targets') rerooted once and consistently, or does one path still see the raw targets or reroot twice?"
  - "withRerootedTargets mutates run.invocations[i] in place on a plan slice: does it alias state shared with other callers or a cached plan, and does the stderr line fire only when targets changed, with correct tier and dir names?"
  - "Root cause: the Goal says it was not established whether the typed path or lym's handling was wrong. Does the diff settle that with a reproduction over a tier with `dir`, and does the fix match what the failing `services/api/services/api` call needed? The decision record has empty Scope, Decisions and Acceptance sections, so check the diff's scope against the Goal alone."
  - "Tests: does TestGateTest_UnsetDirFollowsTheAnchor's new case really fail without the fix (including the untracked-file trick for the green record), and do TestTargetsIn and the markedScope test check what their names say? Look at test economy and tier placement."
  - "Docs and wording: do doc.go, stepsdoc.go, the `-C` flag text and the research README and area-trial lines agree with the behaviour (for example 'names nothing', `-C` as typed, absolute paths as typed), and do they follow the repo's comment and wording conventions?"
---

Round 1 focus is set from the committed diff against `fc9930212de25c1f98d82873b1e99c8bfd3fdd07`. The decision record holds only a Goal.
