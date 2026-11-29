```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

**Decisions walked:**
- **D1:** a replay world for `conflict-resolved` under the real runner, the Claude engine from `shuttleengines` and reed over `NewOver`. Purpose met.
- **D2:** an Edit tool call in `fixer-fixed`: a worktree write, then a PostToolUse hook (`hook-edit`), then the Stop hook. **Broken:** the two effects can replay in the wrong order (F-W2).
- **D3:** a replayed `hook-edit` invocation stamping its edit record. **Broken:** the stamp-time variable never reaches this stamp (F-W1).
- **D4:** a replayed Stop event and the turn-end transcript read that follows it. **Broken:** same ordering gap as D2 (F-W2). The run-id and project-directory bindings hold.
- **D5:** a replayed after-edit hook through `sh`, with `PATH` first on the world's `lym`. Held. `hook-edit` needs no hub and reads no config (`internal/shuttlecli/cli.go:84`, `hookedit.go:31`), so the unset cwd does not matter for it.
- **D6:** the `fixer-spent` recording in `internal/landingshed`, replayed in a queue row. **Broken:** the report file name differs between the two (F-W3).
- **D7:**
  - `ACulpritLeaderWhoseFixPassesLandsAlone` over `fixer-fixed`: gate file edit, commit, report, gate pass. Met once the report path matches (F-W3).
  - `ARunWithAFixerChangeLeadsNoBatch` over `fix-review-rejected` with `FinalizeFixReviewRounds` at 1: rejection, then the review-capped halt (`finalize.go:1471`). Met, but its fixture is not the scenario's (F-W4).
  - `AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch` with the scenario's gate: the batch gate still fails and the branch stays unmoved. Held.
  - `requireHeld` in `TestFinalizeQueue_ActsOnItsOutcome` over the world with no recording: an unexpected session fails the test at cleanup. Held.
- **D8, D9:** doc edits and a board note; no mechanism to run.

**Findings:**

- **F-W1** — MEDIUM, design, `_lym/discussion/decision-record.md:106` (also :140–142 and :173–174)
  - summary: The after-edit hook's stamp never takes the replay clock. D3's stamp-time variable covers only the events recording command's `date`, but `lym shuttle hook-edit` stamps each edit record with `Claude.now`, which is `time.Now` in the child `lym`. The edit-loop watch then folds wall-clock stamps against `run.clock.Now()`, the replay clock. So D3's claim that the variable feeds "the edit-loop watch" is false, and D4's single time base does not cover edit records.
  - evidence: `internal/shuttleengine/claudeengine/editrecord.go:69`; `claudeengine/claudeengine.go:71,79` (`now: time.Now`); `internal/shuttlecli/hookedit.go:48-56`; `internal/shuttleengine/editloop.go:167`; `claudeengine/settings.go:478` (the only `date` stamp).
  - fix: Extend D3's stamp-time seam to `RecordEdit`'s stamp: the engine reads the same variable when it is set. Or state as D4's bound that edit records are stamped in wall time during replay, and say what the edit-loop watch reads then.

- **F-W2** — MEDIUM, design, `_lym/discussion/decision-record.md:80-81`
  - summary: Nothing fixes the order of effects that fall into one snapshot. The capture step is a shell hook writing a file, so the test-process recorder can only see it at its next snapshot, and "a snapshot at each captured hook invocation" falls back onto the tmux-call snapshots. A worktree or transcript write and a hook invocation between the same two tmux calls then get the same offset and the same following call, and D2 and D4 do not say which fires first. Case: the Stop hook fires before the turn's last transcript write. The wait loop reads the turn end, then reads a stale transcript, so its turn-end readings differ from the recorded ones and D1's criterion fails. The same order decides whether `RecordEdit` hashes the new content, the old content or a missing file.
  - evidence: `internal/shuttleengine/claudeengine/editrecord.go:62` (content hash read at hook time); `claudeengine/prober.go:87-95` and `:101-117` (transcript read through the payload's `transcript_path`); D4 at decision-record.md:171.
  - fix: State in D2 how each captured hook gets its position: for example, the capture step's file carries its own time and a sequence number, and the recorder orders effects by those. Then state in D4 the order effects at one position fire in, such as provider and worktree writes before the hook that follows them, with the bound this leaves.

- **F-W3** — MEDIUM, design, `_lym/discussion/decision-record.md:229-232`
  - summary: The scenario fixture leaves out the row name that the replayed report path carries. Fixer and fix-review reports sit at `ScratchDir/&lt;row&gt;-fixer-report.md` and `ScratchDir/&lt;row&gt;-fix-review.md`. Bindings replace only the scratch-directory root, so a `tier3` recording in `internal/landingshed` made under a row other than `Finalize`, or with its own report path, replays its report to a file the queue's Finalize row never reads. The real fixer judge then halts with no report: `fixer-spent` rows pin the no-report end in place of the spent end D7 claims, and `fixer-fixed` never reaches its gate. A fix review re-prompts on the missing report, and that re-prompt is a tmux call the recording does not hold.
  - evidence: `internal/landingshed/fixreview.go:194-195`, `:218-223`; `internal/landingshed/fixerrun.go:337-339` (`fixerEndNoReport`).
  - fix: Add to D6's fixture definition the row each landingshed scenario runs under (`Finalize`, which the queue rows use) and the report file names that follow from it, so the recording test and every replaying test build the same report paths.

- **F-W4** — LOW, consistency, `_lym/discussion/decision-record.md:260-265`
  - summary: The fix-review rows keep their own fixer change, the work commit `recordFixerChange` records. D6 says every replaying test builds the scenario's fixture, which for `fix-review-rejected` is a change that deletes a test's assertion. Replay still runs, since prompt content is not matched, but the rows contradict D6's one-fixture rule.
  - evidence: `internal/loomcli/finalize_queue_integration_test.go` (`recordFixerChange`, `ARunWithAFixerChangeLeadsNoBatch`); D6 at decision-record.md:229-230.
  - fix: Either have the fix-review rows build the scenario's fixer change, or narrow D6's one-fixture sentence to the fields a replay depends on and state that a row may keep its own change.

**Tool calls:**
1. `finalize_queue_integration_test.go:1920-1945`, `landingshed/fixerrun.go:284-345` and the grep for `EditHookVerb`: my context lacked the explicit-shuttle row, the fixer's report and gate judge, and the `hook-edit` verb's site.
2. `internal/shuttlecli/hookedit.go:1-80` and `cli.go:70-110`: my context lacked whether `hook-edit` resolves a hub from its cwd and which engine clock it stamps with.
