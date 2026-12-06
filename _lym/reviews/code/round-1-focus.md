---
round: 1
focus:
  - "internal/hubreconcile/decide.go and walk.go, beamdefaults.go, accountletters.go: does each extracted decision keep the behaviour of the code it replaced in the walk, including failure paths (failed worktree commit, skipped steps leaving the stamp stale, carries)?"
  - "Dropped tier1 walks in ensure_integration_test.go, ensure_crossmodule_integration_test.go and accountletters_integration_test.go: does each behaviour the removed tests pinned still have a test at some tier, per the record's 'Keep every behaviour the old tests pinned covered'? Name any behaviour left uncovered."
  - "decide_test.go, snapshot_test.go, reinterpret_test.go, stamp_test.go, beamdefaults_test.go: do the new tests check behaviour against literal expected values rather than recomputing them with the code under test, and do they avoid duplicating one another or the remaining tier1 flows?"
  - "Loosened checks: any assertion, tolerance or limit removed or widened in a test that exists at the base (e.g. in carry_test.go, stamp_test.go, ensure tests, export_test.go), checked against Loosened-Check trailers and tests that still hold the behaviour."
  - "Change description (_lym/landing/summary.md) and docs/research edits: are the before and after tier timings given from two runs each, do they show a sign the command reached the changed tests, and does the description name no tooling in repository documents?"
  - "Merge danger in the change description: is the door and blast radius call consistent with a diff that only touches one package's code and tests plus research docs?"
---

Round 1 focus: the rewrite moves I/O-free decisions out of the walk, so the main risks are a behaviour change in the
extraction and coverage lost when tier1 walks were dropped.
