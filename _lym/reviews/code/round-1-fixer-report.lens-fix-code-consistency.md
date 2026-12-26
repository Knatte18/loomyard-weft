```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

Sets left unchecked: none. I searched for the F1/F2/F6 wake wording, the F3 "answerer works" wording, the F5 old warning and the F7 old purpose.

1. **MEDIUM**: the new comments in `internal/fabricengine/config.go` on `PushNoticeAfterKey` (line 29) and `PushTiming.NoticeAfter` (line 86).
   - They say without exception that "A wake of the machine starts the time again".
   - The code this round changed does not restart the time while a refused push stands, or once the period has had two thresholds of awake time (`pushsummary.go`, `wakeHolds`).
   - `template.yaml:8` states both exceptions, so the two descriptions of the same value disagree.

2. **LOW**: the new comment on `PushSummaryDeps.Threshold` (`internal/dobbyengine/pushsummary.go:35-36`).
   - "A wake of the machine starts that time again, but holds back no standing refused push" names the F1 exception and leaves out the F2 bound of two thresholds.
   - The comment on `pushSummary`, `doc.go` and `template.yaml` all state that bound.

3. **LOW**: `internal/relayengine/mailbox.go:281` was left unchanged by F3.
   - It says a held-turn notice is batched for an agent "within its wait, or whose question an answerer works on".
   - The notice is now also batched while the question is still being handed on. `wait.go` and `relayengine/doc.go` were updated to say so.

4. **LOW**: `docs/overview.md:3174` is the unchanged twin of the edited sentence in `relayengine/doc.go`.
   - It still says only "While an answerer works on a run agent's question, each held-turn notice of the agent goes to the batched report too."
   - It omits the case where the question is still being handed on after a failed dispatch. The next sentence says the notice never goes to the orch, which stays true.

Tool calls:
- Three `git grep` calls with a `':!_lym'` exclusion all failed on the pathspec syntax and read nothing.
- One combined `git grep` over tracked files, because my context did not show the sibling descriptions outside the files already read.

I created no throwaway repositories.
