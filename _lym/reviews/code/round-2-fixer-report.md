---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Proposed change not made: splitting the five slow tests into parallel tests on their own hub copies. Evidence: in a tier2 run the slowest test took 12.0 s while the package took 22.9 s (load 22), so the package time follows the machine's load and total work, not its slowest test; a split adds hub copies and lym builds, i.e. more work. The measurement part is done: two runs per tier on the final commit are in the Measurements table, and reedcli tier2 reads 7.8 s at load 19 and 7.8 s at load 18, under the 15 s bar. The 19.6 s reading and my own 22.9 s reading came at load above 20, where the same code swings by a factor of three."
  - id: F2
    disposition: fixed
---

## Changes

### F2 — commit 274855aa9

- `internal/reedengine/ensuresession_integration_test.go`:
  `TestEnsureSession_BootedTrueOnColdSessionFalseOnWarm` now builds a second cold engine, captures the log, adds a strand and asserts the attribution line and `session=<name>`.
  It resets the capture, adds again and asserts the line is absent.
  Imports `render` and `logcapture` added.
  The file header and the test's doc comment name the check.
- `internal/reedengine/strandplan_test.go`: the three doc-comment lines that said the helper alone was pinned are deleted.
- Red-check: with `strand.go` passing `booted && false` to `logColdAddAttribution`, `lym gate test --tier 2 ./internal/reedengine -- -run TestEnsureSession_BootedTrueOnColdSessionFalseOnWarm` ran and failed at `ensuresession_integration_test.go:155` ("want the attribution line").
  `strand.go` was restored and `git diff` showed it unchanged before the commit.
  The warm-add assertion was not red-checked.
- The review's unverified points hold: the scrub probe variable leaves the second cold boot unaffected, and the assertion fails once `strand.go:591` passes false.

### F1 — no commit

- `_lym/landing/summary.md`: the Measurements table's After column holds two runs per tier on the final commit, each with its load; the sentence that the figures predate the review round and the stale lighter-load sentence are dropped; the Design decisions entry now says the wiring is pinned by the serial tier2 cold-boot test.
  `lym loom validate-description` returned ok.
- The summary sits under `_lym`, so it is not committed by this round.
- No test file of the five named was changed.

Runs behind the table (`lym gate test --wait --no-carry --host local --tier N ./internal/<pkg> -- -count=1 -v`):

| Package | Tier | Run 1 | Run 2 |
|---|---|---|---|
| reedengine | 0 | 0.448 s (load 21.4) | 0.604 s (load 21.4) |
| reedcli | 0 | 2.724 s (load 21.4) | 0.678 s (load 21.0) |
| reedengine | 1 | 0.322 s (load 21.0) | 0.303 s (load 21.0) |
| reedcli | 1 | 5.736 s (load 19.8) | 6.531 s (load 17.5) |
| reedengine | 2 | 11.744 s (load 16.9) | 8.372 s (load 20.0) |
| reedcli | 2 | 7.812 s (load 18.9) | 7.830 s (load 18.3) |

Two further reedcli tier2 runs earlier in the round read 22.9 s at load 22 and an unrecorded package time at load 20; the load stayed above 20 for both.
The two runs in the table are the final commit's, so they are the ones the table carries.

## Disputed

None.

## Deferred

None.
The reedcli tier2 figure swings between 7.8 s and 22.9 s with load alone, so the 15 s bar is met when the machine is below load 20 and missed above it.
The parent decides whether that bar needs a load-independent form.

## Rulings

None.

## Self-check

Four forks ran; each returned a report.

- fix-code-correctness: no findings.
- fix-consistency, LOW: the test file header no longer points at `strandplan_test.go`. Disposition: disputed (premise false) — the header names the tier0 pin and no sentence became stale; a pointer to a named sibling would break the self-contained rule.
- fix-proposal: no findings (F2 as proposed holds; naming drift of the test is noted, not a defect).
- fix-affected-set: no findings.
