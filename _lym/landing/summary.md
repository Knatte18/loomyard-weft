# Rerun locally the memory-cap, Python and DNS tests a farm run skipped

A tier run that passes on a farm peer already reruns on the local machine the tests that skipped there for a missing program or host capability.
The local rerun covers only those tests, narrowed to their packages and selected by name.
The tests are picked by the skip reason each one prints, read by `missingToolSkip` and `missingCapabilitySkip` in `internal/gatecli/counters.go`.
A call that ran on this machine reruns nothing.

That pattern missed three reasons that a farm peer gives and this machine does not:

- `this host has no systemd user manager that caps a scope's memory`, from the memory-cap tests in `internal/proc`, `internal/reedengine` and `internal/gatecli`;
- `this machine has no uv-managed CPython ...`, from `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`;
- `localhost. does not resolve on this machine`, from `TestRun/TheDefaultDialNeverConnectsToAnUnpinnedLoopbackPort` in `lymnet/farmserve`.

In the newest passing finalize call on Septim, `1797452787313008557-815929`, 20 tests went to the local rerun.
19 more tests skipped on Septim, passed on Neve, and ran nowhere before the landing.
Each of the 19 gives one of the three reasons above.
`missingCapabilitySkip` now matches those three phrases, so the existing rerun picks those tests up.

## Design decisions

- The study `docs/research/finalize-webster-gate-time.md` says nothing runs the skipped tests before a landing.
  The run logs show otherwise: the local rerun has existed since `201c69ff8` and ran 20 of them in that call.
  This change closes the remaining gap and does not build a second mechanism.
  The study's preamble and index entry now say so; the rest of the report is unchanged.
- The pattern names each reason phrase, not a broader one such as `on this machine`.
  A broad phrase would also catch skips that happen on every machine, such as `no registered account on this machine holds an unexpired OAuth access token`.
  Those tests would then be rerun locally for nothing, and their pass would not be recorded as green.
  The table test in `counters_test.go` holds that reason as a row that must not match.
- `pytest is not installed for python3` stays unmatched: Neve skips that test too.
- A test that skips again on this machine stays a skip of this machine, as before.
  So a host that lacks a systemd user manager keeps those passes off the green record, as it already does for Landlock.

## Cost

The added work is per finalize call placed on a farm peer that lacks these capabilities.
The local rerun gains the 19 top-level tests in four packages.
Two of those packages, `internal/proc` and `internal/reedengine`, were not in the rerun before, so it builds, vets and runs two more test binaries.
`internal/gatecli` and `lymnet/farmserve` were already in it.
`TestRun` in `lymnet/farmserve` is a table test, so selecting it by name reruns all its rows.
`lym gate report` gives that call 45,030 passed and 163 skipped across its two tiers.
The report folds the rerun's counts into the farm record, so the rerun cannot be read apart from it there.
After this change, a farm call like it moves up to 19 more tests from skipped to passed in the report.
A call that ran on this machine is unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
