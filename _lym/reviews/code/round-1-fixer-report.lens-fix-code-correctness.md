```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (fix-code-correctness lens).

One finding.

**LOW**: `RunDraftError` can name a way forward that is refused, on the new seam path (`internal/boardengine/runlock.go`, `checkRunDrafts` and `Error`; `internal/hubboard/rununfinished.go`).
- **Input:** the board entry reads `done`, the task has landed, and batten's status file is still `running` or `blocked` (teardown rows not finished, or stuck). A user runs `set-status` to `draft`.
- **Result:** `IsRunStatus("done")` is false and `runUnfinished` is true, so the write is refused with `entry "x" has a run (status "done")`. The message offers a pause or `lym batten cancel`.
- **Problem:** cancel refuses a landed run. The evidence is the comment at `internal/battencli/cancel.go:96`, "only a landed run or one another machine owns is refused", which I saw only as a search hit.
- **Scope:** the refusal itself follows F3's proposed rule. Only the message's way forward is wrong, and only in this narrow window.

No other wrong result, broken caller or vacuous test:
- The F1 test and the F3 row were both seen to fail with their code broken.
- On F4, `seeded && err != nil` is reached only by a failed write after the claim, and a re-run takes the same claim.
- `checkRunDrafts` has one caller, and it was updated.
- The status path at the prime matches the one batten writes.

The F3 row injects its own `RunUnfinished`, so no test I saw covers `hubboard`'s `runUnfinished` or its wiring in `setLayoutSeams`. That is a coverage note, not a finding against an added test.

Extra tool calls:
- One `grep` of `internal/shedrun/paths.go` and `internal/lymcwd`, to check that the prime location resolves to the same run directory batten uses, since neither function body was in context.
