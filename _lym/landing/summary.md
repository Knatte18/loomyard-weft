# Give the keep-warm cap a test seam below its 60-second floor

`claude.keep_warm_cap` refuses any value under 60 seconds, and the cap had no other way down.
A test of a built `lym` that waits out the cap therefore waited out whole minutes:
`TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` waits out the cap five times and took about 310 seconds.
A plan that set the cap to a few seconds also passed Plan-Review, so the conflict showed only when the test ran.

## What changes

- `internal/shuttleengine/claudeengine` takes its keep-warm floor from a linker-stamped variable when a build sets one,
  and from the 60-second constant otherwise.
  The exported constant `KeepWarmFloorStamp` names the symbol to stamp with `-ldflags=-X <symbol>=<duration>`.
  The floor check and its error message use the resolved floor;
  a stamped value that is not a positive Go duration panics, since only a broken test build stamps one.
- The broker smoke test in `internal/creelcli` builds `lym` with a 5-second floor through `lymbin.BuildWithLDFlags` and sets a 5-second cap,
  so its five cap waits drop from 60 seconds each to 5 seconds each.
  The window that bounds one tented call becomes three caps plus 30 seconds for the tent's own start.
- The Plan-Review rubric gains a check: a card's config values are read against the code that validates each key,
  and a value that validation refuses is a finding naming the key, the value and the refusing check.
- The `claudeengine` package doc and the keep-warm section of `pattern/PATTERN-daemon-wakeups.md` state the floor and the one way below it.

## Design decisions

- The seam is a linker stamp rather than a config key, flag or environment variable.
  Each of those would let any session or hub lower the floor;
  the stamp exists only in a binary a test builds, and no shipped build stamps it.
  The cost is one extra `go build` of `./cmd/lym` per test binary, since a stamped build never reuses a prebuilt binary.
- No unit test pins the stamped floor on its own.
  The smoke test reaches it end to end: without the stamp, the built binary refuses its 5-second cap and the test fails.
  The existing floor rows in `prepare_test.go` still pin the 60-second floor of an unstamped build.
- The test's timing figures above are its configured caps; the run time after the change has not been measured here.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
