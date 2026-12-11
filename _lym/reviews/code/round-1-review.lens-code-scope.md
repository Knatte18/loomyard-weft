```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the Goal point that asks for it, and check that every Goal point has a change that builds it.

**Decisions.** The answer key is a decision record alone: a `## Goal` and no `Added after Discussion` entries.
- **G1:** when `runLoop`'s `shedengine.WriteFailedStop` fails (loop.go:302-314), return the write's error in the envelope as a hard stop instead of only logging it.
- **G2:** the dead-loop path does the same, so `loopExitStop` (loopwait.go:678-687, reached from `deadLoopStop`) needs the same fix.
- **G3:** the outcome these serve. The next waiter must not start a fresh loop on a run whose last step failed while nothing names that failure. The Goal's "Fix in one line" sets G1 and G2 as the means to this.

**Per change:**
- **C1** loop.go:313: `errText = unrecordedStopError(...)` on the write error in `runLoop`. Traces to G1.
- **C2** loop.go:314-318: clears `transient` and `res.full["transient"]` after a failed write. Traces to G1, as the "hard stop" half: no re-step by class.
- **C3** loop.go:706-713: the new `unrecordedStopError` helper. Forced by C1 and C4, which share it; traces to G1 and G2.
- **C4** loopwait.go:686-689, 736, 741: `loopExitStop` wraps `errText` on a write error and uses it in the envelope and in the in-flight `interruptedRecord`. Traces to G2. The `interruptedRecord` line is forced by C4, since that record repeats the envelope's text.
- **C5** doc.go:43-44 and 112, loop.go:208-209, loopwait.go:666: the package doc and function comments describe the new behaviour. Forced by C1, C2 and C4, whose comments they would otherwise leave stale.
- **C6** loop_test.go new subtest and loopwait_test.go new subtest: regression rows for C1/C2 and C4. Forced, as the bug fix's regression coverage.

**Per decision:**
- **G1:** built by C1, C2 and C3.
- **G2:** built by C3 and C4.
- **G3:** built only partly, through C1 to C4. The pid-file and envelope retirement (loopwait.go:521-549, 600) is left unchanged, as G1's one-line fix implies, so the next waiter still finds nothing on disk except the delivered record.

No change traces to nothing, so there is no unrequested scope. `ReportLoopArmError`'s log-only handling of the same write error (loopenvelope.go:235-236) is not named in the Goal, so leaving it alone is no scope gap.

**Findings:**

1. **MEDIUM · scope · internal/shedverbs/loop.go:303-321 and internal/shedverbs/loopwait.go:686-741:** G1/G2's "hard stop" is built only as error text plus a cleared transient class. The envelope keeps `kind: interrupted` and its `loop.interrupt_policy`. The Go driver re-steps an interrupted stop under the `reinvoke` policy, which every loom row but Weave has, without reading the error text or the transient class. So for interrupted stops (both the loop's and the dead loop's) the driver still starts a fresh loop on a status file reading `running`. That is the G3 outcome the Goal asks to stop, so this part of the decision is not built.
   - Evidence: internal/sheddriver/driverules.go:337 (reinvoke → restep, keyed on Kind and InterruptPolicy only); internal/loomshed/interruptpolicy.go:17 and 31-35 (rows map to reinvoke); loop.go:345-347 and loopwait.go:702-704 (`InterruptPolicy` still set on a failed write).
   - An error stop with a producer kind goes to the tackler instead (driverules.go:341), whose re-step is likewise not barred.

No tool calls made. No throwaway repositories created.
