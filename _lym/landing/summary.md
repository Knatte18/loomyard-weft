# Give the keep-warm cap a test seam and have plan review check limits

The claude config refuses a keep-warm cap under 60 seconds, so a test of the built binary had to wait out 60-second caps.
A plan could also ask for a shorter value and pass plan review, so the conflict surfaced only at implementation.

- A test build of lym can now stamp a lower keep-warm floor through the linker, with `claudeengine.KeepWarmFloorStamp`.
  The broker smoke test stamps 5 seconds and waits out 5-second caps instead of 60-second ones.
- The plan-review rubric now reads each config value a card sets, in a hub's config or a test fixture, against the key's limits.

Closes #449

## Design decisions

- The floor is lowered only at link time.
  No config key, flag or environment value lowers it, so a configured cap in an unstamped build is still at least 60 seconds.
  A stamp that is not a positive Go duration panics.
- The rubric reads limits from the code that validates the key.
  For a key of lym's own config where that code is not in the repository, it reads the key's template comment instead,
  and only where the reviewer can read it.
- `PATTERN-daemon-wakeups.md` records how a test that needs a shorter cap gets one.

## To check by hand

- In `internal/creelcli/smoke_broker_test.go`, the 5-second cap also bounds the tented join
  in the loom-step and second-shuttle-run parts of `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`.
  Those parts now poll for the host runner's recorded result or listed strand for up to `smokePaneWindow`,
  so check that this wait is acceptable and long enough on a slow host.
- The `internal/creelcli` package ran 73.3s with this test, over its 60-second time budget.
  The run reported a budget notice, not a failure.
- On a hub whose repository lacks lym's code and has no config file carrying the template comment,
  plan review still cannot read the floor of `claude.keep_warm_cap`.

## Merge danger

**Door:** two-way
**Blast radius:** agents
