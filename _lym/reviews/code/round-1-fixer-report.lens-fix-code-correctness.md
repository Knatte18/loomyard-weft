```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the F1 fix changed. No tool calls made and no repositories created.

**1. MEDIUM: a skip that ends the step still reports a row in flight that never started**

- **Changed text:** `internal/shedverbs/loopwait.go`, the `case skipped:` branch, and the `deadLoopStop` doc sentence "Once the status file has moved to another producer by a skip, that producer's step is the one in flight".
- **Cause:** a last entry of `skipped` does not imply the routed row will be called.
  - In `internal/shedengine/entry.go`, a skip with an empty `skipTarget()` calls `persistRouted(def.Name, StateDone, ...)` and returns a `StepResult` without calling a producer.
  - A skip with a pause requested persists `skipTo` with `StatePaused` and also ends the step.
- **Concrete input:** the pid record holds `CurrentProducer: A`. The child's status file reads `{current_producer: B, state: done, history: [..., {B, skipped}]}`, and the loop is killed before it records the child's exit.
- **Result:** the detail says "step B was in flight ... moved the status file to B", although B was skipped and nothing is running. The `state: paused` variant gives the same false claim.
- **Note:** the wording for this input is the same as before the fix, but the new doc sentence states a behaviour the code does not have, and F1's premise stays open for this case.
- **Possible narrowing:** also requiring `status.State == StateRunning` closes both variants. It has its own corner: a skipped-to producer that returned an error persists `failed` with the skip still last, and would then read "finished a row".

**2. LOW: in the verdict case, the stop's error line and way forward still name B as interrupted**

- **Changed text:** the `case moved:` branch.
- **Cause:** the detail now says the child finished a row and names no step in flight. The envelope's `error` is still `shedverbs: step B interrupted (loop-exited)`, with the way forward "apply the interrupted rule", as `assertLoopStop` shows. The interrupt hook also gets `AfterInterrupt("B", ...)`, visible in the red-check failure output.
- **Result:** one envelope says both things about B, a row no process started. The fix did not create the `error` wording, but it now contradicts the detail beside it.

**Checked, nothing wrong**

- An unreadable status file or an empty producer leaves `moved` false, and the old wording is kept.
- An empty history is guarded, so the index cannot panic.
- A skip followed by the child's own verdict reads "finished a row", which is correct.
- The new test row fails with `skipped := moved`, as the fixer's red-check showed.
