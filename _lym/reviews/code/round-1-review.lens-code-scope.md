```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decisions in the record that ask for it.

**Decisions**
- G1, from the Goal: measure the holds over a day of landings from the hold-start and hold-end lines. The change set does not carry the measurement as a code change; it lives in commit f5b6f279e's message and `_lym/landing/summary.md`. A1 replaces this point.
- G2, from the Goal: retune `reexecHoldBound` if the figures call for a different value. Built by C1, with C2 forced by C1.
- A1, `Added after Discussion (parent, 2026-12-19): Measure from the dobby log as it stands`: use the hold lines since 0809ebc34 plus the earlier days' re-exec lines, paired with main's landings. Retune only if the figures call for it; otherwise land the figures as the run's finding. The retune is C1. The figures are in the commit message and the summary's `## Why four minutes` section, which uses both the hold lines (1m2s, 29s) and the re-exec lines from 2026-12-16 to 2026-12-19.

**Changes**
- C1, `internal/dobbyengine/reexechold.go:15-17`: `reexecHoldBound` goes from 5 to 4 minutes, and its doc comment gains a sentence on why the bound sits where it does. Traces to G2 and A1.
- C2, `internal/dobbyengine/passes_test.go:750,758-801`: the hold subtests' name, sleeps, elapsed-time messages and expected log lines move to the four-minute bound. Forced by C1.

**Per decision**
- G1: none in the change set. The measurement is prose in the commit message and the summary, and A1, the amending entry, accepts that.
- G2: C1, with C2 forced by it.
- A1: C1 plus the figures in the commit message and the summary.

**Findings:** none.
- Every change traces to a decision or is forced by one.
- Every decision is built.
- The diff makes no change the record does not license.
- Whether the figures support the retune is a question of how sound the measurement is, which is outside this lens.

Tool calls: none; my context already held the change set, the decision record, the commit log and the summary.
