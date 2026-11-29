# loomcli: test the Record-Seed Stuck recoveries through loom resume

The existing recovery test for a run Stuck at `Record-Seed` stops before `lym loom resume` in both its rows:
`Tapestry` once the run is moved onto `Discussion-Write`,
and `ReseededJacquard` after a `lym loom start` that refuses at reed Up and has committed the re-seed.
This adds `TestRecordSeedStuck_ResumeRunsDiscussion`, a tier-2 test in `internal/loomcli` that follows the way forward
through the resume against a real tmux server and the providerless shuttle config, with no LLM.
No production code changes.

It has two rows:

- `Tapestry`: `lym loom goto --to Discussion-Write`, then `lym loom resume`, which spawns a Go driver.
- `ReseededJacquard`: a jacquard run re-seeded as tapestry, then `goto`, `lym loom start` and `lym loom resume`.

Each row asserts the resume's success message, and that the status file shows `Discussion-Write` running.

## Design notes

- In `ReseededJacquard`, `start` has already put a driver to work, so the resume is a no-op success
  ("the run is already running").
  The test waits for `Discussion-Write` to be running before it resumes, so the resume does not race the driver's startup.
- The test writes local config layers that raise shuttle's `startup_timeout_s`, which keeps `Discussion-Write` in flight
  while the status is read, and that turn the tackler and the arbiter off, so the halt that follows spawns no agent.
- The re-seed is done by removing the seed file and writing a go-driven tapestry seed directly,
  not by running `lym shed seed`.
- The way forward for a pair batten made has no `goto` or `resume` step, and this test does not cover it.
- `runLymVerb`, `seedGoRun` and `plantStuckAtRecordSeed` move from `jacquardrecord_integration_test.go`
  to `smoke_helpers_test.go`, so both test files can use them; the verb timeout constant is now `lymVerbTimeout`.
- `waitForCurrentProducer`'s failure message no longer says the test kills the driver on that row,
  since the new test does not.

## To check by hand

- In `TestRecordSeedStuck_ResumeRunsDiscussion` (`internal/loomcli/smoke_recordseedresume_test.go`),
  the `ReseededJacquard` row has the run running at `Discussion-Write` before the resume,
  from the driver `lym loom start` spawned.
  The final wait therefore passes on status written before the resume and does not show that the resume did anything.
  The resume's own check in that row is its exit code and the "the run is already running" message:
  confirm that this is enough.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
