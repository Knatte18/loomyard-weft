```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of this round's fix (does each set-based finding's fix cover every member).

**Unchecked list** (no search rerun, judged from context only): F2, F3, F5, F6, F10, F13, F14, F15, F16, F18, F19, F22, F23.

**Findings**

1. **LOW**: card 7, `circlingSettles` and `TestCirclingSettles` (F1). The fix misses review escalations classed `operator-step`.
   - `classOf` gives an awaiting review escalation marked operator-only `ClassOperatorStep`, not `review-escalation` (`internal/sheddriver/stopidentity.go:36-37,57-58`, `driverules.go:305`). This happens only where accept is held (`drive.go:822-827`).
   - Card 7 answers false for an operator step, and the test row "an operator step … false" pins that. The item therefore offers no circling forms; `resume` refuses and names verbs the view does not show.
   - Where this applies, accept or continue often does not pass until the operator raises the hard cap. After that, `continue` works and the view still has no button for it.
   - Fix direction: decide circling also from a pending escalation at an awaiting Bouncer row, or state the gap in card 7 and its docs.

2. **LOW**: card 7, the `sessionEnvNames` paragraph (F9). The card's claim about its search is broader than its list.
   - The card says the set is what the search finds, "then each name's setter: a session, a tented session or a gate run".
   - A gate run also sets `LYM_FARM_RUN`, `LYM_JUNIT_FILE` and `LYM_RESULTS_CONFIG_FILE` (`internal/farmserve/runner.go:189-197`). The search finds all three and the list holds none.
   - Fix direction: add them, or narrow the sentence to say which gate variables are left in and why.

The other sets I searched are covered:
- **F7:** the only test pinning the panel list is `layout_test.go:50`, and the only `seedHaltedRun` caller is `TestListHubs`.
- **F4:** every `State.Port` reader is `WriteLauncher`, `handHub`, `runOpen` or `run.go`, all named in card 11.
- **F8:** the only `hubview.Run` callers are `run_test.go` and `viewcli/cli.go`.
- **F20 and F21:** no further doc carries the closed reader list or the anchor move's waits.

Throwaway repositories created: none.

Tool calls (4):
- grep of tests for panel names and `seedHaltedRun`: context did not show the whole test tree (F7).
- grep for `.Port` and `hubview.Run` readers: context held only some files (F4, F8).
- grep for environment variable setters: context held only name matches, not the setters (F9).
- grep of docs for anchor waits and gate host readers: context held only the two cited passages (F20, F21).
- grep for `AwaitsOperator`: context showed `classOf` but not when that fact is set (F1). This makes 5 calls in total.
