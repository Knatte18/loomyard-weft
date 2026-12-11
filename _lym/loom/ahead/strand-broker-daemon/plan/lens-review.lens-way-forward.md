```yaml
lens: way-forward
outcome: reported
```

Way-forward lens review: for each refusal, stop or recovery step the plan's cards add, checking whether the next step they name can succeed.

1. **MEDIUM** (cards 3 and 6, the no-tenter refusal, D3). The way forward the cards name is "installing tenter on the PATH the dobby starts creel's daemon with, restarting the daemon from a host shell, or turning `shuttle.tenting` off". Outside tests, `tenting.Look()` never searches PATH. It answers `selfexec.LymBinary()`, and it answers "" only off Linux or when the running lym binary's path does not resolve. So installing tenter on PATH does nothing for this refusal, and only turning the switch off helps. The way forward should carry `tenting.Absence()`'s cause: a lym binary that does not resolve, or a host that is not Linux. Evidence: internal/tenting/tenting.go:303-318 and :738-744.

2. **MEDIUM** (cards 6, 8 and 3, `replay` and `account` relaunch, D3). `Decide` serves any target record that holds no binding, but reed's relaunch refuses a strand that is not held. That refusal is `strand %q is not held, so it is not relaunched` at internal/reedengine/hold.go:109-110, and `relaunchUnderAccount` ends in `RelaunchStrand` at accountrelaunch.go:299. A reaped or unbound strand that is not held, or one whose reed.json `Held` a tent cleared, passes `Decide` and then fails in the runner. Card 8 records a failed result but names no next step. D3's way forward ("removing the strand with `lym reed remove` from the host shell and starting it again"; a reaped strand's next resume relaunches it) appears in no card. The runner's failed result for these kinds should carry it.

3. **MEDIUM** (cards 6 and 7, `end`, D3). An `end` needs the target record's binding. Card 7's end first runs `StopStrand` and only then `RemoveStrand`. A `RemoveStrand` that fails after the stop leaves a strand whose pane is gone and whose binding reed has cleared. A second `end` is then refused for "no binding", and no broker path removes the strand. The same dead end holds for a held strand (`EndStrandProcess` clears the binding, hold.go:53-54): the caller cannot end it through the broker. The refusal of an `end` with no binding should name the way forward, `lym reed remove` from a host shell (or a relaunch first), or `end` should take an unbound record and remove it with no kill.

4. **LOW** (card 6, `Place`, D2). Card 6 lists `Place`'s refusals (a peer in no pane, a pane no record binds, more than one record, a mismatched pid) with no way forward. Only `Decide`'s refusals are said to name one. D2's bound says a strand started before this change has no record until it is started again, so the pane-with-no-record refusal should name restarting the strand.

5. **LOW** (card 3, `Runner.RelaunchUnderAccount`). The refusal of a guid with no run record names the strand but no next step. The runner records it as the result, and the caller gets no way forward.

6. **LOW** (Shared Decisions, "`loom-resume` targets a live pane", and card 6). The plan requires a binding for `loom-resume`. D3 says "a `relaunch` targets a strand whose record holds no binding", and it names no exception for `loom-resume`. The overview departs from D3 without recording the departure as a design call the parent rules on. The plan records it only in Shared Decisions, and Step 1 says such a scope change goes through the parent.

Further call made: read internal/tenting/tenting.go:295-320 and :730-760 to confirm what `Look` and `Absence` answer. My context held only the lookup subagent's summary of them.
