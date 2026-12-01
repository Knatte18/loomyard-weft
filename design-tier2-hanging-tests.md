# Fix tier2 tests that hang to the timeout

`tier2-hanging-tests` · Task · bug, loom, batten, creel, testkit · draft

## Seen (2026-12-01)

Gate run records of 2026-11-30 and 2026-12-01 (`_bolt/.lym/gate/runs/`) hold tier2 calls whose package ran to the 1200 s test timeout,
while the same package's median was seconds:

| Package | Tier | Median | Max |
| --- | --- | --- | --- |
| `internal/loomcli` | 2 | 84 s | 1200 s |
| `internal/battencli` | 2 | 18 s | 1200 s |
| `internal/creelcli` | 2 | 5 s | 1200 s |
| `internal/beamcli` | 2 | 6 s | 1200 s |

A test that runs to the timeout hangs; it is not slow.
Such a call holds a gate slot for 20 minutes and fails the gate.

## Change

Find, from the gate run records and their logs, which tests ran to the timeout in each package, and why.
Fix each hang so the test ends or fails on its own within its package's normal time.
A test that waits on something it cannot get fails at once with the cause, instead of waiting for the timeout.
