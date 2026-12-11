```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1/F2 change set (commit 9c8f2e083).

Findings whose set I left unchecked: none. I re-ran the search for both sets: F1's search covered the write callers that reach a CLI verb or the web server, and F2's covered the doc comments that list what a report holds.

1. **MEDIUM: two board CLI verbs still drop the render warning (F1's set is not fully covered).**
   - **Changed text:** `internal/boardengine/doc.go`, the line "The writes the board CLI and the web server report on return that warning with the render's cause: the upserts, …, the rename and the prune."
   - **Summary:** two more verbs write through `boardCriticalSection`, and both discard the warning it now returns.
     - `lym board intake import` calls `b.ImportIssue(req)` (`internal/boardcli/intake.go:474`). `ImportIssue` ignores the warning with `result, _, err := b.boardCriticalSection(` (`intake.go:103`).
     - The queue move calls `b.WithWhy(why).MoveInQueue(selector, place)` (`internal/boardcli/cli.go:571`). `MoveInQueue` does the same with `result, _, err :=` (`queue.go:127`).
   - **Evidence:** the review's F1 summary names intake and queue among the writes that drop the warning, and its goal is "every write's return path". The doc line's list leaves both verbs out, and the `boardcli/doc.go` sentence "Those four verbs, `set-deps`, `set-status`, `remove`, `rename` and `prune --apply` add it." does too. So a caller of either verb still gets no `warning` key.
   - **Not a gap:** the other `boardCriticalSection` writers are reached only from loomcli and battencli wiring, which prints no envelope:
     - `MakeSketch` (`loomcli/wiring.go:291`)
     - `StoreDecisionRecord` (`loomcli/discussionrecord.go:30`)
     - `FileRaddle` and `EndRaddleEntry` (`loomcli/raddlewiring.go:245,272`)
     - `EndBeam` (`battencli/cancelcmd.go:441`)

2. **LOW: "the status set" in the new `boardengine/doc.go` line does not say which status write carries the warning.**
   - **Changed text:** "…SetDeps, the status set, the removal…".
   - **Summary:** only `SetStatusReleasingProject` returns the warning. `SetStatus` and `SetRunStatus` still discard it (`board.go`: `_, _, err := b.boardCriticalSection(` and `_, _, err := silent.boardCriticalSection(`), and so does the fronttask `Release` seam, which calls `board.SetStatus`.
   - **Evidence:** `fronttask/hub.go:48` reads `Release: func(slug string) error { return board.SetStatus(slug, nil) }`. A reader of "the status set" would take it to mean every status write.

F2's set is covered: the only doc lines that list a report's contents are `board.go:461` and `:493` (now extended), `:484` (SetDeps) and `recordupsert.go:18`, and all of them name the render warning. The web server's other answer site, `server.go:298-336`, passes along whatever warning `applyWrite` returns, so it agrees with the change.

Tool calls:
- grep for callers of the remaining `boardCriticalSection` writers outside boardengine: my context had the engine sites but not their CLI or other-package callers.
- grep for `siblings it created`, `RenderWarning` and `create, edit or promote` across `internal`: to re-run F2's doc-line set and find leftover twins.
- grep for `warning` in the boardserve files other than `write.go` and `doc.go`, and for README or docs mentions: to check the server's answer path and any docs of the envelope.

I created no throwaway repositories.
