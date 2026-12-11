```yaml
lens: coverage
outcome: reported
```

Coverage lens: reviewing whether each decision and acceptance criterion has a card and a test that would fail if it broke.

**Findings**

1. MEDIUM — D3, and the stopclass criterion for D2, D3, D8 and D9: no planned test asserts the `reports` flags.
   - The criterion says the broad tier0 table test in `internal/stopclass` pins "the `reports` flags of D2 and D3".
   - Card 9 cites `TestDecide_ActionRows` for D2 and D3 acceptance. Its rows carry verdicts and the unread level only, as the row `{stopclass.ActionSlackOperatorOnly, none, lym, lym, none}` shows (`internal/stopclass/stopclass_test.go:174`). The test has no `reports` column; a grep for "reports" in the file finds no hit.
   - Card 5 adds an `allowed` field and nothing for `reports`.
   - The flags reach a test only indirectly, through the hand-edited overview block in `TestOverviewAutonomyTable_MatchesTheRenderer`, which is in `internal/beamcli`.
   - Fix: card 9, or card 5, adds a `reports` field to the rows of `TestDecide_ActionRows`. The test asserts it against a new export_test accessor, or `ResolveCells`' `Reports` in card 13.

2. MEDIUM — D9, every caller gets the resolved cell: no test reaches an override through the dobby's real reader.
   - Card 8 re-signs `autonomyengine.Deps.Level` and `RoundHeld`, and wires them through `dobbyAutonomy` and `heldRoundReading` (`runAutonomyStamps.reading`).
   - Card 8 says "Beyond `TestAutonomy`'s two rows, no tier0 test widens here". Card 9's module test fakes `Deps.Level` and calls `RoundHeld` directly.
   - So a `heldRoundReading` that passed a level-built reading would ship unseen. An operator's `accept-held@full: held` override would then not hold the run, which lets a run through that the operator narrowed.
   - The loom path is pinned, by card 9's last `TestWiring_RunAutonomyForcesTheRunsKeysOverABeamHub` step. The `goDriverDepsFor` and `driverDepsFor` paths and the dobby path are not.
   - Fix: one assertion in an existing beamcli or dobby wiring test that an override in the Bolt file reaches `heldRoundReading`'s reading. Alternatively, card 8 states why the gap is not critical.

3. LOW — the "Added after Discussion" entry, which drops D5's narrowing text: two lines with the same "only a knock-off reaches them" Slack wording are carried by no card.
   - `internal/dobbyengine/template.yaml:8` says "only a knock-off reaches them". Card 6 edits that file but does not name the line.
   - `docs/overview.md:2362` says "only a knock-off, a stop that waits for the operator, reaches them". Card 16 edits the Autonomy section but does not name the line.
   - Card 16 drops the matching clause from the glossary's full-autonomy line, so these two lines would contradict it.
   - Fix: card 6 rewords the template comment and card 16 rewords the overview line, both to match card 16's glossary line.

4. LOW — D8, a refused override logs a warning: card 8's `cellFailures` warning has no test. It is not critical: it logs only, and the refusal shows in `lym beam autonomy`, which card 13's JSON test pins. Noted for completeness; no change needed.

**Coverage map, items without a finding**
- D1 and D10: cards 15 and 1, held by review.
- D2:
  - Cells: card 9, `TestDecide_ActionRows`.
  - `blocking-escalate` row: card 3.
  - Hooks split: card 4, `TestBouncer_AutoAccept` and `TestBouncer_HardCapAwaitsOperator`.
  - Extra round: `TestEscalationEligible`.
  - Wire: card 9, tier1.
- D7: card 10, `TestAutonomyLevels_ComparedOnlyInStopclass`.
- D8:
  - Lookup: card 7, `TestLookupAutonomyCells`.
  - Write check: card 6. Its seeded row covers "the config check on a file holding one". That check is the post-write check (`internal/configcli/configcli.go:412`), and `lym config` has no `check` verb.
  - Strand guard: card 12, `TestConfigOverRealHub`.
  - Landing notice: card 6, `TestFinalize_ConfigChangeNotice`.
- D9: card 5, `TestDecide_ActionRows`, plus card 11's tier1 steps.
- D11: cards 13 and 14, with their tests.
- D12: card 16, held by review.
- Added entry: card 1. Posting at every level relies on the existing `TestHook` and `TestOutboundRead` rows, which is adequate since no level branch remains.

**Tool calls**
- A grep of `internal/configcli` for a check verb, to learn what D8's "config check" means; my context did not show that code.
- A grep of `internal/configcli` and `internal` for the check verb, plus `stopclass_test.go` for "reports", to confirm whether `TestDecide_ActionRows` asserts the `reports` flags; my context held only line 174 of that test.
