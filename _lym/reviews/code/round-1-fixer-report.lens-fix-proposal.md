```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out as proposed. That is F3 only, since F2 was fixed differently (`g.stdout` instead of the proposed `g.stderr`).

**MEDIUM**: `internal/hardenshed/live.go`, `LiveDeps.Run` doc: "On a hub that builds Go, such a call halted before any tier ran."

Summary: the reviewer's "on a Go hub means before any tier ran" is false, because a tier can run tests and then refuse without printing a started line.

Evidence:
- `execution.report` (`internal/gatecli/run.go:791`) returns on `result.refusal != ""` before it reaches `printStartedLines`.
- `runInvocations` returns a step's refusal from inside its loop over invocations and steps (`internal/gatecli/tierrun.go:764-780`), so earlier invocations may already have run. `runCommandStep` refuses on a render error, a scope-start or memory-cap refusal, or a shell that does not start (`tierrun.go:799-820`).
- `internal/gatecli/copies.go:115` copies one copy's `refusal` into the merged result, while other copies may have run tests.

Concrete case: on a Go hub, the first tier's first invocation runs a failing test and exits 0 for that step, or simply passes, and a later step's shell or scope start is refused. The call prints an `ok:false` envelope and no started line. It therefore reads as `Refused` although tests ran. A failing step stops the loop, so the earlier invocations in this case are passing ones.

The same claim stands in `hardenLiveRun`'s doc (`internal/loomcli/hardenwiring.go`, "There that matches only a call halted before any tier ran"). The fix added its non-Go sentence right after it.

A sound wording drops the "before any tier ran" guarantee, or narrows it to say that a tier run which ends in a refusal prints no started line, even when some of its commands ran.

Tool calls:
1. grep for `refusal` results, `reportBlocked` and sibling docs in `internal/gatecli`: my context lacked where a tier result refuses. The output was truncated, and I used only its preview.
2. Read `runTierCommands` in `tierrun.go` and the farm attempt's refusal sites: not in context.
3. grep of `runInvocations` and `runCommandStep` returns: not in context.

I created no throwaway repositories and changed no files.
