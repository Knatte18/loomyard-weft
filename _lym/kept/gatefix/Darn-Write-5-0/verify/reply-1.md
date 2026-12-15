All failures of the report are fixed in one commit (`fix: name arras.gate_fixer in its load refusal, ...`).
`lym gate test --gate darn-write` ran with 0 failed; `lym loom lint-comments` is clean; the worktree is clean.

## Fixed

- `TestLoadTapestryConfig/malformed_gate_fixer_spec`: `FullKeyName` named the top-level `gate_fixer` key `loom.gate_fixer`.
  It now maps that key to arras (`internal/loomengine/keys.go`), so the refusal names `arras.gate_fixer`.
- `TestLoadTapestryConfig/the_template_loads_and_WithTapestry_applies_every_plan_value`: the want lacked the template's new top-level `gate_fixer`; added `GateFixer: "opus[high]"`.
- `TestFixerTable/Table`: the fixer stencil lost its only mention of `merged_tip` with the parent-align section.
  Restored it as a line of "What to read" in `landing-template-fixer.md`; the test is unchanged.
- `TestTapestryBlocks/rows`: the pre-block fixture `tapestry-rows-before-motif.yaml` lacked Weave's new `guards` gates element; added it.
- `TestResume_DiscussionWriteRespawnsRatherThanReportDoneOffFileExistence` and `TestResume_LiveMatchingRunAttachesInsteadOfRespawning`:
  the runs now reach the real Describe row, which reads git status in a non-repository fixture.
  Both now call `haltAtPRReview`, as the other resume tests already do.
- `TestWebsterRoundCarriesNoGateKey`: the Weave row now carries the `guards` element, which the decision record's Weave decision requires.
  The row strips that element before it builds the implementer, so no gate runs at a turn end.
  The test now ignores exactly that one entry and still requires the drift entry with 3 attempts to be the only other one.
  Left for review: this edits a test's assertion, though only as the decision record demands.

## Left

- `internal/cardverify` `TestRunner/a_raw_line_runs_inside_the_tenter_Confine_returns,...` ("exited 126"):
  neither commit touched `internal/cardverify` or `internal/tenting`.
  The test failed in the report's run but passed in this gate run, so it looks environmental
  (the executable stub exec was refused on the gate host's temp directory).
  No change made.
