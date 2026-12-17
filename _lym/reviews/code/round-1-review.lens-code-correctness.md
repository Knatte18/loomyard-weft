```yaml
lens: code-correctness
outcome: reported
```

Task: run each function, branch and error path the diff adds or changes on concrete inputs, for the code-correctness lens.

**List: function or branch, case run, result**

`activity.go`
1. `newestTurnEnd`, events file unreadable: returns `nil, false, nil`. Correct.
2. `newestTurnEnd`, prompt offset negative or past the end: clamped, the own part is empty, no API error is found, and it falls through to the earlier part. Correct.
3. `newestTurnEnd`, `STOP` before the offset and `StopFailure` after it: returns an `EventStop` whose raw line carries `transcript_path`, own true. Claude's `TurnEndActivity` unmarshals it. Correct.
4. `newestAPIErrorTurnEnd`, API error then `Stop`: false. `Stop` then API error: true. No signals or no parser: false. Correct.
5. `newestAPIErrorTurnEnd`, API error then a turn start with no turn end yet: still true. This matches the stated contract ("newest turn end") and the reading a later turn already got from the transcript. Correct.
6. `readRunActivity`, transcript unreadable: `APIError` true, text from the signal. Transcript text present: that text wins. Both empty: empty text. Correct.

`retryAPIError`, signal switch
7. API error, turn start, turn end: pending is cleared and `stallResentAt` is zeroed at the turn end. Correct.
8. Re-send, turn start, a long working turn, then a new API error: **wrong, finding 1**.
9. Session start, or a relaunch through `reseedAfterRelaunch`: `stallResentAt` is zeroed. Correct.
10. `limited` read before the transcript holds the limit entry: **wrong, finding 3**.
11. Pause covering a pending stall: returns before the bound and acts on the first uncovered tick. Correct.
12. Model rejected with zero retries: ends before the bound. Correct.

`boundAPIErrorStall`
13. Elapsed just under 10 minutes: nothing. Exactly 10 minutes: sends. Correct.
14. Send succeeds, no turn starts, 10 more minutes pass: ends `OutcomeAPIError`. Correct.
15. Send succeeds, the re-sent turn ends on an API error at once: ends. Correct.
16. Send fails once, then succeeds: one delivered send. Correct.
17. Send fails on every tick: **wrong, finding 2**.
18. Every output file on disk (`outcome` is `OutcomeDone`): **wrong, finding 4**.
19. `limited` true: left standing, as documented. Correct.
20. New `Wait` after a delivered re-send: **finding 5**.
21. Error text empty: `endOnAPIError` falls back to `apiErrorUnknownText`. Correct.

**Findings**

1. **MEDIUM, design**, `internal/shuttleengine/apierrorretry.go:130` and `:200`
   - Summary: a session the re-send revived is ended at its next API error, however long it worked in between.
   - Case: the re-send lands, a turn starts and runs for an hour, then a new passing server error ends it. A turn start clears `pending` but keeps `stallResentAt`, so `readAt.Before(stallResentAt)` is false and the run ends on the next tick, with no bound and no re-send.
   - The same happens when a dobby or operator line starts the turn after the re-send. The answer key ends a session only "when the session stays stalled"; this one recovered.
   - Fix: treat an API error as the same stall only when it comes within a bound of the re-send, or clear `stallResentAt` once the started turn has run past it.
   - Evidence: `apierrorretry.go:130-134`, `:200-203`.

2. **MEDIUM, design**, `internal/shuttleengine/apierrorretry.go:191`
   - Summary: a stall whose re-send never delivers has no bound.
   - Case: the input box holds an unsent draft, so each send returns `ErrSessionBusy`. `stallResentAt` stays zero, so the end branch is unreachable and the stall stands until the run's deadline. That is the case the answer key asks to bound.
   - Fix: end the run once the stall has stood a further bound with the send still failing.
   - Evidence: `apierrorretry.go:187-199`; `send.go` `busyReading` and `withBoxQuote` hold a send on a draft.

3. **MEDIUM, design**, `internal/shuttleengine/apierrorretry.go:129`
   - Summary: `limited` is read once, as the hook line is parsed, though the transcript entry it depends on can land later.
   - Case: the `rate_limit` line is read before the transcript holds its entry. `TurnEndUsageLimited` answers false and is never asked again, so a usage-limited session is re-sent at ten minutes. If the second reading also comes too early, the run ends. Both contradict the rule that a usage-limit stall is left standing.
   - I did not reproduce the race; the code itself states it.
   - Fix: keep the turn end's raw line and ask `usageLimited` when the bound is about to act.
   - Evidence: `apierrorretry.go:129`, `:184`; `waitshadow.go:47-48` ("A transcript marker can land after the tick that folded its signal."); `activity.go:236`; `claudeengine/activity.go:201-224`.

4. **MEDIUM, design**, `internal/shuttleengine/apierrorretry.go:155`
   - Summary: with zero retries, a run whose output files all exist is held ten minutes and then told to carry on, instead of ending done.
   - Case: an ungated agent writes its outputs and its closing turn dies on an API error. `outcome` is already `OutcomeDone`, but the zero-retries branch returns before the `outcome == OutcomeDone` check. `boundAPIErrorStall` waits, types the line, and may wait ten more minutes.
   - This contradicts `spec.go:128` ("Re-sends apply only while an output file is missing.") and the `retryAPIError` comment at `apierrorretry.go:75`.
   - Fix: end at once on `OutcomeDone`, at least for an ungated run. A gated run in rework can hold files from an earlier arrival, so decide that case explicitly.
   - Evidence: `apierrorretry.go:151-160`, `:181-199`.

5. **LOW, design**, `internal/shuttleengine/wait.go:324`
   - Summary: the one re-send is not kept across a reattach, so each new `Wait` re-sends again.
   - Case: the line was delivered and started no turn, then the driver is replaced. The new `Wait` re-reads the API error with `readAt` set to now and `stallResentAt` zero. The stall gets another ten minutes, a second line and ten more minutes, against "re-sent once". Waits replaced more often than the bound never end it.
   - Fix: persist the re-send time in the run's record, as the login watch does.
   - Evidence: `wait.go:324`; `apierrorretry.go:127`, `:187`; `loginrestart.go:121-127`.

**Tool calls**
- `runnotice.go` `apiErrorNoticeDue`: how the dobby's revival meets the bound; my earlier grep had missed the method's body.
- `send.go` idle wait, `tentingCheckEvery` and part of `loadturn.go`: whether a send can fail on every tick; my context lacked `busyReading`.

No throwaway repository was created.
