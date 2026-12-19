# Bound a replaced binary's hold of every pass at four minutes

Once the dobby sees its lym binary replaced on disk, it starts no pass until it re-executes onto the new binary,
for a fixed bound at most.
`reexecHoldBound` in `internal/dobbyengine/reexechold.go` drops from five minutes to four.
A hold that stands past four minutes now ends at four, up to a minute sooner than before.
Holds that end sooner on their own are untouched.

## Why four minutes

The five-minute bound rested on one morning's landing times.
For this change, the prime dobby's log was read from 2026-12-16 19:52Z to 2026-12-19 11:36Z,
and each re-exec onto a changed binary was paired with the landings on `main` since the re-exec before it.

The hold exists only since the dobby began to run its passes in its own process,
first re-executed onto on 2026-12-18 at 20:17:58Z.
Before that, the re-exec did not wait for passes and no hold stood,
so the 75 re-execs up to then bound no hold.
The choice rests on the 23 re-execs under the hold, each timed from the latest landing before it:

| Time from landing to re-exec | Re-execs |
|---|---|
| up to 3 minutes 27 seconds | 17 |
| over 3 minutes 27 seconds and under 5 minutes 21 seconds | 0 |
| 5 minutes 21 seconds to 10 minutes 14 seconds | 6 |

The median is 2 minutes 14 seconds.

A hold is shorter than the time from landing to re-exec.
The deploy comes first (26 seconds on the one deploy whose binary timestamp could be read),
and the hold then starts at the first tick that has read the binary replaced on two reads in a row,
up to two probe intervals later (`notice_probe_s`, 30 seconds by default).
So each short hold stood about 3 minutes at most.
The shortest of the six long ones stood roughly 4 to 5 minutes,
so it may end before four minutes and not be cut at all.
A five-minute bound would have taken at most about 15 seconds off the five that ended within 5 minutes 39 seconds.

The log lines for a hold's start and end show two holds, both under the five-minute bound.
One started on 2026-12-19 at 11:34:40Z and ended after 1 minute 2 seconds,
on a tick that did not read the binary replaced.
A fresh one started at 11:35:46Z, and the re-exec followed 29 seconds later.

## Design decisions

- The choice rests on re-exec times, each an upper limit on its hold,
  because the log lines for a hold's start and end had stood only minutes when the log was read.

## To check by hand

- The figures in the message of commit `f5b6f279e` pool re-execs from before the hold existed with those under it;
  check the four-minute choice against the split under "Why four minutes".
- Over the next day of landings, read the dobby log's `passes start again: the hold for the re-exec stood` lines.
  Each one is a hold the bound cut; a hold that a short pass explains would mean the bound is too tight.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
