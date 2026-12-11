```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each of the diff's changes to the goal points of the decision record, which has no plan.

**Decisions** (decision record alone: the `## Goal` board entry; the record holds no `Added after Discussion` entries):
- G1: retry a failed poll on the next tick, up to a bound, before ending the fixer. The goal's other lines diagnose the problem; they ask for no change of their own:
  - `rowWrap.wait` takes any `Await` error as the fixer's death.
  - `classify` errors on a reply stat, a `TurnEndedAfter` read or parse, and a `StrandLive` status read.
  - `rowStore.budget` spends an attempt on the death.

**Per change:**
- C1: `internal/gatefixer/await.go` adds `pollFailureLimit`, the failure count, the warn-and-sleep retry and the reset on success. It traces to G1.
  - The retry wraps every `classify` error. That covers the three reads the goal lists, plus the `holdAtUsageLimit`/`newestTurnEnd` read, which the goal's "any failed read along the way" (decision-record.md:6) also covers.
  - The pre-loop errors are left alone: the spawnedAt parse and the engine lookup (await.go:61-68) are not polls.
- C2: `internal/gatefixer/await.go` lets a failing poll ignore the deadline (await.go:106-119). It traces to G1: without it, each caller's next wait restarts the count, and the "up to a bound, before ending the fixer" in the goal (decision-record.md:13) would never end the fixer.
- C3: the `Await` doc comment lines at await.go:55-56 are forced by C1, which changes the documented contract.
- C4: the `internal/gatefixer/doc.go` package-doc lines at doc.go:117-118 of the diff are forced by C1, because the package doc describes `Await`'s outcomes.
- C5: the `pollFailureRows` in `internal/gatefixer/await_test.go` and the `reedengine` import are forced by C1, as its tests.

**Per decision:**
- G1 is built by C1 and C2; C3, C4 and C5 are forced by them.
- The fix sits in `Await`, so it reaches every caller, not only `rowWrap.wait`. The goal places the defect in `Await`'s `classify` (decision-record.md:6) and asks for the retry on "a failed poll", which is `Await`'s own poll. Reaching every caller is therefore the goal's own site, not added scope.

**Findings:** none. Every change traces to G1 or is forced by a traced change, and G1 is built.

Tool calls: none.
