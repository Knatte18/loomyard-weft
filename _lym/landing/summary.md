# Read a failed fixer poll again before ending the fixer

`gatefixer.Await` polls a cold fixer once a second.
Any failed read during a poll made it return an error at once:
a reply stat that failed with anything but not-exist, an events file read or parse, or a reed status read.
Every caller takes that error as the fixer's death.
`rowWrap.wait` stops the strand and marks the record dead with reason `died`.
`rowStore.budget` then counts that record as a spent attempt,
so one transient read failure killed a healthy fixer and used up one of the visit's fixer attempts.

## What changes

- `Await` reads a failed poll again on the next tick, logging a warning with the failure count.
  It returns the failure only once `pollFailureLimit` (5) polls in a row failed;
  a successful poll resets the count.
- A failing poll ignores the wait's deadline.
  Otherwise a wait that returned running mid-failure would restart the count on the caller's next wait,
  and a read that never recovers would never end the fixer.
  A persistent failure therefore costs at most four extra seconds before it ends the fixer as before.
- The fix sits in `Await` itself, so every caller gets it:
  the row-gate wrap, the verify fixers of the implementers, and the detached gate fixer.
- The errors `Await` returns before it polls, an unparsable spawn time and an unknown engine, are unchanged: they cannot recover on a retry.

## Tests

`TestAwait` gains two rows that fail the reed status read for the first polls:
four failures leave the fixer running with nothing stopped,
and five failures return the error.
The first row fails before the fix, where the first failure was returned.

## Merge danger

**Door:** two-way
**Blast radius:** gatefixer
