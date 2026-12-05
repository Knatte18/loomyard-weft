## Goal

```markdown
## Seen (board tidy 20261205T162940Z)

`TestUpdate/ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` (tier2, `internal/farmserve`) failed in the landing gate of `farm-rootmode-uidmap-refused` (`b2c5896f0`), and the landing went through on a rerun.

## Seen (board tidy 20261205T175408Z)

`TestRunnerMode/TheResultCarriesWhatTheAttemptFound/ACPUWatchdogQuit` (`internal/farmserve`) failed in the landing gate of `slack-action-lines-only` (`8a28b6c4b`), and passed on a second run of the same head.

## Idea

Find what each case races with and make it hold, or say why it cannot.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No test seam: both flakes are races in the tests themselves

Decision: No red-first test is added. TestUpdate's case raced a probed port that another process could take before farmkit.StartListener bound it; farmkit.StartOnAddressFrom now draws a new address on EADDRINUSE (caa0e882a). TestRunnerMode's ACPUWatchdogQuit case let a loaded farm deny its single-threaded load the 90% sample; a testdata Go spinner now keeps every GOMAXPROCS thread busy (559ba6702).

Rationale: Both tests pass on the merge base as a flake does, so the red-first gate cannot see them fail there on demand; there is no production defect to pin.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
