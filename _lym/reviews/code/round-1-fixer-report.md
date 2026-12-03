---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code round 1

## Changes

### F1: one-second floor on the test waits (`c669a0088`, wording follow-up `09710e5e2`)

The premise holds: `pattern/PATTERN-daemon-wakeups.md` lists all three waits and bans a sub-second configured value.

- `internal/farmlisten/drain.go`: `TestWait` returns a positive value below one second as one second (`drainWaitFloor`), after a Warn naming `TestWaitEnv`, the value and the floor.
  `drainWhen` floors a positive `DrainWait` at one second, and keeps the file-event floor at one second whatever `DrainWait` holds.
- `internal/farmlisten/run.go` and `internal/farmlisten/doc.go`: the `DrainWait` comment and the Drain section follow.
- `cmd/lymfarm/main.go`: a positive `-test-backoff` below one second is raised to one second, with a line on standard error.
- `internal/gatecli/farmrun_integration_linux_test.go`: `farmTestWait` is `"1s"`, and its comment is reworded.
- `internal/gatecli/doc.go`: removed the branch's two sentences on the pair's test wait.
  The gate failed on `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (1037 lines against a ratchet of 1035) before this removal.
  `internal/farmlisten/doc.go` now says the pair's wait takes the replacement.
- `_lym/landing/summary.md`: the floor is described, and the After rows, median and surrounding sentences are replaced.
  `lym loom validate-description` passes.

The unverified fact in the `fix` key, read after the change:
`lym gate test --tier 1 ./internal/farmlisten ./internal/gatecli` passed (1194 passed, 1 skipped).
The gain against the production waits is not established.
Three runs of `lym gate test --host local --tier 1 --no-carry ./internal/gatecli -- -count=1` at `c669a0088` took 64.8 s, 72.1 s and 99.1 s.
Their median is 72.1 s against 98.7 s before, but they ran at a lower load, and the change description says the medians do not isolate the saving.

These three runs are a second set of after runs, made because the review's `fix` asked for them.
The decision record's added entry grants one set of three on the finished branch, plus at most one rerun.
`09710e5e2` changes only comments after the measured commit.

Gate: `lym gate test ./internal/farmlisten ./internal/gatecli ./cmd/lym ./cmd/lymfarm` passed on the content of `09710e5e2`.
`cmd/lymfarm` has no test; `go vet ./cmd/lymfarm` ran on the first commit's content.

Red-check: no test was added and no assertion changed, so none was run.
`farmTestWait` is an input of the flows.

## Self-check

- fix-code-correctness: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW (the summary's sentence tying the after runs' times to a lower load): fixed.
- fix-consistency, LOW (floor wording covered zero and negative values): fixed.
- fix-consistency, LOW (the package docs lost the pair's test wait): fixed in `internal/farmlisten/doc.go`.
- fix-consistency, LOW (the summary stated a gain the measurements do not show): fixed.

## Disputed

## Deferred

## Rulings
