```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals that the fixer carried out.

Proposals I challenged with no case found: F1(2) (level read error), F1(3) (child not found), F5, F6, F7, F8, F12 and F13. For F8, any status write already clears `RespawnCap`, so matching on `Modified` adds no wrong key. F10 and F11 were fixed differently, so they are outside this lens.

Findings:

1. **MEDIUM: F3, `sendOrch` and `chaseStall` in `internal/dobbyengine/severe.go`.** A missing orch strand loses the only chase under `true`.
   - `sendOrch` returns true on `ErrNoOrchStrand`, so `ChasedAt` is set.
   - Only `AutonomyFull` posts afterwards (`if level != AutonomyFull ...`). Under `true`, a strand that is absent just on the chase tick, for example during an orch restart, means the stall is never chased or posted, even once the strand returns.
   - Before the fix, the chase was retried until it landed.
   - The one new row, `WithNoOrchStrandTheStallIsStillPostedUnderFull`, covers `full` only. Counting the chase as sent is justified only where a post follows.

2. **MEDIUM: F1(5), `liftStall` and `holdSevere`.** A stall that was chased and then covered is silenced for good, for any kind of pause.
   - `pause.Covered` is every pause entry, not only the orch's hold, and the batten-paused branch holds stalls too.
   - Case under `full`: a `settle: orch` halt is chased; a machine-driven pause (not the orch's) covers the run and is later lifted while the same halt key stands. `HeldAt` stays set, so no severe post ever follows.
   - `role-autonomy.md` tells the orch to leave such a halt open because "lym posts it as severe one interval after its chase". Its "A hold ends the chase" speaks of a hold, not of every pause.
   - The row `AHoldAfterTheChaseGetsNoSeverePostEvenOnceLifted` pins this as intended. If the review's expectation stands, the role text and the summary should say that any pause ends the post.

3. **LOW: F9, `warnSlackReach`.** The latch clears while the cause still stands.
   - `autonomous` collects only runs that are batten-running. A paused, blocked or awaiting autonomous run is not read, and `levelUnread` stays false.
   - Case: the button is off and the warning has gone out; the sole autonomous run is held, which `full` tells the orch to do. The next probe saves `false`, and the resume warns a second time.
   - This breaks "one warning per episode" (D12: warn again only after the cause cleared and returned). `doc.go` now says "no run having autonomy on" ends the episode, which a paused run does not satisfy.

4. **LOW: F2, `OrchSentAt` once `Reach` reads the button on.** The line can reach no one.
   - Case: the stall is posted while the button is off, so the relay drops the Slack copy. The orch send fails, and the button is pressed before the next probe. The retry then sets `OrchSentAt` without sending anything.
   - The same permanent give-up happens on `ErrNoOrchStrand` while the button is off, which is not what F2 asked ("only after the send succeeds, or once Reach reads the button on").
   - Only the away-time reminder still names the key.

5. **LOW: F4, the question stall as proposed.** The chase and the `full` post also cover questions the orch cannot answer or has been told never to escalate.
   - `agentQuestions` filters only the asker. A question one agent of the run asks another is chased to the orch, which does not hold it and cannot reply: `post --reply` is holder-only, so the line's way forward ends at reading the log.
   - Under `full`, `role-autonomy.md` says of an agent's question "answer it yourself ... never relay it", and its severe classes do not list an unanswered question. lym now posts one to the operator as `[operator] severe halt`, and neither "Severe halts" nor "Full autonomy" says so; only "Chases" gained the question.

6. **LOW: F1(4), the `HaltUnread` early return in `severeRun`.** A stop record that stays corrupt suppresses more than the halt.
   - The early return also skips question chases and the pause handling, so held stalls are not marked and stall posts keep being reminded.
   - The only trace is the `logger.Debug` line in `childHalt`; `severeRun` logs no episode for it, unlike every other failed read there.

Tool calls: none.
