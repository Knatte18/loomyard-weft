---
round: 1
focus:
  - "internal/runprofile/template.yaml, profile evaluation, against darn.report_dir: the profile sets no_change but not report_dir or dossier, and internal/darnengine/spec.go has the writer commit a report when report_dir is set. Settle what an evaluation run does on a hub whose darn.yaml sets report_dir, and what any other instruction the evaluation writer gets would have it commit."
  - "internal/loomshed/nochangecheck.go and taskChangedPaths in internal/loomcli/darnwiring.go: settle what the changed-path set holds across the cases of taskMergeBase (merge record present or absent, parent merged by Drift-Verify or earlier rows, a standalone run with no parent branch), whether a path the run did not change can halt it, and whether the halt's way forward and the error's 'transient' way forward work in each case."
  - "contracts/recipes/darn-recipe.yaml, row No-Change-Check: settle whether a run with darn.no_change on can reach PR-Review or Finalize with a repository change the check never saw (commits by later rows such as Finalize's fixer, a resume or goto entering past the row, the setting read from a layer the run itself can write), and whether the row comment's claim that it sees every commit before the landing rows holds."
  - "Scope: search for text and lists that enumerate the darn rows, darn's settings, or what guards the evaluation profile (shipped briefs and stencils, lym config and loom help, docs, internal/darnengine/doc.go, internal/runprofile/doc.go) and settle whether any was missed or now states something false."
  - "Tests: in internal/reportengine/timing_test.go the darnRowPhases list swapped a legacyFrictionReflectRow entry for NameNoChangeCheck; settle whether it still checks what it says. Settle also whether any test covers the path from the evaluation profile's value to the No-Change-Check gate and the real taskChangedPaths reader, as opposed to stubbed ones."
---

Seed for round 1, from a first read of the single commit in the range. No verdict is implied by any entry.
