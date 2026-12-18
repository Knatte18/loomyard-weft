```yaml
lens: code-correctness
outcome: reported
```

The code-correctness lens is done. It found no defect that would restart a working agent by mistake. It has three findings: two LOW and one NIT.

**Cases run:**
- `beamcli` `LineUndelivered` (`dobbyagents.go:44-61`):
  - Runner build failure, `PromptTaken` error and `SessionIdle` error each return the error unchanged. Correct.
  - When the line reads taken, it returns `Taken` without probing the pane. Correct.
  - When the line is untaken, a held probe returns `Idle:false` and a ready probe returns `Idle:true`. Correct.
- `shuttleengine` `PromptTaken` (`startprompt.go:68-95`):
  - `toldErr`, a guid with no run record, an `engineFor` failure and an events file that does not read each return an error. Correct.
  - An empty `PromptLine` and an engine that parses no session signals both read as taken. Correct, as the doc states.
  - `PromptOffset` 0 (no skills) scans the whole file and matches only the prompt's own instruction. Correct.
  - `PromptOffset` equal to the file length gives an empty slice, which reads untaken. Correct.
  - `PromptOffset` past the file's end returns an error. Correct.
- `sendsignals.go` refactor (`promptTurnMatch`, `turnStartMatchedIn`): it behaves the same as before for `promptTurnStartedSince` and `turnStartMatchedSince`. Correct.
- `concludeTriageAgent`, the new `!written` branch before the deadline: an unreadable report has `written` true and is skipped. Only a missing report reaches the restart. Correct.
- `restartUndeliveredTriageAgent` (`triageagent.go:225-259`):
  - A nil seam returns. Correct.
  - A reading error is logged once per episode and changes nothing. Correct.
  - `Taken` clears the strand and resets the count to zero. Correct.
  - A held reading clears the strand and keeps the count. Correct.
  - The first idle reading sets the start of the grace period. In the test it starts at minute 2, because the agent starts after the conclude step in minute 1's tick. The restart then comes at minute 4, when `now-since` equals 2m, which is not less than `triageLineGrace`. This matches the test. Correct.
  - If `endTriageAgent`'s update fails, the next tick reads again, still past the grace period, and restarts. Correct.
  - The `Ended` branch: only `endTriageAgent` sets `Ended` (grep found no other writer). Nothing waits on triage runs, so no usage-limit wait gets recorded and the deadline does not move. Because the deadline does not move, a record ended at its deadline never comes back before it. The claim in the comment holds.
- `finishUndeliveredRestart` (`triageagent.go:263-278`):
  - If the `UpdateState` write fails, the record stays ended and the next tick finishes it. Correct.
  - If the write succeeds but `Remove` fails, the owed flag stays set and the standing record holds the line. The next tick retries. Correct.
  - On success, the same tick's `postTriage` sees no record and hands the line on again. Correct.
- The new subtest in `TriageAgentTest`: the minute-by-minute steps match the code. The test still checks what its name says.

**Findings:**

1. **LOW, design.** `internal/dobbyengine/triageagent.go:243` together with `internal/beamcli/dobbyagents.go:56-60`. If the prompt was pasted but its submit was dropped, the line stays in the input box as a draft. The agent is never restarted and stands until its deadline.
   - Evidence: `readiness.go:163-165` reads a box holding a draft as "the input box holds a draft", not ready. `session.go:408` then returns `Idle:false`, so `!reading.Idle` resets the grace period on every tick.
   - This is a dropped line that the "idle with the line undelivered" check does not cover.
2. **LOW, design.** `internal/dobbyengine/triageagent.go:271-277`. `finishUndeliveredRestart` logs a failed write on the `triageAgentFailures` episode, but a later success never calls `stepFailed(&amp;d.triageAgentFailures, …, nil)`. The episode stays failed after a retry succeeds. Until another step clears it, later failures on that episode go unlogged and no recovery line is written.
   - Evidence: `intake.go:160-166` shows that only a nil error clears an episode. `settleTriageAgent` (`triageagent.go:340`) and `postTriageHandOn` (`:495`) both clear it on success.
3. **NIT, design.** `internal/dobbyengine/triageagent.go:246-251`. Once the restart cap is reached, the line "…stands until its deadline" is logged every time a reading goes from held back to idle. A pane that keeps switching between the two writes the same line again and again.
   - Evidence: `!reading.Idle` clears `triageUndeliveredStrand` (`:243-244`), so the branch at `:246` runs again.

**Tool calls:**
- One call read `stepFailed` (`intake.go`), the pane-fallback tail of `SessionIdle` (`session.go:409-425`) and the relaunch offset reseed (`accountrelaunch.go:125-136`). My context lacked how a nil error clears an episode, and the pane-fallback idle and draft fields.

I created no throwaway repository.
