```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`rerouteStuck`, `logTail`, their tests and docs).

1. **LOW**: `logTail` in `internal/loomshed/verifygate.go`, condition `next >= 0 && cut+next+1 < len(log)`.
   - **Summary:** a long last line followed by a blank line still gives an empty tail, the defect F3 describes.
   - **Evidence:** take `log = strings.Repeat("x", 5000) + "\n\n"`. The cut lands inside the x-line, `next` finds the first of the two newlines, and `cut+next+1 == len(log)-1 < len(log)`. The cut therefore moves, leaving `"\n"`, and `TrimSpace` returns `""`. `verifyFailureFindings` then quotes neither the tail nor the failure lines. The new test row ends in a single `\n`, so it does not reach this.
   - **Possible change:** move the cut only when non-whitespace follows it: `len(bytes.TrimSpace(log[cut+next+1:])) > 0`.

2. **LOW**: the `StepResult.HaltReport` doc in `internal/shedengine/run.go`.
   - **Summary:** the older sentence now contradicts the added one for the reroute-cap halt.
   - **Evidence:** "At a Stuck verdict's own row it is the producer's own reason, trimmed" also reads as covering the reroute-cap halt, which blocks at the verdict's own row. There `HaltReport` opens with the halt and its way forward (`reroute.go`), as the added sentence says. The older sentence needs to exclude that halt.

Nothing else is wrong in what I traced:
- **`rerouteStuck`:** a multi-line reason gives the asserted report, and an empty or whitespace-only reason leaves it unset. A `persist` failure still returns before the report is built.
- **Caller:** `Run` copies `HaltReport` into `Result`, according to the review and the field docs.
- **Tests:** both changed tests failed with their code broken.

I made no tool calls and created no throwaway repository.
