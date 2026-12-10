```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I name the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **The bug fix: a held-turn notice is not mailed to the orch while an answerer works.**
   Pinned by `TestModule_AnswersAQuestionAtFull` (`internal/autonomyengine/answerer_test.go:102`, `:114-116`).
   - The orch read at `:114` existed before this diff. The diff adds `postHeldNotice` before the second tick, so the read now sees the notice's forward.
   - On the base code that forward reaches the orch, so the existing "want 0" assertion fails.
   - The escalate step pins the same behaviour again at `:140-142`.
2. **A notice batched on an answerer is not lost when the question is handed on: it reaches the orch as a run post.**
   Pinned by `TestModule_AnswersAQuestionAtFull` at `answerer_test.go:143-148`. `lineOpening(handedOn, runPostPrefix)` requires exactly one run post, and the check confirms it quotes the agent's last message.
   - Neither this step nor the timeout step at `:160-166` posts a held notice, but timeout and escalate share `handOnQuestion` (`answerer.go:440-448`), so the escalate case covers both.
   - Nothing pins the order "ahead of the question". That order is not critical.
3. **The batched notice survives from one tick to the next in the relay record (the `held` JSON field).**
   Pinned by the same escalate step. The notice is batched in one tick (`:139`) and handed on in a later tick (`:144`). The module keeps no in-memory state and reads the record from disk each time (`relay.go:79-85`), so the field is checked round-trip.
4. **A relayed answer does not mail the batched notice.**
   Pinned by `answerer_test.go:130-132`. The earlier read at `:114` took nothing under the fix, so this read would see a notice wrongly mailed during or after the relay.
   Today nothing mails a dropped `Held`, so this guards against a future relay path that mails it. It is a fair guard and not tautological.
5. **The `mailBatched` signature change keeps the release past the hour bound working.**
   Pinned by `TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer` (`module_quiet_test.go:81-82`). `forwardOf("[autonomy] run-post p: ")` requires exactly one run post once the bound has passed.
6. **Not critical and untested, so no finding:**
   - The retry-once behaviour when a hand-on's question dispatch fails (`answerer.go:444-447`). A break duplicates a line to the orch; it loses no data and corrupts no record.
   - `endWait` clearing `Held` on answerers after the agent's own post (`wait.go:79-87`). A break sends a stale notice to the orch.
   - The level gate where autonomy-route gives lym but answerer-start does not.
   - A notice that arrives in the same tick as its question.

**Test economy**
- The new cases are steps added to the existing broad test, not new narrow tests.
- `postHeldNotice` (`module_test.go:197-210`) replaces a duplicated literal in `module_quiet_test.go`.
- `lineOpening` (`module_test.go:199-213`) generalises `forwardOf` and keeps its exactly-one check, so no check is loosened.
- No assertion on static prose and no tautological expected value.

**Findings**

None.

**Tool calls**
- `sed -n 160,200p internal/autonomyengine/module_quiet_test.go`: looked for the release-past-bound step that exercises the refactored `mailBatched`, since my context held only the hunk at lines 69-80. It returned nothing because the file is shorter.
- `grep -n "tickAt|run-post|heldWait|Hour|func Test" internal/autonomyengine/module_quiet_test.go`: found that step (lines 81-82).

I created no throwaway repositories.
