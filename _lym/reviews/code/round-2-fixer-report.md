---
dispositions:
  - id: N1
    disposition: fixed
  - id: N2
    disposition: fixed
---

## Changes

- N1: commit `3877e77e1` is an empty commit, with no code change and no history rewrite.
  Its message carries two `Loosened-Check` trailers, one for `TestPromptEngineRule` with the `handWrittenForwarder` exemption
  and one for `TestLaunchSpecLiterals_AreListed` with the `skippedPlaces` exemption.
  Each states as its cause that `shuttleSpecOf` in `internal/loomcli/brokerrun.go` copies a spec its caller produced, field by field, and builds none.
  Git accepted the empty commit with `--allow-empty`, so no doc touch was needed.
- N2: commit `b3f758f43` changes `brokeredRuns` in `internal/strandbroker/handlerfacts.go`.
  A `runnerLive` error is logged at Warn with the run id and the error, and the run is left out of the list, as a `ReadRunResult` error is.
  The doc comment of `brokeredRuns` names the case.
  No test was added: `internal/strandbroker` holds no stand-in for a failing `runproc.List`.
  `go vet ./internal/strandbroker`, `lym loom lint-comments` and `lym gate test ./internal/strandbroker` all passed.
  Red-check: not run, since no test was added or changed.

N3 is a `decision`-class finding held by the parent and is left out of this report.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW: a run left out because its runner records cannot be listed is invisible to the duplicate-start rule, so a duplicate start on its target is admitted.
  Disposition: fixed as proposed.
  The review's `fix` asks for exactly this, the failure needs `runproc.List` to fail for one owner and is logged, and the old behaviour failed every verb for every caller.

## Disputed

None.

## Deferred

None.

## Rulings

None.
