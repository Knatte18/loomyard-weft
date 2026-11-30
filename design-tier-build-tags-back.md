# Bring back per-tier test binaries through build tags

`tier-build-tags-back` · Note · enhancement, gate, testkit

Depends on: [`gate-cpu-study`](design-gate-cpu-study.md)

## Seen

Commit `6c5727df0` (2026-11-01) made each package build one test binary holding every tier's tests, the tier chosen at run time through `internal/testkit/tiergate` and `LYM_TEST_TIER`.
It was made for OSL-1046, where Cortex XDR holds each new binary about 10 s.
The operator does not develop LoomYard on OSL-1046, so that reason is gone (operator, 2026-11-30).

A `Darn-Write` verify pass went from about 2 to about 7 minutes between W44 and W45 (`docs/research/darn-slowdown-study.md`), right after that commit, and the study could not split the jump.
Possible causes in the commit: tier1 `TestMain` files are untagged and run in every tier, tier0 included;
each binary links every tier's tests and helpers;
the hub's `gate.yaml` dropped `-tags` and the per-tag `go vet` calls by hand after landing.
`gate-cpu-study` checks this lead and reports found, ruled out or not decidable.

## Idea

If the study finds the commit is a cause, go back to tier build tags: a `tierN` tag on each test file, one binary per tier, `TestMain` per tier, and the gate's tier commands with `-tags`.
The change is mechanical over every test file, so a script makes it, and the guards, `impactset.FileTier`, `tmuxkit`, `cmd/testtiming` and the plan check follow.
If the study finds only the shared `TestMain` costs time, the smaller fix is to keep tier1 setup out of tier0 runs and leave the single binary.
