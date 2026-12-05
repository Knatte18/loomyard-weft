```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checking that every claim the F20 fix added or rewrote holds against the code at HEAD.

Claims checked:
- D6 Bound: "`gate.build` is the run's first command" (`farmattempt.go:238-239`). Holds.
- D6 Bound: "which ends the run at a non-zero exit" (`gaterun/attempt.go:80`). Holds.
- D6 Bound: "of a non-zero exit only a shortage marker or a crash signal leads to a rerun" (`farmroute.go:422-438`, `tierrun.go:651-656`). Partly wrong, see F1.
- D6 Bound: "with `--host local` on the call". Holds: `cli.go:153` registers `--host` with the values auto, local and farm.
- D6 Bound: "the gate reads that as a failed tier and runs no rerun on this machine". Holds for an ordinary non-zero exit, but not for every exit; see F1.
- Open risks: "the tier1 farm test observes the fact on a farm". Holds: the tier1 farm row's second run starts from a copied kept build. Its skip condition (no uv or no managed CPython) means it observes the fact only where those are present, which the bullet doesn't claim otherwise.

**F1 — LOW.** D6 Bound, "and of a non-zero exit only a shortage marker or a crash signal leads to a rerun".
- Summary: the list of rerun causes is incomplete. A slice-pressure stop also leads to a rerun on this machine, and a farm attempt with no verdict does too.
- Evidence: `farmroute.go:422-438` also returns a cause for `result.noVerdict != ""`, and for `stoppedOnSlicePressure(result)` (`tierrun.go:659-661`), which doesn't depend on the exit code.
- Effect: neither case applies to a relocation failure that exits non-zero, so the conclusion stands. The sentence is still stated more narrowly than the code.
- Suggested wording: "only a shortage marker in the output, a crash signal or a memory-guard stop leads to a rerun".

Calls made:
1. Grepped `hostFlag` and read `failedOnShortage`, to check the `--host local` claim and the shortage path. Neither was in my context.

No throwaway repositories were created.
