# Scale local run estimates by host load and trim farm caches live

## What changes

A loaded local machine kept winning placement against a farm that held new runs for a few minutes.
Two faults caused it, and both are fixed here.

### Local run time follows the host's load

`ChooseMachine` in `internal/gateslot` took the local run time from runs on a quiet machine.
It now scales this machine's run times by an overrun, the load it carries now:

- The overrun is the median ratio of wall time to unscaled expected run time over the machine's latest 5 runs to a verdict.
- Only runs started within an hour before the weighing, whose weighing expected a local run time, count.
- An overrun of 1 or less scales nothing.
- It scales the run's own local run time and every run time the local queue simulates for its wait.
- A run's recorded local run time already carries its weighing's overrun.
  The ratio therefore divides it back out by the recorded `local_overrun`, or a steady load would sink the ratio to 1.
- The overrun is stored as `local_overrun` in the choice record (omitted when 0) and appears in the placement trace.
  Records written before this change read as no overrun.

`median` is split out of `medianWall`, and `countsTowardRunTime` is shared by the run history and the overrun.

### The farm trims while runs keep starting

The farm scheduler (`lymnet/farmserve`) used to hold every new grant once the caches passed their bound,
and trimmed only after no run held slots.
A farm over its bound by a few MB then stalled behind its active runs.

- A grant that finds the caches past 80 % of the bound, or the root's free space under its floor,
  starts a live trim beside the running runs, at most one per change of the holders.
  A free-space shortfall starting a live trim is new behaviour.
- A live trim removes only items a running run survives losing:
  the log, and Go build cache files and prebuilt binaries no run used since an hour before the oldest grant.
  A build that misses a cache file builds it again, and Go marks a use of such a file only once it is an hour old.
  Each build cache item now carries a kind so the trim can tell them apart.
- It stops at three quarters of the bound, or when no such item is left.
- Over the bound, grants are still held, but the hold lifts as soon as a live trim brings the caches under it,
  not only once no run holds slots.
  The hold for low free space and the refusal behave as before, as does the full trim after the last run ends.
- The hold text in the queue report changed:
  it now ends "new runs wait for a trim to lift it, a live one beside the runs or a full one once the active runs end".
  The `QueueReport.Hold` comment in `farmwire` says when each kind of hold ends.
- `rootGauge.pressure` now returns a `rootPressure` (hold reason and past-the-mark flag), and `rootGauge` gains `trimLive`.

## To check by hand

- A live trim on a real farm under load was not run: confirm it never removes a file a running build reads,
  and that a farm over its bound resumes granting once the trim finishes.
- The one-hour window and the 5-run median for the overrun are untuned guesses.
  Check them against a loaded machine's placement trace.

## Merge danger

**Door:** two-way
**Blast radius:** placement
