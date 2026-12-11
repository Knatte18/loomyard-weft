---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: the proposed assertion reads g.stderr, which holds no started line, since the gate helper writes both streams to stdout (internal/clihelp/exec.go:222); the assertion reads g.stdout
  - id: F3
    disposition: fixed-differently
    reason: the proposed phrase "before any tier ran" is false on a Go hub, since a tier run that ends in a refusal prints no started line even when some of its commands ran (internal/gatecli/run.go:791); both docs say "before any tier run reported its outcome"
---

## Changes

- **F2**, fixed differently: `TestGateTest_UnsetDirFollowsTheAnchor` asserts that its first gate call prints one started line for each of `tier0`, `tier2` and `tier6`, in order, and its doc comment says so.
  The review proposed reading `g.stderr`; the test failed there with an empty list while the code was intact, so it reads `g.stdout`.
  The run labels and the tier6 started line, named as unverified in the review, are confirmed by the passing run.
- **F2 red check**: with `request.goNotices = cfg.GoExtras()` removed from `internal/gatecli/run.go`,
  `TestGateTest_UnsetDirFollowsTheAnchor` ran at tier 1 and failed with `started lines name the runs []`.
  The line is restored and `git diff` was empty afterwards.
- **F3**, fixed differently: the docs of `LiveDeps.Run`, `LiveRun.Refused` and `LiveRunReport.Refused` (`internal/hardenshed/live.go`) define a refusal as a call that halted with an ok-false envelope and printed no started line.
  The two `Refused` field docs carried the same stale claim as the one the review named.
  `hardenLiveRun`'s doc says what that means on a hub of another language.
  Comment changes only; `lym loom lint-comments` and `go vet` on `internal/hardenshed` and `internal/loomcli` pass.

Commits: `c34da801e` (F2), `26031c24a` and `0e4cd9adb` (F3).

## Self-check

- fix-proposal, MEDIUM, "such a call halted before any tier ran" is false on a Go hub: fixed as proposed, narrowed in `internal/hardenshed/live.go` and `internal/loomcli/hardenwiring.go`.
- fix-code-correctness: no findings. Its unraised note is the same defect as the fix-proposal finding.
- fix-code-consistency: no findings.

## Disputed

## Deferred

## Rulings
