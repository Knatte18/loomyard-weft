```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set (commits faba413ea and 32ab72dbc, plus the summary edit).

1. **LOW**. Changed text: commit faba413ea, which removes the `TestAwait` row `UsageLimitedTurnEndTheRunnerHoldsIsRunning`.
   - The commit has no `Loosened-Check:` trailer; `git log -2 --format='%h %B'` shows subject lines only.
   - The fixer's "Loosened checks" rule asks for one trailer per assertion removed from a test that existed before the change.
   - The exemption covers an assertion that moves to another test on the same behaviour. `UnendedUsageLimitWaitCountsToTheWindowsEndAndKeepsFixerRunningPastTheTimeout` already existed, and the review's F3 says it is the row that depends on the hold. The commit moved nothing there, so whether the exemption applies is arguable.
   - If it does not apply, a later commit adds the line. The measured cause is that the row passes unheld, because `TurnEndedAfter` never counts the StopFailure.

2. **LOW**. Changed text: the `usageLimitRecording` struct gains `limitedStop`, a second Stop line.
   - The sibling doc on `loadUsageLimitRecording` still says "It writes the transcript cut before its usage-limit entry under a temporary directory, for the Stop to name."
   - There are now two Stop lines, and `limitedStop` names the whole transcript. "The Stop" should read as the `turnEnd` Stop.

The rest agrees:
- The `summary.md` design bullet on `FailedHoldCountsAsNotHeld` matches the new row.
- Nothing under `docs`, `internal` or `_lym/landing` still names the deleted row.
- `case.yaml`'s `transcript_note` claim that no home path stays now holds, and a grep for `home-knatte` in the case directory finds nothing.
- `limitedPastTimeout` and the `wait` field still have users in the rows shown.

Tool calls:
- One Bash call: grepped `docs`, `internal` and `_lym/landing` for the row names and `limitedStop`, grepped the case directory for the home path, and read the two commit messages. My context lacked the cross-reference hits after the edits and the full commit bodies.

I created no throwaway repositories.
