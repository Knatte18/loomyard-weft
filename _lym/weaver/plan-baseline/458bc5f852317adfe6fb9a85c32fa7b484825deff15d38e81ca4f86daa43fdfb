# Card 3 — scope-flow-steps

**Edit:**
- `internal/gatecli#TestGateTest_ScopeFlows`

**Uses:**
- `internal/gatecli#markedScope`

**Intent:** Cut `TestGateTest_ScopeFlows` to the steps that prove wiring no row can (D2's scope forms, D4).
Two steps go, each one whose decision a `tier0` row holds and whose path through `gatecli` another kept step walks:

- "a --tier0-base that is no ancestor of HEAD runs every tier whole and says so":
  the fallback is `TestTier0BaseApplies` and `TestTier0BaseShares` in `internal/gatecore/scope_test.go`,
  and the step "a diff_only tier of a key of scope all runs over the diff from the merge base, and --tier0-base narrows tier0 beside it" walks the `--tier0-base` wiring.
- "explicit targets narrow a marked key's call, which names what it keeps and drops and says it replaces the caller's -run":
  the narrowing is `TestSummarizeNarrowed` in `internal/gatecore/marked_test.go`, its line `TestNarrowedLine` in `internal/gatecli/only_test.go`,
  and `TestMarkedScope_TakesATargetFromTheWorktreeRoot` drives `markedScope` with a target; the step "a marked key runs only its marked tests, …" walks the marked wiring.

Every other step stays, the steps the exploration found partly held included:
each still proves a read, a record or a refusal path through a real hub that no row reaches.
`scopesHub.writeHeldTests` keeps its other callers.
Removing steps lowers no test count, since `scopesHub.step` holds the one `Run` call.

**ImpactSummary:** Two steps of one tier1 flow go; no helper loses its last caller and no production code changes.
