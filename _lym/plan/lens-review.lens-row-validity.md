```yaml
lens: row-validity
outcome: reported
```

Reviewing the planned tests of cards 1–14 through the row-validity lens.

1. **MEDIUM — Card 10, `TestComputeCostByDayAndModel`: the listed helpers cannot build the rows.**
   - `roleSessionText` and `sessionText` both hardcode `"session_id":"s"`. The card skips any session id already counted, so only the first session of the world would count.
   - `roleSessionText` also writes no `started` or `ended`, so every session it makes is undated and lands on no day.
   - The two-day, live-branch-repeats-an-id and before-the-window rows are unreachable through those helpers, and the card names no new or changed one.
   - Evidence: `internal/reportengine#roleSessionText`, `internal/reportengine#sessionText` (`cost_test.go`).
   - Change: declare a helper that takes id, row, model, cost and stamps, or edit `roleSessionText` and its callers.

2. **MEDIUM — Card 11, `TestComputeCostPerRun`: same gap.**
   - `tapestryRun` writes one session, "a", through `sessionText`, with the fixed row `"r"`, no token counts and no stamps.
   - "Sessions in two rows", "the rows' token sums" and rows ordered by first session start cannot come from it.
   - Evidence: `internal/reportengine#tapestryRun`, `internal/reportengine#sessionText`.
   - Change: use the helper from finding 1 with `landedRunWith`, and list both.

3. **MEDIUM — Card 4: the landed-write-with-unreadable-board answer has no test, and that case broke before.**
   - The card prescribes "A board that cannot be read after a landed write answers 200", but none of `TestBoardWrites`' three groups reaches it.
   - Card 6 drops the nearest old row, `WriteThatLandedWithNoEntryToAnswerAnswersSuccessWithAWarning`, on the ground that the answer is the whole panel.
   - The fault was filed as `boardserve-refuses-landed-write` (`docs/research/bug-hunt-fabric.md:48`). A 422 here sends the operator to repeat a write that landed.
   - Change: add a row whose `OpenBoard` fails on the read after the write. It should check for 200, the "landed" text and a changed `board.json`.

4. **MEDIUM — Card 12, card 13 and the decision `board-tests-drive-the-board`: the Cost panel tests hand-build another module's output.**
   - They pass a literal `reportengine.CostReport`. `PATTERN-test-stand-ins` forbids a stand-in for "a repository module's state, records, config or output".
   - The cited precedent does not match: `runsTestRuns` builds `HubRun`, which is `hubview`'s own type (`internal/hubview/runs.go`), not another module's result.
   - Change: let `CostFacts` hold `hubview`'s own view types, mapped in `viewcli`, or produce the report by running `ComputeCost`.

5. **LOW — Card 6: a false claim about where `ShutdownBoundEndsARequestWhoseBodyStalls` goes.**
   - The card says `hubview`'s `TestRun` covers the lifecycle that stays. Its five subtests are the fresh serve, the dev serve, the failed re-exec, the stop with nothing in flight and the idle back-off. None stalls a request or reaches `ShutdownBound`.
   - `hubview`'s `http.Server` also sets no `ReadTimeout`, where the board server had `ReadBound`. A stalled form body is therefore held until shutdown.
   - Evidence: `internal/hubview/run_test.go` `TestRun`; `internal/hubview/run.go:157`.
   - Change: state the drop and its reason, or add the row.

6. **LOW — Card 6: `TestRefuseBoardVerb`'s passes are not all in the tier1 open test.**
   - `OrchStrandNamePasses` uses `ly:orch`. `TestBoardOpen_StartsTheServerFromThePrimeAndReusesIt` runs with an empty strand name only.
   - No kept test shows that an orch may run `lym board open`.
   - Evidence: `internal/boardcli/serveopts_test.go` `TestRefuseBoardVerb`; `internal/boardcli/serve_linux_integration_test.go` env.
   - Change: run the second open of the tier1 test under an orch strand name, or state the drop.

Tool calls:
- Glyph resolves plus a grep of the test callers, the unknown-subcommand checks and both `TestMain`s: my context lacked whether the cited tests and helpers exist and who else uses the changed fixtures.
- `internal/hubview/run_test.go`: my context lacked the `TestRun` subtests that card 6 relies on.
- `fake_test.go` from line 575, `filelength_test.go`, `RecordReaders` and `runCLI`: my context lacked the bodies of the fakes and helpers the rows run on.
- `cmd/lym/hermeticenv_test.go` and the fault table in `bug-hunt-fabric.md`: my context lacked whether the new `hubview` board tests need a hermetic `TestMain`, and the exact line of the earlier fault.
