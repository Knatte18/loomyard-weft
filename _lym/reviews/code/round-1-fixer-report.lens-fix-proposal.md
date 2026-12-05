Findings, one per proposal that I could challenge:

1. **LOW (F7), `settlePiecer`, `case !pastDeadline:`.**
   - A verdict that does not read now waits for the full piecer deadline, however it fails.
   - Case: the piecer finishes and writes a complete verdict that the semantic checks refuse, such as `verb: cancel` or an empty `why`.
   - Nothing will rewrite that file, because the piecer has ended.
   - The orch now gets the stop only after `beam.piecer_timeout_min`, plus any usage-limit wait that `agentDeadline` adds.
   - Before, it got the stop on the next tick.
   - Only a YAML parse failure can be a file caught mid-write. Reading a verdict returns the semantic refusals, and the parse failure, through the same `err`.
   - Evidence: the changed `TestPiecer_RunNotice` row `AVerbTheTableDidNotOpenHandsTheStopOn` now needs `h.advance(11 * time.Minute)`. That shows a complete, final, refused verdict is held until the deadline.
   - A narrower proposal would keep the wait for read and parse errors only. It would also hand the stop on at once once the piecer's strand has ended.
   - Whether the engine can report that the strand ended is unverified, so I did not read it.

2. **LOW (F7), `pastDeadline := ...` computed before the switch.**
   - `agentDeadline` runs on every tick, including ticks that end in a settled or escalate case that never use it.
   - It reads usage-limit waits from the shuttle each time.
   - It logs an Info line each tick when that read fails.
   - Only the cases after the verdict cases need it.

3. **LOW (F6), the settled case now drops before it records.**
   - A failure between the drop and `recordPiecerSettle`, such as a crash or a failed event append, loses the settle event for good.
   - The old order repeated it on every tick. The new one is at-most-once, and nothing is retried.
   - The reviewer's proposal makes this trade, and the fixer did not note it.

4. **No finding for F5 (batched on a failed send).**
   - A batched event is listed only if the report flush reads it at `reportflush.go:184`, which takes any event with `Delivery == DeliveryBatched` that is scoped to the worktree.
   - So a settle event recorded as batched after a failed send does reach the next report.

5. **No finding for F1, F2, F3, F4 or F9.**
   - F1: the proposal holds as long as the loop runs the piecer step on probe ticks. `piecerStep` runs inside `scheduling`, and `probeDue` is set per loop pass. I did not verify that a probe pass is always a scheduling pass.
   - F2: the red-check showed the new rows fail once `piecerStallKinds` gains the halt and question kinds.
   - F3, F4 and F9: wording and key-list changes. I found no case where they break anything.

Throwaway repositories created: none.

Tool calls:
1. `grep -rn "DeliveryBatched" internal --include=*.go`: to see how batched events reach the report, which F5's proposal rests on. My context did not hold the report flush code.
