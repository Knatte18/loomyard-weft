```yaml
lens: coverage
outcome: reported
```

Task: coverage lens over the Board and Cost plan, checking which decisions, criteria and critical branches no planned test reaches.

1. **MEDIUM. Card 4 "Answers", card 6 "Where each deleted test goes" (D12).** No planned test reaches the branch for a write that landed when the board cannot be read afterwards.
   - This fault has occurred before: `docs/research/bug-hunt-fabric.md:48` files `boardserve-refuses-landed-write`, "The board server answers 422 for a write that landed when its re-read of the board fails."
   - A wrong answer here makes the operator send a landed write again.
   - Card 4 states a 200 answer for it, but neither `TestBoardWrites` nor `TestViewBoard_AppliesEachWriteKind` has a row for it.
   - Card 6 drops `WriteThatLandedWithNoEntryToAnswerAnswersSuccessWithAWarning` (`internal/boardserve/server_test.go:358`), the nearest old test, because "the answer is the whole panel". That reason does not cover a failed re-read.
   - Change: add a row to `TestBoardWrites` whose `Hub.OpenBoard` fails on the read after the write.

2. **MEDIUM. Card 4 `upsertFields` (D12).** The new rules that turn a form into fields can silently lose entry data, and the planned tests reach only the `\r\n` rule.
   - Not reached: `type` swaps the type label and keeps the other labels; an absent field is not sent; a present empty field clears.
   - The old server took the labels as one JSON list (`internal/boardserve/write.go:30`, `opFields`), so no carried-over test covers these rules.
   - `TestBoardWrites` lists refusals, the stale rows, the closing row and the unchanged body. The `tier1` test says only that it "edits".
   - A wrong swap would drop area labels from the stored entry.
   - Change: one row that posts `type` on an entry with a type and an area label, and compares the labels, brief and body stored afterwards.

3. **LOW. Card 12 `cost-live` (D14, C5).** The dot uses a near operand.
   - The spec says "A dot marks a run with a live session the figure leaves out" (`docs/design/gui/spec.md`, Cost, C5).
   - Card 12 reads it from `HubRun.Running`, which reports that the run's status reads running (`internal/hubview/runs.go:67`), not that a session is live.
   - A run in a Go-only row, such as a gate, would show a dot with no session behind it.
   - Change: read session liveness, or state the approximation in the card and in `docs/hub-view.md`.

4. **LOW. Card 13 `cost-run` (D14, C2).** The session rows show "time from start to end", while the spec asks for "role, model, token counts and active time" (`docs/design/gui/spec.md`, C2).
   - `SessionUsageRecord` holds only `Started` and `Ended` (`internal/shedrun/usage.go:98`), so the span is what the data gives.
   - Neither card 13 nor card 14's list of differences from the spec says so.

5. **LOW. Card 2 (scope).** The new package `internal/hubboard` is in neither the record's package list nor the later decision that adds `internal/viewcli`.
   - The import cycle the card describes justifies it, but the overview's `## Shared Decisions` does not record the package or the reason.

Tool calls:
- One shell read of the hub's config directory and `view.yaml`, `shuttleengines.RecordReaders`, the `viewcli` bullet of `PATTERN-cli-cobra.md`, `fileLengthRatchet` and the `TestEndSubject` name. My context held the cards' claims about these, not the sources.
- One shell read of the bug-hunt line on landed writes, the comment on `HubRun.Running` and the session-liveness names in `shuttleengine`. I needed exact lines for findings 1 and 3.
