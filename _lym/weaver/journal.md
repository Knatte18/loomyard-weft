## Batch 01-root-rig, attempt 1

Every root-package fake engine, reed and pane wrapper now lives in internal/shuttleengine/fakes_test.go; look there, not in the per-area test files.
bareEngine hides all optional capabilities: backgroundWakeEngine{bareEngine{e}}, clearlessPasteEngine{bareEngine{slash}, slash},
parserlessPasteEngine{clearlessPasteEngine{...}} (adds back ClearInputSequence through the embedded rig field).
The card gate's cold fixer added commit 76a393046, which wraps two over-long comment lines in fakes_test.go: keep comment lines under 120 characters.

Reads:
- `internal/shuttleengine/fakes_test.go` lines 20-135: fakeReed fields
- `internal/shuttleengine/fakes_test.go` lines 328-545: fakeEngine fields and methods
- `internal/shuttleengine/fakes_test.go` lines 1715-1730: bareEngine, followed by the moved engines, reeds and pane scripts to the end of the file
- `internal/shuttleengine/fixture_test.go`: newFixture, its options and liftClock

## Batch 02-root-gate-rules, attempt 1

The gate decisions now live in internal/shuttleengine/gaterules.go and the waiting turn-end choice in turnendrule.go, each with its table test.
wait.go is 2127 lines, and its ratchet entry in cmd/lym/filelength_test.go matches.
Card 2's gate cold fixer raised the shuttleengine test-count baseline (565 against 558 at the merge base); card 9 still has to meet its own line and test bar.
A card gate does not run the ratchet test: run it by name with lym gate test --tier 0 ./cmd/lym after editing an entry.

Reads:
- `internal/shuttleengine/gaterules_test.go`: TestGateRules: boundary step, held re-prompt bound, entry declaration, states, result problems and recheck spacing
- `internal/shuttleengine/turnendrule_test.go`: TestChooseTurnEnd: every gated, files, recorded and past-bound combination
- `internal/shuttleengine/gate_list_test.go` lines 138-402: TestGateList_FinalArrivalAtFailingPassOnCapEntry, TestGateList_FinalReports and offBeforeLive
- `internal/shuttleengine/gate_terminal_test.go`: the MayHold and Terminal gate tests and gateFindingsPath
- `internal/shuttleengine/waiting_test.go` lines 104-236: the gated waiting turn-end test and the outstanding-background-work table

## Batch 04-root-limit-rule, attempt 1

Root package after card 9: 32618 test lines and 267 top-level tests (wc -l of *_test.go; grep '^func Test', TestMain out).
internal/shuttleengine/flow_test.go holds the four flows; the fork-audit and trust-prompt cases are rows and assertions there.
A spec with ForkSubagents starts only on an engine that declares the forks requirement, so the no-audit row uses
auditlessForkEngine (fakes_test.go), a bareEngine that declares it, where card 5 names bareEngine alone.
fakeReed now takes OnAddStrand, OnStatus, OnRemoveStrand, OnSendKey, StatusErrQueue and AddStrandResults,
in place of the flaky-status, Enter-hook, pausing, status-hook and record-seen reed wrappers.
A run dir seeded under a root must not be named run-ended: that is the run-end stamp file.
testtiming's -out file is overwritten per run; give a before report its own path.

Reads:
- `internal/shuttleengine/flow_test.go`: session, gated, usage-limit and startup flows over the rig
- `internal/shuttleengine/limitrule.go`: limitFacts, limitAsksSwitch and limitActionOf
- `internal/shuttleengine/fakes_test.go` lines 28-60: fakeReed scripted fields and hooks

## Batch 10-claude-rig, attempt 1

claudeengine's line builders and readPaneFixture now live in lines_test.go; look there, not in the per-area test files.
appendEventsLine and promptTurnStartLine stay in corpus_test.go (external package).
Card 11's gate cold fixer raised the claudeengine test-count baseline (396 against 394) for TestSliceReason;
name TestSliceReason (the pure read-slice rule table) in the change description, and card 14 still has to meet its own bar.
TestBatchingNudge keeps SlicedReadOfAnUnchangedFileReadBeforeFires as its sliced-read wiring row.
TestPrepare_WritesArtifactsAndReturnsConsistentLaunch is now the tier0 Prepare flow:
it asserts the settings env, scope, status line and batching hook, the manifest header with its skill-load and nudge items,
the prompt line and the spec's effort.
writeTranscript and writeBgTranscript write the same shape and are left for card 14 to fold.

