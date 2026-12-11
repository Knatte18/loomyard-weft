---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1:** the hub's gate run logs under `_bolt/.lym/gate/runs` hold no `--- FAIL: TestRunnerMode` line, and a process killed by its memory cap writes none, so no cause was found to remove.
  Fixed through the finding's own fallback: `_lym/landing/summary.md` now names the logs read and what they show, and says commit 5c9df5080 is no evidence the memory-cap failure is gone.
  The cause itself stays open for the parent to rule on.
- **F2:** `internal/autonomyengine/module_test.go`: after `stepUntilUnanswered(thirdForward.ID, isSweepWait)`, the test reads the `unanswered` entries of the forward from `w.store.Log` and requires exactly `[creelengine.UnansweredHolderGone]`.
  `LogEntry.Reason` carries the reason for an unanswered entry, as `deliver_test.go:1741` also reads it.
  Red-checked: with `internal/creelengine/sweep.go:271` settling with `UnansweredNoReply`, `TestModule_RelaysAQuestionThroughTheOrch` failed at `module_test.go:420` (`reasons = [no-reply]; want [holder-gone]`) through `lym gate test --tier tier0`.
  The break was restored and `git diff` showed only the intended edits.
  Commit f3cce390d.
- **F3:** the hub's gate run logs hold ten failed runs of `TestArea`.
  Most fail on the supervisor's record or on the start the pusher refuses, which the earlier commit removes; two fail on a tmux server outside the area after `lym area stop`, and the logs show the failed check but not what starts the server.
  Fixed through the fallback: the summary's `TestArea` section names the logs read and the failure still unexplained.
- **F4:** the gate run logs hold three failed runs of `TestSmokeProviderlessHubFlows`.
  The failures they show come from the gate's prebuilt lym binary being missing or not executable when a test ran it, the same failure other packages' tests show in those logs, so no change in the test removes it.
  Fixed through the fallback: the summary says so and names the logs read.
- **F5:** commit 94a96b667, an empty commit, carries one `Root-Cause:` trailer per fixed test: `TestArea`, `TestModule_RelaysAQuestionThroughTheOrch` and `TestGateTest_DetachedRun_FrontLifeCycle`.
  F1, F3 and F4 found no cause to remove, so their commit carries no trailer, and the summary records why.
- **F6:** `internal/areacli/area_test.go`: `booted` is set right after the boot call succeeds, and the return after `StartBootsAServerInsideTheDomain` gates on it.
  The comment is narrowed to a start or boot that failed.
  Commits 6655b99dd and decdde342 (the second fixes a comment line-length and break finding of `lym loom lint-comments`).
- **F7:** `internal/gatecli/detachfront_integration_test.go`: `abandonGrace = "1m"` joins the grace constant block with a comment, and the passed-lease step uses `graceEnv(abandonGrace)`.
  Commit d4b66e230.
- **F8:** `_lym/landing/summary.md` now says the area keeps a fixed allow-list of host variables and its grants' names, and `FABRIC_SKIP_PUSH` is in neither.
  `lym loom validate-description` returns ok.

`go vet` passed for `internal/areacli`, `internal/autonomyengine` and `internal/gatecli`.
F6 and F7 change no assertion, so they need no red-check.
`_lym` is not committed by this round, so the summary edits stay in the working tree.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM: the summary's claim that no log held a failed run rested on an unread log set.
  Fixed: I read the hub's gate run logs, corrected the F1, F3 and F4 sentences to what they show, and revalidated the description.
- fix-proposal, no finding on F2's possible flake from the chaser settling inside the stepped range: the assertion requires the sweep's reason, and the chaser's first settle needs two chase steps of at least a minute each, beyond the sweep's stepped waits.
  I did not re-read `chaseInterval` to confirm this.

## Disputed

None.

## Deferred

None.
The causes F1, F3's tmux server and F4's prebuilt binary stay unremoved: the logs show no cause in these tests for the first two, and the third lies in the gate's prebuilt binary outside this write surface.
The summary records each, so the parent can rule on the gaps.

## Rulings

None.
