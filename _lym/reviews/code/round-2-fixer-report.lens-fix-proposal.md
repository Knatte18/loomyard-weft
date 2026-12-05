```yaml
lens: fix-proposal
outcome: reported
```

Task: the `fix-proposal` check, which challenges F1's proposed change as carried out in `05f5ff62a`.

**1. MEDIUM: `judgeBudget`'s new `farmUnconfirmed` branch (`internal/gatecli/budget.go`) lets the unconfirmed pass be recorded green and carried.**

- With no finding, a run whose tests passed keeps `ExitCode` 0.
- `runGreenAware` (`internal/gatecli/run.go`, around line 665) then calls `e.green.recordPass` when `end.code == 0 && !end.halt && !end.toolSkipped`. Nothing there looks at budget notices.
- Concrete case: a touched package takes 5 s on the farm against a 1 s budget, the farm refuses the follow-up run, and this machine gets no slots. The call passes with a `rerun-void` notice, and the tier is recorded green.
- The next call on the unchanged tree carries the tier, and `doc.go` says a carried tier checks no budget. The package is then never measured a second time for that content.
- Before this fix the finding made the run exit 1, so it was never carried and the next call measured it again. The proposal turns "unconfirmed, so not a finding" into "accepted for this tree".
- The failed-local-build path behaves the same way. The call fails through `e.failed`, but the tier's own `end.code` is 0, so the tier is still recorded green. A later call can carry it without ever having judged the budget.
- A possible change is to mark such a run as one whose pass is not carried, as `toolSkipped` already does.
- No test covers this: the new rows in `farmroute_integration_linux_test.go` set no `e.green`.

I found no other breakage:
- A cancellation during the local slot wait also takes the notice path. The call still exits non-zero, because a halt after a run that ended without failure exits 1 (`run.go`, around lines 241-248), and `recordPass` is skipped on `halt`.
- Only the farm path can produce a cause that opens with `farmUnconfirmedCause`, so the prefix test does not catch other causes.

I created no throwaway repository.

Extra tool calls:
- A grep for `halt`, `exitAfterSignal` and `catchTerminatingSignals` in `internal/gatecli`: my context lacked the call loop that consumes `runEnd.halt`.
- A read of the `run.go` call loop plus a grep of `recordPass` in `green*.go`: my context lacked the exit code of a halted call. The grep printed only the `recordPass` signature line, so the claim that nothing skips on budget notices rests on the caller condition at `run.go` line 665.
