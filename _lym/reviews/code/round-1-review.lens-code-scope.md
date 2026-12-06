```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the board entry's goal points.

**Decisions (decision record alone; the record has no `Added after Discussion` entries):**
- G1: remove `planHoldWrite` (and `WriteHold` too if it stays uncalled), together with the tests that test only them. No change builds this.
- G2: give `planHoldWrite` its first caller. No change builds this.

**Changes:**
- C1: adds the `testOnlyCodeAllowed` entry `internal/boardengine.planHoldWrite` (`cmd/lym/testonlycode_linux_test.go:56`). It traces to neither G1 nor G2. No traced change forces it. No `Pattern-Departure:` trailer explains it: commit 50659ff3e has no trailer at all.

**Findings:**

1. BLOCKING, class `scope`. Location: `cmd/lym/testonlycode_linux_test.go:56`.
   Summary: the diff builds neither remedy the board entry allows. Instead it takes a third route the entry does not license: it adds an allowlist entry, so `planHoldWrite` stays in production code that no main reaches.
   Evidence:
   - The board entry under `## Goal` (`_lym/discussion/decision-record.md:10`) reads "Remove `planHoldWrite` … or give it its first caller."
   - The diff's only hunk adds the allowlist entry (`001-cmd-lym.diff:9`).
   - `_lym/landing/summary.md:17-20` records the choice as the writer's own design decision ("`planHoldWrite` and `WriteHold` stay"). It is not recorded as a parent correction, and the decision record holds no added entry for it.
   - The G1 remedy works without touching `WriteHold`, which stays allowlisted for the other packages' tests (`cmd/lym/testonlycode_linux_test.go:55`). Inlining `planHoldWrite` into `WriteHold` (`internal/boardengine/holdwrite.go:338`) removes the unreachable function. The tier0 rows at `internal/boardengine/ownerplan_test.go:630-663` that test only it go with it.

   Fix: build G1. Inline `planHoldWrite` into `WriteHold`, delete it from `internal/boardengine/ownerplan.go:256-276`, drop the `ownerplan_test.go` rows that call it (or re-point them at `WriteHold`), and remove the allowlist entry. If the writer holds that the allowlist route is the right one, defer to the run's parent for a ruling. Code-Review has started, so the record takes no new entry; the parent files the route as a board note or rules on it.

Tool calls: none. My inherited context already held the diff, the board entry, the decision record, the summary, the allowlist and the callers.

Throwaway repositories created: none.
