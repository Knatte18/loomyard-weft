```yaml
lens: code-correctness
outcome: reported
```

I ran each function and branch the diff adds or changes against concrete inputs. Two findings came out of it, both LOW; everything else is correct.

**Cases run, per function or branch**

| Function or branch | Case run | Result |
|---|---|---|
| `logTail` | Log of 4096 bytes or less | Correct: returned whole and trimmed. |
| `logTail` | Longer log where `log[cut-1]` is `'\n'` | Correct: cut kept exactly at that line start. |
| `logTail` | Longer log, cut lands mid-line, a newline follows inside the window | Correct: the partial first line is dropped. |
| `logTail` | Longer log, cut lands mid-line, no newline after the cut | Correct: falls back to the byte cut, as its doc says. |
| `logTail` | Index safety | Correct: `len &gt; 4096` gives `cut &gt;= 1`, so `cut-1` is in range, and `cut + next + 1 &lt;= len`. |
| `logTail` | CRLF line endings | Correct: still ends on `'\n'`. |
| `logTail` | Last line longer than 4096 bytes, and the only newline in the window is the final byte | Wrong: returns "". See F1. |
| `failureLines` | `BudgetOnly` is true | Correct: budget lines are left out, since the lead already names them; the failed-runs line is kept. |
| `failureLines` | Timed out or unjudged with budget findings, or `OtherFailuresStand` | Correct: budget lines are included and the lead does not repeat them. |
| `failureLines` | Log with neither kind of line | Correct: returns nil and no section is printed. |
| `failureLines` | Failed-runs line also inside the tail | Duplicated. See F2. |
| `verifyFailureFindings` else-branch | Failures section empty, tail present | Correct: "Failure lines" comes first, then "Log tail". |
| `verifyFailureFindings` else-branch | Tail empty | Failure lines are suppressed too. This only matters through F1. |
| `budgetHaltReason` | No routed-in Stuck | Correct: the reason is the same string as before the change and the report is "". |
| `budgetHaltReason` | Routed-in Stuck with a multi-line cause | Correct: the reason matches the old one-line form byte for byte, and the report starts with `ReasonBounceBudgetExhausted`, so `ClassifyHalt` still matches it (`internal/loomengine/anomaly.go:117`). |
| `budgetHaltReason` | Old status file whose history reason was already one line | Correct: same output as before. |
| `routedInStuck` | Whitespace-only reason, Goto in between, the row's own halt in between | Correct: the first is trimmed to "" and returns empty; the other two match the old `routedInCause`. |
| `stepLocked` OnStuck default branch | Next state is running | Correct: Reason is `oneLine(TrimSpace(r))`, the same as the old `oneLine(r)`. |
| `stepLocked` OnStuck default branch | Next state is blocked or paused | Correct: the reason from `routedState` is unchanged. |
| `stepLocked` budget halt arm | Is it the only budget halt site? | Yes (the only use of `ReasonBounceBudgetExhausted` is `run.go:789`). Its `HaltReport` reaches `Result` (`run.go:589`) and `blockedReason` (`halt.go:93`, `halt.go:176`, `arm.go:664`). |
| `stepLocked` budget halt arm | Persist fails | Correct: the error is returned before any result is built, with no partial state. |

**Findings**

- **F1 (LOW, design), `internal/loomshed/verifygate.go:433-443`:** `logTail` returns "" when the log ends in one line longer than `verifyLogTailBytes` followed by a trailing newline. In that case `next` points at the final `'\n'`, so `cut` becomes `len(log)` and `TrimSpace` gives "". Because `failureLines` only runs inside `tail != ""` (`verifygate.go:408-411`), the verdict then quotes neither a tail nor any failure lines. Before the change, it quoted the last 4096 bytes.
  - Evidence: `verifygate.go:436-440`, `verifygate.go:408`.
  - Fix: when the line-boundary cut leaves only whitespace, fall back to the byte cut. Separately, render failure lines whether or not a tail exists.
- **F2 (LOW, design), `internal/loomshed/verifygate.go:418-428`:** the failure lines are copied ahead of the tail, not moved. The gate's closing line, and usually the budget finding lines, sit at the end of the log and so are quoted twice: once under "Failure lines" and again in "Log tail". The new test row shows this: its log ends with both lines, and the test asserts only the tail's start.
  - Evidence: `verifygate_test.go:79-80` (diff piece 001), `verifygate.go:480-489`.

No throwaway repository created.

Tool calls:
1. Grepped `internal/shedengine` for other `ReasonBounceBudgetExhausted` halt sites and for the restore-stop path of `restoreUnderRunLock`. My context did not show whether the budget halt arm is the only place a budget halt is set.
