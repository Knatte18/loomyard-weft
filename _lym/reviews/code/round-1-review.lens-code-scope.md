```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision that asks for it.

## Changes, each traced to a decision

| Change (files) | Traces to |
|---|---|
| The decision-call refusals, entry checks and `--drops-create` checks move into `loomcore/decisionrecord.go` and its test; `decision.go` calls them | D6 (the `decisionWay*` choice) |
| The trailer wording and the history cut move into `loomcore/recordhistory.go`; `recordhistory_test.go` moves with them; `projectrecord.go` calls them | D6 (the record-replace trailer reading) |
| The seed choice and bootstrap pathspec move into `loomcore/seedchoice.go`; `sharedbootstrap.go` calls them; `sharedbootstrap_test.go` loses its rows | D6 (the approve and seed rules) |
| `decision.go` ratchet entry 2154 → 1953 in `cmd/lym/filelength_test.go` | D6, and the Goal's D1 clause |
| `aheadwiring.go`, `events.go`, `driftwiring.go`, `decision_test.go`, `decisionreplace_test.go`, the `bootstrap_test.go` message | Forced by the D6 moves |
| `tented.go` | Forced by the D7 move of `NoLiveDriverRefusal` |
| `recordsfamily_helpers_test.go` takes `upsertBoardEntry`, `writeRunStatus` and `readRunStatus` | Forced by deleting `arrasrecord_integration_test.go` |
| `loomcore/driverstrand.go` + `resume.go` + `start.go`; `gotomove.go` + `gotoresume.go`; `parkwait.go` (both packages); `prepush.go` (both packages) + `pusher.go` | D7 |
| Await, parked-run, pusher and pre-push test cuts and renames | D7, with D9 for the entry points |
| Records and history family cuts; `arrasrecord_integration_test.go` deleted | D6, with D9 |
| `builderCallCap` 324 → 228; `export_test.go` unchanged (each of its five exports has one test user) | D10 |
| `PATTERN-loom-core` line in `PATTERN.md` and `pattern/PATTERN-loom-core.md` | D11 |
| Shortened `PATTERN-tent-git-writes`, `PATTERN-shuttle-provider-seam`, `PATTERN-strand-broker`, `PATTERN-hub-events` lines, and the opening line of `pattern/PATTERN-hub-events.md` | **None** (finding 3) |

## Decisions, each with the changes that build it

| Decision | Built by |
|---|---|
| Goal "Takes" (prior parts landed) | Precondition; nothing to build |
| D6 | The `decisionrecord`, `recordhistory` and `seedchoice` moves, the ratchet entry and the test cuts. `seedRecipe`, `planApprovedReader`, `approveDiscussion` and `seedDiscussedRecord` stay, rightly: they do I/O, or delegate to `SeedChoice` (`decision.go:1772`, `decision.go:824`, `discussionrecord.go:38-85`). The cuts overreach (finding 1). |
| D7 | The `driverstrand`, `gotomove`, `parkwait` and `prepush` moves and the test cuts. The cuts overreach (finding 2). The four tier2 tests are not in the diff, so their steps are unchanged. |
| D8 | Holds: the diff adds no `gitrepo` method and no change to `gitrepoboundary_test.go`. |
| D9 | Applied in the test cuts. |
| D10 | Cap set to 228; exports checked; figures stated in the summary. |
| D11 | Built, but with shortened text (noted at the end, outside this lens). |
| Goal "Exports" | Every new `loomcore` function is called from the `loomcli` file it left. |
| Added after Discussion: arbiter, D8 answers aim 2 | Holds; no change needed. |
| Added after Discussion: arbiter, task A depends on `autonomy-two-levels` | Ordering only; not this diff. |
| Added after Discussion: parent, aim 2 answered by D8 | Holds; no change needed. |
| Added after Discussion: parent, D/E/F wait on `run-machinery-core` and `autonomy-two-levels` | Ordering only; not this diff. |

## Findings

1. **MEDIUM · scope · `internal/loomcli/recordsfamily_pairhub_test.go`** (also `recordsfamily_serial_test.go`, `recordsfamily_beam_test.go`, `historyfamily_beamhub_test.go`)
   - **Summary:** D6 says the records and history families keep every step that needs a real commit, rename detection or a merge base. The diff drops steps of exactly that kind, and no commit or summary line ties any of these drops to D10's over-the-bar allowance.
   - **Steps dropped:**
     - the two archive-rename steps, which assert the A+D pair with `--no-renames`;
     - `RecordsCherryPickInProgressCommitsTheTransition`, a real transition commit (the summary admits no other test pins it);
     - `LockedIndexFailsTheCommit`, a real commit failure;
     - the origin-left-untouched assertions on real commits;
     - the later-mark and halted-pair `MarkBeam` commits;
     - the history rows `AReplaceAfterAnEarlierReplaceIsRead`, `AnEmptySinceHeadAdmitsAnyReplace` and `NoReplaceIsAfterTheTip`, which read real commit order.
   - **Evidence:**
     - D6 in `decision-record.md`.
     - Diff piece 007, lines 232–295, 446–474, 359–375 and 478–496.
     - `recordsfamily_serial_test.go`: `LockedIndexFailsTheCommit`.
     - Diff piece 005, lines 158–162.
     - Commit 1ec1e3c's message cites only the builder cap.
     - Summary figures: records 696 against a bar of 700, history 409 against 500.
   - **Fix:** Restore the real-git steps D6 keeps. Where restoring one puts records over 700 git calls, keep it dropped only with the measured over-bar figure stated in the commit message and the change description, which is D10's licence.

2. **MEDIUM · scope · `internal/loomcli/parkedrun_integration_test.go`** (also `aheadawait_integration_test.go`)
   - **Summary:** D7 keeps "the steps that need a real merge or a real push". The diff drops real-merge steps although await sits at 687 against a bar of 1,000, so the bar did not force the drops.
   - **Steps dropped:**
     - `StuckOnARefusedMergeUnparksHaltsAndMergesOnceTheCauseIsFixed` (a real merge through `callThroughMerge`);
     - `GotoToItsOwnRowThenALandedDependencyMergesTheParent`;
     - `ResumeParkedPassAtAheadAwaitReachesTheMerge` (the only real-merge path with settled set to true);
     - the in-process recapture merge `InThisProcessOnceADetachedStartIsRefusedBreakaway`.
   - **Evidence:**
     - D7 in `decision-record.md`.
     - Diff piece 005, lines 441–507.
     - Diff piece 003, lines 406–486.
     - Summary await figure 687.
   - **Fix:** Restore those real-merge steps, keeping the family at or under 1,000 git calls.

3. **MEDIUM · scope · `PATTERN.md:35,53,64,72`** (also `pattern/PATTERN-hub-events.md:3`)
   - **Summary:** The diff rewrites four PATTERN entries that no decision names, and no commit carries a `Pattern-Departure:` trailer. One rewrite narrows a rule: `PATTERN-hub-events` drops "and dobby" from both its overview line and its background's opening line.
   - **Why it happened:** The rewrites make room under the overview headroom line. The overview is 15,558 bytes at HEAD and 15,522 at the base, against a line of 16,384 × 95 / 100 (`internal/pattern/check.go:16-19`). Only the parent can licence changing other entries' rule text to make that room.
   - **Evidence:** Diff piece 001; commit ce4242d's message.
   - **Fix:** Leave the edits in place and defer to the run's parent. Its ruling either accepts the four rewrites or settles another way to fit D11's line.

Outside this lens: the `PATTERN-loom-core` line in `PATTERN.md` is shorter than the declared PATTERN-changes text. That belongs to the code-affected-set lens's declared-PATTERN check.

Tool calls:
1. The PATTERN.md byte sizes at the base and HEAD and the headroom constant, the test users of each `export_test.go` export, where `seedRecipe` and `planApprovedReader` are defined, the commit trailers and the diff's file list. The manifest had no sizes, export users or file list.
2. The bodies of `planApprovedReader`, `seedRecipe`, `approveDiscussion` and `seedDiscussedRecord`, to judge whether D6's approve and seed rules decide over read values. The manifest had greps only.

I created no throwaway repositories.
