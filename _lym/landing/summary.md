# gatefixer: retry a failed fixer poll instead of killing the fixer

`gatefixer.Await` returned at once on any error from its poll of the fixer's state:
a reply stat failing with anything but not-exist,
an events file read or parse failing in `TurnEndedAfter`,
or a failed `reed` status read in `StrandLive`.
`rowWrap.wait` treats any error from `Await` as the fixer's death:
it stops the strand and marks the record `dead` with reason `died`.
So one transient read failure killed a healthy cold fixer,
the gate reported that the fixer ended without a reply,
and `rowStore.budget` counted the dead record as one of the visit's spent fixer attempts.

Now a failed poll is logged as a warning and read again on the next tick.
`Await` returns the error only once `pollFailureLimit` (5) polls in a row have failed;
any successful poll resets the count.

## Design decisions

- A run of failing polls ignores the wait's deadline.
  Returning `StatusRunning` mid-failure would let the caller start a new `Await` with the count reset to zero,
  so a read that never recovers would never end the fixer.
  The cost is that `Await` may run past `wait` by up to four poll ticks.
  The doc comments of `Fixer.Await`, `gatefixer.Await`, `FixPlanAwait` and `FixVerifyAwait` now say it blocks "for about wait" rather than "up to wait".
- The bound counts consecutive failures, not total ones,
  so scattered glitches across a long wait never add up to a kill.
- `rowWrap.wait` and `rowStore.budget` are unchanged:
  an error that survives the bound still kills the fixer and spends an attempt, as before.

## Tests

`TestAwait` gains table rows driving the `reed` status read through a fake that fails on chosen reads:
four failures in a row keep the fixer running,
five return an error,
and a successful poll between two runs of four resets the count.
Each row also checks that no strand was stopped.

## To check by hand

- Confirm that no caller of `Await` depends on it returning strictly within `wait`;
  a run of failing polls can now extend a wait by up to four seconds.
  The callers outside `gatefixer` are `websterengine.awaitFixerStrand`, which calls `gatefixer.Await` directly,
  and `weaverengine` and `gatecli`'s detached fixer, which call `Fixer.Await`.

## Merge danger

Every fixer wait runs through `gatefixer.Await`:
the plan and verify fixers in `websterengine`, the fixer wait in `weaverengine`, and the detached fixer in `gatecli`.

**Door:** two-way
**Blast radius:** fixers
