```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checked whether every way forward, step, row and test the round-4 fix added can be reached and makes progress. One finding.

**LOW** — D3's Slack bullet: "followed by the lift and resume commands below".
- **Summary:** The knock-off's way forward is now defined as the refusal's way forward plus the lift and resume commands. That leaves out closing the user note, which is the fourth step of the operator's way forward.
- **Evidence:** The step bullet just below, which the fix did not change, says "The operator takes the step, closes the user note done, lifts the hold with `lym tender resume <slug>` and resumes the run with `lym loom resume` in the run's worktree; the note and the knock-off name all four commands." The new Slack bullet names three of them for the post.
- **Effect:** A post built to the new text never tells the operator to close the note. Closing the note is what ends every wait on it (`internal/boardengine/userstep.go`, cited in the support log).
- **Fix:** Name "the note's close, lift and resume commands", or point at that bullet's four commands.

Checked and found reachable:
- **The D3 `internal/shuttleengine` test row:** tests already drive `checkStart`'s approval refusal (`internal/shuttleengine/tenter_test.go:134,210`, `tentingrestart_test.go:21`), and the socket-probe path is reachable through the `reach` seam (`tenterreach_test.go:177`).
- **The D2/D3 criterion's prompt-order check:** `TestPrompt` reads the real `loom-template-arbiter` stencil (`internal/shedarbiter/prompt.go:26,101`), so the budget rules' order can be asserted. The deferred-round row at `full` exists as `deferred blocking closes the accept at full` and fails on unchanged code once it expects the accept open.
- **The hold's way forward:** `lym tender resume <slug>` then `lym loom resume` re-calls the failed row. Every status write resets `refusal` (`persistMarked`), so no stale kind survives the resume.
- **One thing I could not confirm:** that every agent-launching producer wraps the launch error with `%w`, so that `RefusalOf` finds the mark. No session-start `%v` wrap turned up in `internal/loomshed`. The record and support log rest this on the same chain that carries `ErrNotStarted` to `shedtransient.Class`, which has a test (`internal/shedtransient/shedtransient_test.go:31`).

No throwaway repositories created.

Tool calls:
1. `tentcredentials_test.go`, the `TestPrompt` source and `shedarbiter/prompt.go`: to check the test rows and the prompt test are reachable, since my context lacked those files.
2. The `internal/shuttleengine` tests that drive `checkStart` and the socket-probe seam: the first grep missed them.
3. `internal/loomshed` and `internal/shedrecipe` launch call sites and their error wrapping: to check the refusal mark survives to the producer error.
4. Packages that import `shuttleengine`, `%v` wraps in `internal/loomshed` and the `ErrNotStarted` chain test: the same check, widened.
