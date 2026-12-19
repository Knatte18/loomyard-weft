# farmlive tests: wait on file and log events instead of fixed sleeps

`internal/farmlive` is among the costliest test packages.
Its tests' fixed waits and the state waits of the `farmkit` helpers they use now wake on file and log events.
One fixed sleep stays on their path: `farmkit.RestartListener` retries a bind every 50 milliseconds,
because no event reports that the kernel has released an address.

- `farmlive`'s `waitUntil` takes the directory the awaited change lands in and checks its condition on each file event there.
- `farmkit`'s `WaitState` and its wait for a listener's first bind read the state record each time it is replaced.
  While the record's directory is missing, they watch that directory's parent.
- The peer service tests wait for logged link rounds in place of a fixed six-second sleep.
  `lymnet/peerservice` gains one debug log line for this, written each time it weighs pushing its release over a link.
  It is the only change outside test code and test helpers.

The event waits also check once a second, so a dropped file event does not hang a test.
Where no directory can be watched, both helpers still poll every five milliseconds.
`farmkit` is a shared test helper, so the change to its waits reaches tests outside `farmlive` too.

## Figures

From `lym gate report` for `internal/farmlive`:

| | `sleep_seconds` before | `sleep_seconds` after | CPU seconds before | CPU seconds after |
|---|---|---|---|---|
| Tier 1 | not recorded | 0 | not recorded | 83.1 |
| Tier 2 | 37 | 0 | 98.5 | 88.6 |

The before figures are the recorded tier 2 baseline, and the after figures are the latest measurements.
The two CPU figures for tier 2 come from different machines, so their difference shows no CPU saving.
The tier 2 "after" figures were measured before the last two changes to the waits:
the parent-directory watch in `farmkit` and the extra link round the peer service tests wait for.
The tier 1 figures were measured after both.

## To check by hand

- `lymnet/testkit/farmkit/farmkit.go`, `awaitState` and `stateWatch`:
  confirm that a listener's first bind wait does not poll while the farm directory is missing but its parent exists.
  It should watch the parent directory, then the farm directory once it appears.
  With the parent missing too, it still reads the record every five milliseconds.

## Merge danger

**Door:** two-way
**Blast radius:** tests
