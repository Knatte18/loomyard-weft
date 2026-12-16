```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the board entry (lens code-scope). The answer key is the decision record alone. It has no `Added after Discussion` entries and no `## Rulings`.

**Decisions (from `## Goal`, "What to do")**
- G1: when the ladder is exhausted, build the stop cause without the fixer sentence and the re-prompt count.
- G2: state that the verify fixers are spent and how many ran.
- G3: keep the failing identities and the log location.
- G4: cover the exhausted-ladder stop, on a first entry and on a re-entry, with a test that asserts the reason does not promise a fixer.

**Per change**

| Change | Traces to |
|---|---|
| `internal/runplan/verifyreport.go`: `RenderVerifyGateFailure` split out of `RenderVerifyGateFindings`, whose output text is unchanged | Forced by G1, which needs the failure text without the opening line and the count |
| `internal/weaverengine/verify.go`: `verifyOutcome.Report`, set by `runVerify` | Forced by G1 and G3, since it carries the failure to the stop |
| `internal/weaverengine/verify.go`: `spentFixersCause` wording and count | G1, G2, G3 |
| `internal/weaverengine/verify.go`: `spentFixersCause` blanks the output tails | Forced by G3, since the cause is clipped in its middle at `stuckReasonBytes` (`run.go:54`, `run.go:782-798`) |
| `internal/weaverengine/run.go:837`: `finishRun` passes `spentFixersCause(...)` at `rung >= len(deps.Ladder)` | G1, G2 |
| `internal/weaverengine/run_test.go`: `requireSpentFixersStop`, and its use in the ladder subtest | G4, first entry |
| `internal/weaverengine/run_test.go`: `longOutput` in the ladder subtest | G3 and G4, pins that the log path survives the clip |
| `internal/weaverengine/reentry_test.go:352`: `FailsAgain` uses `requireSpentFixersStop` | G4, re-entry |
| `internal/weaverengine/doc.go:65`: one sentence on the stop reason | Forced by G2, package doc of the changed behaviour |

**Per decision**
- G1: built by the render split, `Report`, `spentFixersCause` and the `finishRun` call.
- G2: built by `spentFixersCause(len(st.Fixers), ...)`. "How many ran" is read as every fixer the run recorded, over all calls.
- G3: built by `spentFixersCause` through `RenderVerifyGateFailure`, with the tails left out.
- G4: built by both test changes. The two entries are covered in two existing subtests that share one helper.

**Findings:** none. No change lacks a decision, and no decision lacks a change. The range's one commit carries no `Pattern-Departure:` trailer, and no difference from the goal needs one.

**Outside this lens, for the handler:** `RenderVerifyGateFailure` writes the card hint after the log path (`verifyreport.go:215-220`). A long hint could push the path into the clipped middle of the cause. Whether that can happen in practice is for the code-correctness lens.

**Tool calls:** none. **Throwaway repositories:** none.
