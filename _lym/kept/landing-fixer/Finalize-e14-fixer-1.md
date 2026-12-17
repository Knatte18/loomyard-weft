verdict: fixed

## Parent changes

## Fixes

- `510bd5f26` fixes both failing tests of `internal/cleanupcli`. The cleanup verb's temp segment swept the user's real temp root, shared by every test binary on the machine, and failed on `/tmp/lym-1000/r24hl`. That directory was left by a run of `TestAnOwnUserRunnerTakesRunsOverThePeerLink` and holds a tree owned by uid 100000, which the sweep cannot remove. The verb now takes its temp sweep as a parameter: the command passes the user's root, and the tests pass a sweep that finds nothing. The package passes at tier 2 with the leftover still in place. The leftover itself was not removed, so a real `lym cleanup --apply` on this machine still reports the temp segment as failed until it is.
