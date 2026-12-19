# Card 19 — redundancy-reports

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `2-landingcore-finalize-steps`
- `3-landingcore-queue-choices`
- `4-landingcore-gate-fixer-choices`
- `5-landingcore-owner-preverify`
- `6-landingcore-prreview-choices`
- `7-landingcore-guard-premerge-align`
- `8-landingshed-rig-flow`
- `9-fabriccore-fold`
- `10-fabriccore-destroy-ownership`
- `11-fabriccore-host-git-rules`
- `12-fabriccore-engine-misc-rules`
- `13-fabriccore-anchor-remove-rules`
- `14-fabriccli-rig-flows`
- `15-pairteardown-rules`
- `16-pairteardown-rig-flow`
- `17-gitrepo-rules`
- `18-gitrepo-rig-flows`

**Intent:**
Run D9's redundancy report once per package, after the D2 and D3 rows and the D6 flows exist (cards 2 to 18) and before the cut cards.

Run these one after another, never two at once, each into a file of its own:

- `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/landingshed -out .scratch/test-redundancy-test-cut-landing-fabric-landingshed.md`
- `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/fabriccore -out .scratch/test-redundancy-test-cut-landing-fabric-fabriccore.md`
- `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/fabricengine -out .scratch/test-redundancy-test-cut-landing-fabric-fabricengine.md`
- `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/fabriccli -out .scratch/test-redundancy-test-cut-landing-fabric-fabriccli.md`
- `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/pairteardown -out .scratch/test-redundancy-test-cut-landing-fabric-pairteardown.md`,
  with `tier2` because `teardown_integration_test.go` holds tier2 tests; no other of the six packages does.
- `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/gitrepo -out .scratch/test-redundancy-test-cut-landing-fabric-gitrepo.md`

A run that fails, on memory, the machine-wide redundancy lock or a build failure, runs once more alone.
A package whose run fails again is named in `## Redundancy runs` with the failure and no line, and its cut card deletes no test of it by the report: every candidate it would have judged stays.
The files are not committed, and `docs/benchmarks/test-redundancy.md` is not edited (D9).
Add a `## Redundancy runs` section to `docs/benchmarks/test-cut-landing-fabric.md` quoting each run's `redundancy: <pkg> (<n> tests)` stderr line as it printed it, and each package's candidate list;
the cut cards read the saved files.
This card changes no code and adds no test.

**ImpactSummary:** One record file gains the six runs' lines and candidate lists; no code or test changes.

**Commit:** 19: Record the redundancy runs of the six packages