Reads:
- `internal/shuttleengine/claudeengine/lines_test.go`: the transcript, hook-payload and events line builders and the pane fixture reader
- `internal/shuttleengine/claudeengine/settings_test.go` lines 949-1210: the Prepare flow with its gate-config subtests
- `internal/shuttleengine/claudeengine/manifest_test.go` lines 87-341: TestPrepare_WritesTheManifest and its rows
- `internal/shuttleengine/claudeengine/slicerule_test.go`: TestSliceReason rows

## Batch 13-claude-hook-table, attempt 1

claudeengine after card 14: 17874 test lines and 169 top-level tests (wc -l of *_test.go; grep '^func Test', TestMain out).
The hook, plugin-hook, status-line and env-file tests are one table, TestHookCommands_RunUnderTheirShell in hookcmd_integration_test.go (!windows).
testdata/settings-golden.json and its -update flag are gone.
writeTranscript now returns the path alone and writeBgTranscript is folded into it.
The claudeengine redundancy tables and per-test deletion reasons are in the body of commit "14: claude-cut".
An Edit that writes a line with trailing whitespace can lose it, so build such a fixture line by concatenation.

Reads:
- `internal/shuttleengine/claudeengine/hookcmd_integration_test.go`: the one hook-command table and its row groups
- `internal/shuttleengine/claudeengine/lines_test.go` lines 195-300: the parent, fork and plain transcript writers and the signal and Stop line builders
- `internal/shuttleengine/claudeengine/background_test.go`: the Stop payload outstanding-work table

## Batch 15-codex-rig, attempt 2

Every shared codexengine test helper, helper type and helper var now lives in fixture_test.go; look there, not in the per-area test files.
New() stays in new_test.go, and the pane captures and payload constants stay beside the one test file that reads each.

Reads:
- `internal/shuttleengine/codexengine/fixture_test.go`: the package's one rig: repo and Codex home fixtures, hook runners, guard and manifest lookups, skill and rollout line builders

## Batch 16-codex-slice-rule, attempt 1

The read-slice rule is in codexengine/slicerule.go and the probe's exit mapping in codexengine/sandboxanswer.go, each with its table test.
TestPrepare_Launch is now the tier0 Prepare flow: home links, trust roots, config.toml tables, the manifest and the CLAUDE.md pointer
(each row writes AGENTS.md and CLAUDE.md into the anchor).
It does not assert the project_doc_max_bytes sums, the unread-file cases or the trust record's unknown key,
which card 20 must fold or keep when it judges TestPrepare_ReadiesHome, TestPrepare_WritesTheManifest and TestPrepare_InstructionFiles.
Card 16's gate cold fixer raised the codexengine test-count baseline (103 against 101) for TestSliceReason;
name it in the change description, and card 20 still has to meet its own line and test bar.

Reads:
- `internal/shuttleengine/codexengine/prepare_test.go` lines 30-225: the widened TestPrepare_Launch flow
- `internal/shuttleengine/codexengine/slicerule_test.go`: TestSliceReason rows
- `internal/shuttleengine/codexengine/sandboxanswer_test.go`: TestSandboxProbeAnswer rows

## Batch 19-codex-hook-table, attempt 1

Both cards are committed; the redundancy tables, per-test deletion reasons and Loosened-Check trailers are in the body of "20: codex-cut".
D7's before and after figures for the four packages are in the body of the empty commit "20: codex-cut (fix)" on top of it.
The after call passed (call_id 1797707656019736720-980750, host neve); any later change to the four packages makes it stale.
codexengine after card 20: 4546 test lines, 48 top-level tests, 26 tier1 processes (before 4808, 63, 26).
The comment linter flags a doc-comment line that wraps at a comma; write one sentence per line.

Reads:
- `internal/shuttleengine/codexengine/hookcmd_test.go`: the one tier1 hook-command table and its row builders
- `internal/shuttleengine/codexengine/prepare_test.go`: the Prepare flows: launch and lym home, refusals before writing, subagent terms and first turn
