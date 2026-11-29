# Test the Record-Seed Stuck recoveries through loom resume at tier 2

A run Stuck at Record-Seed names a way forward that ends in `lym loom resume`.
The existing tier-1 test, `TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion`, stops before that resume,
so nothing showed that the resume puts the run back on Discussion.

`TestRecordSeedStuck_ResumeRunsDiscussion` in `internal/loomcli/smoke_recordseedresume_test.go` is a `tier2` test.
It runs on a wired hub with a working reed config, a real tmux server and the providerless shuttle config.
It follows each way forward to its last verb:

- **Tapestry:** a run planted Stuck at Record-Seed is moved with `lym loom goto --to Discussion-Write`, then `lym loom resume`.
  The resume spawns the Go driver.
- **Re-seeded jacquard:** a `jacquard` run planted Stuck the same way has its seed replaced by a go-driven `tapestry` seed.
  The test then runs `lym loom goto --to Discussion-Write`, `lym loom start` and `lym loom resume`.

After the resume, each case waits until the status file shows Discussion-Write running.

The seed, Stuck-plant, status-read and verb-runner helpers move unchanged from
`internal/loomcli/jacquardrecord_integration_test.go` into `internal/loomcli/smoke_helpers_test.go`,
since files of both tiers now use them.
The verb timeout constant is renamed `lymVerbTimeout` to match.

## Design decisions

- The providerless config lets Discussion-Write start with no LLM.
  Its launch fails only when shuttle's startup window closes.
  The test writes a worktree-local `shuttle` layer with `startup_timeout_s: 600`,
  so the row stays running until the run's one-minute discussion deadline rather than for two seconds.
  The re-seeded case's resume then finds a running run and is a no-op success.
  It never meets the driver still settling a failed launch.
  The same helper writes the `shed` local layer that turns the tackler and the arbiter off, so the halt that follows spawns no agent.
- In the re-seeded case the test waits for Discussion-Write running after `lym loom start`, before the resume.
  Without that wait, the resume can land while the spawned driver holds the run lock but has not yet written `running`,
  and the resume then refuses with a retry.
- The tier-1 test stays.
  It pins the goto's move and the start's commit of the new seed at a tier every task gate runs.
  The new test pins only what needs a tmux server: the resume that runs Discussion.
- The way forward for a pair batten made is not covered.
  It re-runs the entry through `lym batten cancel --remove` and `lym batten run` from the prime,
  with no goto or resume to follow, and driving a full batten run is a larger fixture than this test.

## Merge danger

**Door:** two-way
**Blast radius:** tests
