```yaml
lens: bound-breaker
outcome: reported
```

I attacked the record's claims about existing code. Four of them break; the rest hold.

**Claims attacked**
- D2, "those replays reach only the session start, stop, paste, status and pane-listing path, so they pin no extraction above": broken (F-a).
- D2, the dead-holder name reclaim lives "inside `strandNameLocked`": broken (F-b).
- D2, the sequence tests are built only from answers the candidate's own tier0 file already scripts, and the strand-window target meets this: broken (F-c).
- Open risks, whether existing answers reach the generation and reclaim reads is unverified: the fact can be settled now (F-d).
- D6, the rewrite-refusal subtest boots a sibling "under such a name": weakened (F-e).
- D6, `TestSmokeCrashRecovery` holds no `llmkit` call: held. The only `llmkit` use, `smoke_resume_test.go:204`, is in `TestSmokeClaudeResumeRecallsCodeword` (:201).
- D6, `smokeReapLaunchCmd` picks the launch line per OS: held (`smoke_test.go:191-196`).
- D6, no reedengine test asserts the foreign pane's pid: held. `spawn_integration_test.go` asserts only the kill-pane argv and the pane's absence.
- D3, `tentedRefusal`, `tentedRemoveRefusal` and `tentedRefusedVerbs` have no reedcli test: held (no `_test.go` names them).
- D4, `fakeStrandOps` is used by the down verb's tier0 test: held (`down_test.go`).
- D5, `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds` reaches no last-pane fate: held (`contract_integration_test.go:564-568`).
- D5, the four named contract tests pin wire behaviours `doc.go` lists: held (`doc.go:244`, `:258`, `:282`, and the display-message bullet).
- D7, `TestSmokeSwitchDeclinesStencilSeedPass` asserts only an empty stderr: held (`smoke_switchseed_test.go:10`).
- D7, `TestWorktreeRootGoneAndHubIsLiveDir` exists: held (`reedcli/watchdog_test.go:322`).
- D4, a key can be registered after reed's first boot: held. `startServer` runs `start-server`, which works on a running server (`tmuxkit.go:151-166`, `PATTERN-test-isolation.md:65`).
- D4, the shared-server conditions: held; they match `PackageServer`'s own doc (`tmuxkit.go:75-77`).
- D6 and Constraints, `clihelp.ExecuteIn` changes no cwd and the guard reads only the file itself: held (`clihelp/exec.go:238`, `cmd/lym/cwdmutation_test.go:36,62-75`).

**Findings**

F-a. LOW, consistency, `_lym/discussion/decision-record.md#D2`
- **Summary:** D2's last rationale sentence says the `tmuxrec` replays pin no D2 extraction. The recordings hold the calls of four of them, and a replay refuses any call it has no answer for.
- **Counterexample:** `testdata/session-start-stop.json` holds `rename-window` (the shell-window fix) and six `list-windows` calls in `strandsMarkerFormat` (the strand-window target). It also holds `default-shell` and `default-command` (`shellOptionArgvs`), plus `status-format[0..3]` and `window-size` (`statusFormatPinArgvs` and `pinGeometryOptionsLocked`).
- **Refusal:** `tmuxrec.go:399-421`, where `answer` falls through to `refuseLocked`.
- **Same section:** the acceptance criterion names "session start, stop, paste and status path" but drops the pane-listing path D2 names. `scenarios_test.go:52-66` calls `ListServerPanes`.

F-b. MEDIUM, consistency, `_lym/discussion/decision-record.md#D2`
- **Summary:** D2 puts the dead-holder reclaim "inside `strandNameLocked`", but it lives in `reclaimDeadNameLocked`.
- **Counterexample:** `strand.go:231-258` (`strandNameLocked`) only resolves a name, numbers it or refuses it, and lists no panes. The reclaim is `strand.go:272-308`, called from `AddStrand` at `strand.go:672`.
- **Risk:** a plan that extracts from the function D2 names finds no reclaim decision there.

F-c. MEDIUM, design, `_lym/discussion/decision-record.md#D2`
- **Summary:** for the strand-window target, the rule "built only from answers today's tier0 fakeTmux tests of the candidate's file already script" cannot be met, and Open risks does not name this candidate.
- **Counterexample:** `windowtarget_test.go:12-29` has one test. It scripts no answer and asserts zero calls.
- **Where the answers are:** the marker listing (`markerListVerb`) is scripted and counted only in tier2 `windowtarget_integration_test.go:130-135`.
- **Reached at tier0 only by default:** `faketmux_test.go:45-47` places every pane in `@0` through the derived session listing.

F-d. MEDIUM, design, `_lym/discussion/decision-record.md#Open risks`
- **Summary:** the risk defers to Plan a fact the code answers today, and it hands Plan a halt ("raised before its extraction").
- **Generation classification:** reached. `generation_test.go:137-155` (`answerGenerations`) scripts `list-sessions` and the `display-message` probe. `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` (`generation_test.go:163-186`) drives `adoptPaneGenerationLocked`, which reaches `classifyRecordedSessionLocked` (`generation.go:201-222`, called at :249).
- **Dead-holder reclaim:** reached at tier0 only on the failed-listing branch, `TestAddStrand_FailedHolderListingIsTheAddsErrorAndTheHolderStays` (`strand_test.go:676`).
- **Reclaim decision rows:** the absent, shell-only, live, hidden and paused holders are driven only by tier2 `TestAddStrand_ReclaimsADeadHoldersName` (`strand_integration_test.go:248`). Those reads also take `paneAge` and engine liveness (`strand.go:292-297`).
- **Fix:** record these answers.

F-e. LOW, design, `_lym/discussion/decision-record.md#D6`
- **Summary:** D6's rewrite-refusal subtest boots a sibling "under such a name", which is one case. The test it replaces holds one row per rewrite class and says a single case cannot stand in for all of them.
- **Counterexample:** `smoke_lifecycle_test.go:300-303` and its rows at :339-340 ("dot is substituted", "backslash is doubled").
- **No tier0 cover for backslash:** `server_test.go:204-205` has only dot and colon rows.
- **Effect:** D7 lists this as a critical fault, and the backslash class could be dropped from it.

**Tool calls** (no throwaway repositories created)
1. The recording's calls, `llmkit` and tented-test use, `fakeStrandOps` users, `smokeReapLaunchCmd`, and switchseed's asserts: to check D2, D3, D4, D6 and D7 claims the manifest did not show.
2. The recording's option pins, the reap test's asserts, and `doc.go`'s contract lines: to test D2's replay claim, D6's pid claim and D5's contract claim.
3. `doc.go:240-295` and `contract_integration_test.go:560-580`: to check the last-pane-fate claim.
4. Where `TestWorktreeRootGoneAndHubIsLiveDir` and the prefix tests live: to check D7's critical list.
5. None further.
