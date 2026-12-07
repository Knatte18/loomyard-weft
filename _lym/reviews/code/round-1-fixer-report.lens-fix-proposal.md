```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out.

**1. MEDIUM: F8, the slug was dropped with nothing in its place**
- **Changed text:** `docs/research/README.md:455` and `docs/research/speed/test-speed-remeasure-2026-12-07/report.md`, the `outcome:` key.
- **Summary:** the outcome item now names neither a commit nor a slug, so the proposal's "or drop it" option breaks the index's own convention.
- **Evidence:** `docs/research/README.md:28` reads "`outcome`: what was done because of the study, each item with its landing commit or slug". Neighbouring entries carry both, for example line 45, "(`eba83180a`, `severe-halt-post-stall-chase`; …)". The slug was therefore the repository's convention, not a stray tooling name. Either keep it or cite the commits (`3021dd2ab` to `69860393c`).

**2. MEDIUM: F4/F6, the narrowed comment claims more than the code does**
- **Changed text:** `internal/gatecli/heavytree_test.go`, "The first of the farm server tests in a binary still compiles the farm server under that weight." The twin sentence is in `_lym/landing/summary.md`: "The first of those farm server tests in a binary still compiles the farm server under that one unit."
- **Summary:** a light test compiles the farm server only if it is the binary's first caller of `lymbin.BuildFarm`.
- **Evidence:** `newFarmRig` (`farmrun_integration_linux_test.go:166-167`) holds `farmTreeUnits` and then calls `lymbin.BuildFarm`. When a farm rig gets there first, no light test compiles anything. The review proposed "may compile".

**3. LOW: F9, the same claim is still in a doc comment**
- **Changed text:** the header of `internal/gatecli/farmrun_integration_linux_test.go` was reworded.
- **Summary:** the doc comment of `TestFarmWorktreeFlowsOnOneLiveFarm` still sets that farm apart by "build and test the prime's Go code", which F9 rejected because the lease flows do that too.
- **Evidence:** "TestFarmWorktreeFlowsOnOneLiveFarm runs, in turn, the flows that build and test the prime's Go code on one live farm".

F2, F3, F5 and F7 as proposed: no findings.

Tool calls:
- `grep -niE outcome docs/research/README.md`: read the index's outcome convention, which my context did not hold.
