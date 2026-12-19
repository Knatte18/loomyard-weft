# Bound a replaced binary's hold of every pass at four minutes

Once the dobby sees its lym binary replaced on disk, it starts no pass until it re-executes onto the new binary, for a fixed bound at most.
`reexecHoldBound` in `internal/dobbyengine/reexechold.go` drops that bound from five minutes to four.
Each hold that runs into the bound now lets every run's next pass go a minute sooner.
Holds that end on their own are untouched.

## Why four minutes

The prime dobby's log was read from its first line, 2026-12-16 19:52Z, to 2026-12-19 11:36Z.
Each re-exec onto a changed binary was paired with the landings on `main` since the re-exec before it.
That gave 98 re-execs with a landing before them, across three days of landings.
The time from the last such landing to the re-exec bounds each hold from above,
since the binary is replaced shortly after a landing (26 seconds on the one deploy whose binary timestamp could be read).

| Time from landing to re-exec | Re-execs |
|---|---|
| up to 3 minutes | 72 |
| 3 minutes to 3 minutes 47 seconds | 3 |
| 3 minutes 47 seconds to 4 minutes 48 seconds | 0 |
| 4 minutes 48 seconds to 13 minutes 46 seconds | 22 |
| 62 minutes, on 2026-12-18 at 10:45Z, after 9 landings over two hours | 1 |

The median is 81 seconds.
The holds fall into two groups with a gap between them:
short ones that end within 3 minutes 47 seconds of a landing, about 3 minutes 20 seconds of hold,
and long ones, behind a long pass in flight, that stand from 4 minutes 48 seconds, about 4 minutes 20 seconds of hold.
Nine of the long ones fall between 4 minutes 48 seconds and 5 minutes 48 seconds,
so a five-minute bound took at most about 20 seconds off them.
A four-minute bound lies inside the gap.
It leaves every short hold alone and ends every long one a minute sooner than five minutes did.

Since the hold's own log lines were added, the log shows one deploy in quick succession after another:
a hold that ended after 1 minute 2 seconds when the next deploy replaced the binary again,
then a fresh hold that stood 29 seconds until the re-exec.
Both are within the short group.

## Design decisions

- The measurement covers every day the log holds instead of a full day of the hold's own log lines, which have stood for one hour.
  The re-exec lines bound each hold as the new lines do, and three days of them already outweigh the one morning the five-minute bound rested on.
- The 62-minute re-exec is left out of the choice: no pass runs that long, so the dobby was most likely down or asleep then.

## To check by hand

- Over the next day of landings, read the dobby log's `passes start again: the hold for the re-exec stood` lines.
  Each one is a hold the bound cut; a hold that a short pass explains would mean the bound is too tight.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
