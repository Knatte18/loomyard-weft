```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions** (the record holds no plan and no `Added after Discussion` entries, so the goal points are the decisions):
- **G1.** Start the usage-limit wait from the API-error session signal when the transcript shows a usage limit. The stall is then held until the reset and re-sent once, as a held turn end's limit already is (`_lym/discussion/decision-record.md:5`).
- Lines 4, 6 and 8 of the goal state the problem and the ruling's background. They ask for no change of their own.

**Per change:**
- **C1** (`internal/shuttleengine/apierrorretry.go`): the `limitRead` field, the reset in `retryAPIError`, the early and late limit readings in `boundAPIErrorStall`, and the new `readStallLimit` and `takeAPIErrorLimit` → G1.
  - Handing the limit to `switchAccountAtLimit`, with its relaunch branch, is how a held turn end's limit is handled (`wait.go:370-380`). It falls under "as a held turn end's limit already is".
  - Reading the limit at `apiErrorRetryBackoff` rather than only at the 10-minute bound is what lets the wait start when the stall begins rather than ten minutes later. That is part of G1.
- **C2** (`accountrelaunch.go:166-167`, comment only) → forced by C1, since `switchAccountAtLimit` now also takes the watch's own stall.
- **C3** (`apierrorretry.go` file header, the `boundAPIErrorStall` doc comment, `doc.go:296-297`, `docs/overview.md:923-925`) → forced by C1. Each replaced "left standing" wording that C1 made stale.
- **C4** (`docs/research/README.md:54-55`, `docs/research/stall-watch-holes.md:15`) → forced by C1 and `PATTERN-research-preamble`. The change extends that study's cause 1 and keeps its status `acted-on`, so the preamble and the index entry must be updated in the same change.
- **C5** (`apierrorretry_test.go:159,163`: two rows renamed to add "no account switch") → forced by C1. The behaviour those rows pin now holds only without a switch.
- **C6** (`usagelimitwait_test.go`: the `signalOnly` engine and row fields, `retries` 0 for such a row, and the new row `AnAPIErrorStallOnTheLimitInARunWithNoReSendsIsWaitedOutAndReSentOnceAfterTheReset`) → G1, the test of the behaviour it adds.

**Per decision:**
- G1 is built by C1 and tested by C6. C2 to C5 are edits C1 forces.

**Findings:** none. Every change traces to G1 or is an edit G1's code forces. G1 is built: an API-error stall on the usage limit, in a run with no re-sends, reaches `beginUsageLimitWait` through `switchAccountAtLimit` (`apierrorretry.go:276-291`, `accountrelaunch.go:165-172`). `advanceUsageLimitWait` then re-sends it once at the reset (`usagelimitwait.go:196-214`).

Tool calls: none. Throwaway repositories created: none.
