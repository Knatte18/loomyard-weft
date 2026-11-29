# Dobby posts a refused beam.autonomy when it lists its runs

A refused (mistyped) `beam.autonomy` value reached the orch only when the dobby built one of its own stamped mails about the run.
The halt notices from `NotifyParentHalt` and `NotifyRunFromHalt` stamp `false` and drop the refusal.
So with `beam.run_watch` off, a run whose halts came only through those notices was stamped `false` and nobody was told why.

The dobby now reads the level of every run it lists, whether or not it sends a mail about that run, and posts a refusal to its orch.
The listing reads and the stamped mails share one `runAutonomyStamps`, so a refusal is still posted once per episode.

## Design decisions

- The read sits in the `Runs` seam of `hubDobbyDepsStarting`, so every caller of that seam checks the values, scheduling ticks and heartbeats included.
  Only runs that `battencli.DobbyRuns` returns are checked.
- A refusal post that fails is still retried on the run's next refused read, so it reaches an orch that starts later.
  Because that read now happens on each listing, a post that keeps failing logs one warning and then logs at debug level,
  until a post or a successful read of the run ends the failure episode (`failedPosts`).
- The post is synchronous inside the listing.

## To check by hand

- That a refusal post which keeps failing warns only once per failure episode and not on every scheduling tick,
  in `runAutonomyStamps.tellRefusal` (`internal/beamcli/dobbydeps.go`), reached from the `Runs` seam.
  No test in the diff asserts this.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
