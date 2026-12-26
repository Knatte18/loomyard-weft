```yaml
lens: code-affected-set
outcome: reported
```

Task: trace what the diff forces outside its own lines (lens code-affected-set).

**List: per change, the set found**

1. **New signal kind `SessionSignalAskEnd` in the events stream**
   - Covered: the consumers that switch on `Kind` ignore the new kind. These are `gatefixer/strand.go`, `send.go` `unmatchedTurnStart`, `sendsignals.go`, `wait.go` `positionedTurnStarts` and `turnStartedAfterSessionStart`, `sessionread.go`, `waitshadow.go`, `editloop.go` and `activity.go` `newestAPIErrorTurnEnd`.
   - Covered: `activity.go` `eventsFileActivity` and `session.go` `stampEventTimes` key on `Event`, which is false for an ask end.
   - Covered: `wait.go` `sessionGone` reads the last signal. A session end clears every ask, so no ask end is recorded after one in file order.
   - Covered: `dialog.go` folds asks only, and the input box still clears its latch.

2. **`asking` now ends with the call**
   - Covered: `readiness.go`, `viewcli/runs.go`, `tenderengine/stopped.go`, `pairteardown/atquestion.go`, `agentwait.go` and `hibernateengine/watch.go` read the state name, and now get the state the board entry asks for.
   - Covered: the wording in `docs/overview.md` and `docs/hub-view.md:465` still holds.

3. **`SessionSignal.AgentID` and `SessionSignal.Call` on asks**
   - Covered: the field comments, and `signals_test.go`. Codex sets neither, so its asks stay call-less. `shuttleengine/doc.go` covers engines that report no ask end.

4. **Events-file shape: slim ask-end record with the `ask_call` key**
   - Covered: `ParseEvents` skips it, and `signalFromPayload` separates it from a file edit.
   - **Not covered:** the recorded corpus that holds Claude's real hook lines (finding 1).

5. **Hook commands in the settings**
   - Covered: `settings_test.go` and `hookcmd_integration_test.go`. The launch manifest matches only the batching-nudge command under `PostToolUse`, so its proof is unaffected.
   - Not a finding: `testdata/settings-golden.json` lacks the new hooks, but no Go file names it. The last commits touching that name in Go code are `732051198` and `e22526669`.

6. **Hidden verb `hook-ask-end` and capability `AskEndRecorder`**
   - Covered: the `cli.go` skip list and its comment, the `shuttleengines` accessor and its `doc.go`, `docs/overview.md`, and the outside-a-hub test.

7. **Marker file `open-ask`**
   - Covered: one named constant, in the never-tracked run directory. The docs I searched hold no list of run-directory files.

8. **Rule documents**
   - Covered: provider seam, engine parity, tolerant records, lym files and code conventions need no text change.
   - **Not met:** `PATTERN-test-stand-ins` (finding 1).
   - No declared PATTERN changes, no stencil in the diff and no `Pattern-Departure:` trailer. The `Root-Cause:` trailer names the defect the diff removes.

**Findings**

1. **BLOCKING, design:** the diff changes which Claude hook events are read, but leaves the recording of them as it was.
   - **Location:** `internal/shuttleengine/claudeengine/testdata/corpus/hook-capture/events.jsonl` (with `case.yaml`)
   - **Rule:** `pattern/PATTERN-test-stand-ins.md`, "The LLM session", says a change to how an engine "reads an event" "records the affected kinds again through those tests in the same task". The section above it says a stand-in's answers are recorded, "never written by hand".
   - **Evidence, corpus:** it still dates from 2026-10-11, Claude Code 2.1.296. It holds no `PostToolUse`, `PostToolUseFailure` or `PostToolBatch` line and no denied request. Its `states` go from `asking` straight to the turn end, which is the old behaviour.
   - **Evidence, live run:** `_lym/landing/summary.md` says `TestSmokeTurnsHookCapture` was run against a real session, and that the corpus case "was not replaced with this run's recording".
   - **Evidence, tests:** the only lower-tier test of the hook-to-state path builds its payloads by hand (`hookcmd_integration_test.go`, `askEndRows`, steps at lines 592–600). No recorded call end is run through the reader below `tier3`.
   - **Fix:** promote the kept capture (`events.jsonl` and `call-ends.jsonl`) into the corpus case, scrubbed, and update `case.yaml` and the `signals_test.go` expectations. If that evidence is gone, ask the parent for one `tier3` run of that test.

2. **NIT, consistency:** one doc sentence promises more than the fold does.
   - **Location:** `internal/shuttleengine/doc.go:282`
   - **Evidence:** the doc says a session "then reads as it did before the first of them". In `sessionstate.go:203-211` only a turn-end judgment is restored. Any other earlier state, such as idle-fresh or unknown, becomes busy on a turn.
   - **Fix:** say it reads as a running turn, or as the turn end the ask came after.

**Tool calls (5)**
- Searched for the hook verbs, capabilities, `PostToolUse` and the settings golden: my context had no repository-wide list of who names them.
- Read `claudeengine/manifest.go`: it matches hook commands and was not in the manifest of files read.
- Searched docs, contracts, `pattern/` and Go comments for text about asking: only `overview.md` and one study had been searched.
- Checked the golden file's contents, its git history and any run-directory file lists: to tell a stale fixture from an unread one.
- Read `case.yaml` and searched for `hook-capture` and then the golden's readers (two calls): my context held only the corpus events.

That last line covers two calls, so the total is 6. I created no throwaway repository.
