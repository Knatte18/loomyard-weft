# Weigh host load in run placement and trim farm caches while runs go on

Two faults kept a whole-tree tier run on a heavily loaded machine instead of a farm with free slots.
The local estimate came from wall times recorded when the machine was quiet,
so it said 323 s for a run that took over 17 minutes.
The farm's estimate carried a 204 s wait, because its caches were 19 MB over their 8192 MB bound,
and that held every new run until the active runs ended.

## Placement scales this machine's run times by its overrun

`gateslot.ChooseMachine` now scales this machine's expected run time by the machine's overrun.
The same factor scales the run times its local queue simulates for holders and waiters.
The overrun is the median ratio of wall time to unscaled expected run time over this machine's latest 5 weighed runs.
Only runs that reached a verdict, started within the last hour, and had a weighing that expected a local run time count.
An overrun of 1 or less scales nothing, so a quiet machine weighs as before.

`ChoiceRecord` gains `local_overrun`, the factor a weighing applied.
A later weighing divides the recorded `local_run_seconds` by it before taking the ratio.
Without that, the ratio to an already scaled estimate would fall back to 1 under steady load.
The gate trace logs the factor beside `local_run_s`.

## The farm trims its caches live, from a low mark

When a grant finds the caches past 80 % of their bound, the farm server's scheduler (`lymnet/farmserve`) starts a live trim on its own goroutine.
Grants continue while it runs.
A live trim removes only items a running run survives losing:

- the server log;
- Go build cache files, a new `itemBuildFile` kind, which a build that misses them rebuilds;
- prebuilt binaries, which a run that uses one still holds.

It removes only items no run used since an hour before the oldest current grant.
The hour is there because Go's build cache marks a use only on a file over an hour old.
It checks a build cache file's modification time again just before removing it.
Dependencies, tree stores and kept builds are never live-trimmed, since a grant may already have told its run that the farm holds them.

A live trim that brings the caches back under their bound lifts the hold without waiting for the active runs to end.
If it cannot get them under the bound, the hold and the full trim at idle work as before.
The full trim also waits for any running live trim to finish.
The hold's text now says new runs wait for a live trim or for the active runs to end.

## Design decisions

- The load signal is the recorded overrun, not the OS load average.
  It measures the slowdown that matters, works the same on every platform, and keeps `ChooseMachine` a pure function of the records.
  The cost is lag: a machine that just became loaded shows it only once a weighed run started in the last hour has finished.
- At most one live trim starts per change of the runs that hold slots, meaning a grant or a release.
  Without that limit, caches stuck past the mark would start a new cache walk after every weighing.
- The 80 % low mark and the trim target of three quarters of the bound are constants, not config keys.

## Not run

The changed tests in `internal/gateslot` and `lymnet/farmserve` were compiled and vetted but not run before this description was written.
Nobody has watched a live trim on a real farm under load.

## Merge danger

**Door:** two-way
**Blast radius:** farm
