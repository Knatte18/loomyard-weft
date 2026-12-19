```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: I traced each guard, refusal and branch the cards add against the code it moves.

**Findings**

1. **BLOCKING. Card 2 (`judgeOverrun`) drops the chased-stall keep and gets the order of the checks wrong.**
   - In `internal/dobbyengine#daemon.readRunningStalls` (`internal/dobbyengine/runstall.go:178-207`) the overrun checks run in this order:
     1. An unread declared wait keeps the idle and overrun stalls.
     2. A declared wait opens nothing.
     3. `unreadQuiet || unjudgedWork` keeps the recorded overrun stall.
     4. `atWorkRuns` keeps a recorded stall that was already chased (`!held.ChasedAt.IsZero()`, with a comment that dropping it "would reopen it unchased") and drops one that was not.
     5. Only after these does `stood >= overrunFloor` lead to the bound check.
   - The card makes "below `overrunFloor` nothing opens" the first rule and says "work under way … drops it". Its verdict set has no answer for "at work and already chased: keep". It also takes no chased input (the signature is `judgeOverrun(stood, bound, unread, atWork, waiting)`).
   - So a chased stall at work gets dropped. That is the reopen-unchased case the branch guards, and the subtest `AChasedStallIsNotReopenedUnchased` (`runstall_test.go:722`) proves it today. An unread reading below the floor would also lose its kept stall if the floor test runs first.
   - Fix: keep the code's order, add a `chased` input, and add a verdict for "keep a chased stall".

2. **MEDIUM. Card 19 (`teardownVerdict`) adds a cancel check between steps that the code does not make.**
   - `internal/battenshed#worktreeTeardownProducer.Call` (`internal/battenshed/teardown.go:102-147`) checks cancellation only twice: `entryErr` at entry and `cancelErr` once after every step.
   - Between steps, a cancel shows up only as a step's `err`, which is a hard error. A step that returns a reason while the context is cancelled ends Stuck today.
   - The card's per-step verdict over `(reason, err, cancelled)` with "a cancel ends cancelled" first would need a `cancelErr` read after each step, and that read does not exist today. Either the `cancelled` branch never fires per step, or wiring it changes the outcome from Stuck to cancelled.
   - Fix: give the cancel classification only to the final check.

3. **MEDIUM. Card 11 (`catchUpRefusalOf`) claims every refusal kind names a way forward, but the registration kind does not.**
   - In `internal/battencli#battenCLI.catchUpFailure` (`internal/battencli/catchup.go:188-189`), the registration branch returns `"batten run: " + err.Error()` and adds no way forward of its own.
   - The card says each kind names its way forward, and its rows assert the message and way forward of all three kinds. The registration row then either fails against unchanged behaviour or forces a wording change, against "Behaviour does not change".
   - Fix: let the registration row assert the error's own text verbatim, and confirm that `boardengine.RegistrationError` carries its own way forward.

4. **LOW. Card 11 (`fetchEnd`) lists a `none` kind that can never reach a fail branch.**
   - `fetchRunForCatchUp` (`catchup.go:370-377`) returns nil when `err == nil` before any classification.
   - A `none` kind passed to `fetchEnd` can only answer (false, false). It is dead unless the call site skips the call on nil.
   - Fix: drop `none`, or state that the call site returns nil before calling.

Tool calls I made:
- I read the stage returns of `battenPreStepUnmarked` in `arm.go`, to check card 13's `preStepKindOf` mapping against each stage; it matches, so no finding.
- I read the overrun branch of `runstall.go`, `fetchRunForCatchUp` and `catchUpFailure` in `catchup.go`, because my context had only summaries of their branch order and texts.
- I read the per-run loop of `HubSlots`, `childDriving`, the respawn cap in `innerrun.go` and `worktreeTeardownProducer.Call`, because my context lacked their exact guard order and cancel points. Cards 12 and 18 match the code, so no finding.
