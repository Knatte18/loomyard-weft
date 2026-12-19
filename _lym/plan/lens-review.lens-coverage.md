```yaml
lens: coverage
outcome: reported
```

Task: coverage review of the plan, covering every decision and criterion, the card and test that carry each, and the critical branches.

**Findings**

1. MEDIUM, D6 Kept (pattern-named homes) and card 9. D6 keeps under its own name every test a `pattern/*.md` background names as the home of a rule. Card 9 keeps only the six D6 lists by example, and its step 6 rewrites the test names in `pattern/PATTERN-reed-panes.md`, which assumes those tests can go. But that background names its pinning tests as homes of its rules:
   - `pattern/PATTERN-reed-panes.md:136-137` ("The tests that pin it live in `internal/shuttleengine`") names `TestRun_Interrupt_PlaysEscape`, `TestRunner_InterruptRestoring`, `TestGuardedPickerClose`, `TestGate_RepromptOverPicker`, `TestDismissPicker_Guards` and `TestRunner_Inject_RefusesAnyInterruptKey`.
   - `pattern/PATTERN-reed-panes.md:186` names `TestStartup_LoadTurnAPIError` under "Enforcement".

   Fix: card 9's keep list names all seven, and step 6 drops `PATTERN-reed-panes.md` (D8 only needs edits for removed names).

2. MEDIUM, D5 session flow and card 5. The flow chain cannot be built as written. `internal/shuttleengine#Runner.StartSession` is `func (r *Runner) StartSession(spec Spec) (OpenResult, error)`, and `OpenResult`'s doc says it "identifies the strand and session of an interactive session opened with no prompt". It yields no `*Run`, so the card's `Run.Send`, `Run.Wait`, `Run.SessionState` and `Run.Stop` have no handle to act on. Fix: start the flow with `Runner.Start` (`func (r *Runner) Start(spec Spec) (*Run, error)`). Otherwise the D5 criterion (start, send, wait to a turn end, read state, stop) has no planned test that reaches it.

3. MEDIUM, D2 slice rules and cards 11 and 16. Both cards move every slice row of `TestBatchingNudge` but one into `TestSliceReason`. Some of those rows reach branches outside `sliceReason`, and no `sliceFacts` row can express them:
   - Claude: `SlicedReadByLimitAloneFires` and `SlicedReadByOffsetPastTheFirstLineAloneFires` reach `input.sliced()`. `ReadSliceSwitchedOffIsSilent` reaches the `settings.ReadSlice` switch, and `LookupChainOutranksReadSlice` the breach order, both in `internal/shuttleengine/claudeengine#judgeBatching` (batchingnudge.go:476-494).
   - Codex: `LineRangeReadWaitsForItsItem` reaches `awaitRollout`'s item wait (batchingnudge.go:473-502), and `ReadSliceSwitchedOffIsSilent` reaches the switch outside `sliceBreach`.

   Moving them loses those branches' only tests. Fix: both cards keep in `TestBatchingNudge` the rows that reach `judgeBatching`, `sliced()` or `awaitRollout`, and move only the rows that decide count, modification time, recorded item or path.

4. MEDIUM, D4 (the parent's recorded F1) and card 1. F1 says each hider embeds only the `Engine` interface, so that the branches for a missing fork audit, running-turn reading and setup guide stay reachable.
   - Card 1 keeps `parserlessPasteEngine` and `clearlessPasteEngine` as hiders. Both embed `Engine`, `TextPaster` and `InputBoxReader` (session_test.go:600-619), against F1.
   - No card plans a kept row or flow that wraps an engine in `bareEngine` and reaches a missing-capability branch, such as `ForkAuditor` at wait.go:2067 or `SetupScreenGuide` at startupsetup.go:57. Card 9 may then delete every test of those branches.

   Fix: name a flow row (card 5 or 8) driven over `bareEngine` that asserts a missing-capability outcome, and make the hiders follow F1's shape.

5. LOW, D4 criterion and card 1. Card 1's move set leaves out several scripted pane and step types declared outside the rig files, which the criterion's "pane wrapper type" may cover:
   - `noInputBoxStep` (gate_noinputbox_test.go:16)
   - `inputBoxAnswer` (run_test.go:1822)
   - `deathScript` and `deathStep` (wait_test.go:503-514)
   - `scriptedReplyProbe` (replyhold_test.go:20)
   - `fakeBroker` (brokered_test.go:34)

   Card 9's step 4 checks only fake engines, reeds and pane wrappers. Fix: card 1 states whether each is a pane wrapper and moves those that are.

6. LOW, the overview's Aggregate goal. It says cards 11 to 13 add four `claudeengine` tests, but they create three: `TestSliceReason`, `TestPrepare_WritesSettingsManifestAndLaunch` and `TestHookCommands_RunUnderTheirShell`. The figure the D1 accounting rests on is wrong.

7. LOW, D6 Kept (`tier3` contract tests). Only card 14 names the `tier3` contract tests to keep. Neither the root nor `codexengine` holds a `tier3` test today (grep found none), so this is no gap now. But cards 9 and 20 state no keep rule for one, while D6 keeps them package-wide. Fix: one clause on each.

8. LOW, D7 and card 20. The after figure is the "run's own last" passing whole-package `tier1` call. Card 20 pins it to its own commit, so any later review or fixer change to the four packages makes the stated after figures stale. Fix: card 20 says the call is repeated after any later change to the four packages.

9. LOW, D5 and the cards 9, 14 and 20 runs (outside this lens). The parent-recorded command `go run ./cmd/testtiming -redundancy -tags integration,tmux` names the tmux tier. This session's harness refuses raw tmux-tier go runs, so the coder's run may be refused. The command is the parent's verbatim, so this is a note for the parent, not a plan fix.

Calls made:
- `loom-fragment-test-economy.md`: my lens requires reading it first, and my context lacked it.
- `lym quarry resolve` on the flow entry points, a grep for `tier3` tests in the root and `codexengine`, and `pattern/PATTERN-reed-panes.md:128-140,183-188`: I needed to check that card 5's chain composes, that D6's `tier3` keep applies, and that the background names test homes.
- `lym quarry expand internal/shuttleengine#OpenResult`: I needed to confirm that `StartSession` yields no `*Run`.
