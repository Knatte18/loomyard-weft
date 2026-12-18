# Bound how long a replaced binary holds every pass

`dobby-reexec-hold-bound` · Note · enhancement, dobby

Depends on: [`dobby-runs-in-process`](design-dobby-runs-in-process.md)

## Seen

With passes in the dobby's process, the binary check re-execs onto a changed lym binary only once no pass is in flight, and no pass starts until then.
A deploy follows every landing, so each landing holds every run's next pass until the longest pass in flight ends.

## Idea

Measure how long the hold stands after a deploy, from the dobby's log, over a day of landings.
If it costs runs real time, let passes start again once the hold has stood past a set time, and re-exec at the next moment with no pass in flight.
