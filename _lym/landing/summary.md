# landingshed: probe failed tests first when bisecting a landing chain

A batch bisection no longer runs the whole gate on a prefix where the chain's failed Go tests fail again.
This shortens the time the parent lock is held on a deterministic test failure.

On 2026-12-03 eleven runs queued at Finalize at once.
One of them held the lock from 19:51 to 20:12 (UTC+1) on a single failure:
its batch gate failed at 20:01 on `TestTierTags_OneTierPerTestFile` in `cmd/lym`,
because `internal/gatecli/farmdotnet_integration_linux_test.go` named two tiers after the merge with main.
The same-head rerun already ran only the failed tests.
The ten minutes after it came from the bisection, which gated the leader's prefix with the whole gate and reached the same failure.
The times come from the landing log of that incident, which the pull request does not hold.

## What changes

- **Bisection probes first.**
  `bisectBatch` runs the chain's failed tests alone on each prefix before that prefix's whole gate.
  When one of those tests fails again, the prefix fails at once with the probe's result and reason, and its whole gate does not run.
  The saving is confined to prefixes that fail: a prefix that passes the probe, such as one before the culprit, still runs its whole gate.
  A probe that passes, times out, fails to build, or names none of the probed tests leaves the whole gate to run.
  The chain's own gate in `leadBatch` passes no probe and still runs whole.
  A failure with no probe gates every bisected prefix whole: a test that is not Go, or a package that failed outside any test.
- **No whole-verify fallback on a test failure.**
  `rerunTestFailure` used to run the whole verify again when the failed tests could not be named.
  A failure whose tests cannot run alone, such as a test that is not Go, now takes no rerun and is judged on its first log.
  The verified-tree entry drop that fallback needed (`dropPass`) is removed with it.
- **Shared helper.**
  `failedTestsRun` renders the failed-tests call for both the rerun and the probe.
  A package that failed outside any test is not probed, since running it whole is no run of a named test.
- **Test seam.**
  `Finalize.batchVerify` replaces the verify the batch gate runs, so tests drive `gateChainCommit` without spawning a shell.
- `doc.go`, `pattern/PATTERN-landing.md` and `pattern/PATTERN-gate-slot.md` state the new behaviour.

## Design decisions

- A probe repeats a failure only when a judged failure report names at least one probed test.
  A build failure or an unreadable log counts as no repeat, so a prefix is never failed on a probe that did not reproduce the original failure.
- Running the repository-wide tier check before Finalize takes the lock is a setting outside this diff:
  `lints: [tiers]` on `gates.darn-write` and `gates.code-burler-fix`, set in the deployment's own configuration.
  `internal/gateslot/template.yaml` is unchanged, because `tierlint` fails any changed Go test function that does not open with `tiergate.Require`,
  so a template default would fail those gates in every deployment that does not use `tiergate`.
  The whole-repo guards in `cmd/lym` keep their `//lym:only` markers, since widening them would add a `cmd/lym` test-binary build and the slow guards to every run of those gates.

## To check by hand

- `bisectBatch` has no test that drives its loop with a probe: a test covers how `gateChainCommit` acts on a probe, but none covers the probe's flow through the bisection itself.
- Confirm that `lints: [tiers]` is set on `gates.darn-write` and `gates.code-burler-fix` where this change deploys; the diff does not set it, and without it a test file naming two tiers is still first met under the lock.
- No landing queue was run against a repeat failure, so the saving is not measured.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
