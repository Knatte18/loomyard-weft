```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches.

**Affected sets**

1. **Price rows** (`pricing.go`)
   - Set: `PriceMessage`, reached through `pricerAdapter` and `tallyTranscript`; `pricing_test.go`; the source comment; example ids in the `shuttlecli/open.go` and `run.go` help.
   - Covered. The example ids stay valid. No other per-model price table turned up in what I read.
2. **`CostReport.Warnings` and the JSON key `warnings`**
   - Covered: `reportcli/cost.go` and its Long text, the `reportcli/doc.go` key list, `RenderCostMarkdown`, `reportengine/doc.go`, `cost_test.go`. The raddle stencil runs the JSON form and names no keys, so it needs no change.
   - `viewcli/costs.go` does not read `Warnings`. It shows unknown costs per model with a reason of its own.
   - Not covered: the cost report description in `docs/overview.md` (F2). The warning text also disagrees with the reasons the hub view and its doc give (F1).
3. **`RunState.SessionStartedAt`** (`run.json`, optional)
   - Writers: `launch` and `relaunchUnderAccount`. `relaunchForReprompt` always resumes in the same run, so keeping the field is right.
   - Readers: `sessionStart` and `resumedSessionStart`.
   - `CreatedAt` readers (`carryover.go:163`, `runoutputs.go:65,70`, `activity.go:250`, `Result.StartedAt`) keep the run's own time. Covered.
   - `TestRunState_RoundTrip` sets only some fields, so nothing is forced there.
4. **`SessionEnd.StartedAt` now means the session's first start**
   - Covered: `RecordSessionUsage`, `recordSessionSpan`, `claude-accounts.md`, and the `shuttleengine/doc.go` text. Row and session ordering in `costruns.go` is still correct, and by-day costs use the end stamp first.
   - Not covered: the cost report's hours fallback (F3).
5. **Webster's hub runner tracks sessions**
   - Covered: `webstercli/doc.go`, `claude-accounts.md`. `PATTERN-run-records` still holds, since the write goes through the same usage writer. Webster's specs carry `RowName` and `Role`. `shedadapters` does not depend on `webstercli`, so there is no import cycle.
6. **Rule documents and commits**
   - My directive declares no PATTERN changes, and none of the entries I read is made stale.
   - All four commits carry a `Root-Cause:` trailer naming the defect they fix. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and I saw no need for one.
   - No stencil changed.

**Findings**

**F1. MEDIUM, design. `internal/reportengine/costsplit.go:104`**
- Summary: the warning tells the reader to check the price table for every unpriced model, which is wrong advice for a model whose engine has no pricer.
- Evidence:
  - `codexengine/doc.go:42` says "Codex implements no MessagePricer, so its dollar cost stays unknown."
  - Every landed Codex session therefore yields a standing warning to "check that the price table holds the model", and no price row can clear it.
  - The hub view separates the two causes (`viewcli/costs.go:29-30`, "no pricer" and "not in the price table"), and so does `docs/hub-view.md` under "Costs".
  - The help text at `reportcli/cost.go:42-43` ("most often means the price table lacks a new model") has the same slant.
- Fix: name both causes in the message, for example "its engine prices no message, or the price table lacks the model". Say the same in the Long text and in the added line of `reportengine/doc.go`.

**F2. LOW, consistency. `docs/overview.md:1218-1222`**
- Summary: the overview's description of the cost report covers the cells, the splits and the fork roles, but not the new warning.
- Evidence: `docs/overview.md:1218-1222`. The diff updated the matching text in `reportcli/doc.go` and `reportengine/doc.go` only.
- Fix: after the line on the split by role and model, add one sentence saying that each model with sessions of unknown cost gives a warning.

**F3. LOW, consistency. `internal/reportengine/cost.go` (`ComputeCost` doc, `priceRun`, `sessionSpans`)**
- Summary: the longer span also changes the cost report's hours, and neither the report's docs nor the change description says so.
- Evidence:
  - A run the timing report does not time takes its hours from the union of its sessions' `Started` to `Ended` spans (`priceRun`, `sessionSpans`).
  - `runRecipes` (`runs.go:28`) holds only tapestry, arras, darn and hardener, so a landed run of another recipe takes that path.
  - A session resumed there, such as the sampler's (`samplersession.go:265-268`), now adds the idle gap before its resume to "Mean hours" and the hours fit. Before the change, the time before the resume was missing.
  - `_lym/landing/summary.md` names only the estimate as affected by the gap.
- Fix: keep the behaviour, which the board entry asks for. State in the `ComputeCost` doc and in the change description's design decision that these hours include the gap between an interruption and its resume.

**Tool calls**
1. Searched docs, pattern files, contracts and `doc.go` files for session tracking and `run.json`. My context held only the claude-accounts hits.
2. Searched for readers of `CreatedAt` and of the cost JSON keys, and read the overview's report lines. None of these were in context.
3. Searched the package docs and pattern files for webster and usage text, checked the import direction, and read burlercli's runner wiring. None of these were in context.
4. Read the `PATTERN-run-records` usage section, whose earlier output was truncated, plus the overview's cost paragraph, `TestRunState_RoundTrip`, `runRecipes` and `compareStart`.
5. Searched for `MessagePricer` implementers and the hub view's reason strings, to test the warning's advice against each engine.

I created no throwaway repository.
