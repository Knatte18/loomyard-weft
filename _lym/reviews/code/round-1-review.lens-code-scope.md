```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the board entry or an `Added after Discussion` entry, and each decision to the changes that build it.

**Per change**

1. **C1. New `internal/hubevents` package** (`event.go`, `record.go`, `replayer.go`, `doc.go`, tests, `testmain_test.go`). Traces to G1, G2, G3, G4, G5, G6 and G12, and its `Replayer` to G7.
2. **C2. `lymdirs` constants** `HubEventsDirName` and `HubEventsFileName`. Traces to G1 ("named in internal/lymdirs").
3. **C3. `Bolt.CommitPathsHeld`** (`internal/fabricengine/bolt.go:69-84`). Traces to G2 ("a new fabricengine verb that commits a given path list under a held lock and takes none").
4. **C4. Replay losses in fabricengine.** Covers `Mutations.replayLosses`, `ReplayLoss`, `recordReplayLosses` and `TakeReplayLosses`, plus `logReplay` becoming `reportReplay` and `Bolt.Push` returning `([]ReplayLoss, error)`. Traces to G10 and F22(1). F22 lets the plan writer choose between the return type and the `Mutations` record, and the diff uses both.
5. **C5. `Push` signature callers** (`configcli/hubwide.go`, `hubforge/hub.go`, `boardengine/boltreplay_integration_test.go`, `boardengine/pushreplay_integration_test.go`). Forced by C4.
6. **C6. `report.event_retention_days`** (`reportconfig` `config.go`, `template.yaml`, `doc.go`, `config_test.go`). Traces to G5.
7. **C7. Replayer registration** (`cmd/lym/main.go:182-184`, `testkit/boardkit/boardkit.go`). Traces to G7.
8. **C8. Board-write events** (`boardengine/events.go` `boardWriteDraft`, `changedTaskFields`, `WithWhy`, `eventActor`; the `board.go` write-section append; `SetRunStatus` with `noEvent`; `events_test.go`). Traces to G9.
9. **C9. Loss appends in boardengine** (`AppendReplayLosses` in `PullBolt`, `SetOwners`, `writePushed`, `commitBoardWriteAndPush`, `pushOwnerCommit` on both returns, and `syncBoard`). Traces to G10. These are all four boardengine callers of `PullThenCommitWritten`, plus `syncBoard` and `pushOwnerCommit`.
10. **C10. `beamcli` `pullBolt` with `dobbyActor`.** Traces to G10, with the D8 actor rule `&lt;shortname&gt;:DOBBY` applied to the dobby.
11. **C11. `battencli` `pullBoltForCatchUp` append.** Traces to F22(2).
12. **C12. Optional `why` key** (`payload.go` `whyKey`, `withWhy`, `takeWhy`, legend; the `cli.go` payload declarations, Use tokens and `WithWhy` calls; `payload_test.go`). Traces to G9 ("the optional why payload key").
13. **C13. `intakeClose` takes the board and calls `RecordIntakeClose`** (`boardcli/intake.go`, with the two intake tests updated). Traces to G11; the test edits are forced.
14. **C14. Long help trimmed in `boardcli/cli.go:137-142`, with the sentence moved to `boardcli/doc.go:14-15`.** Forced by C12: the longer `payloadLegend` pushed the root command's Long text past `maxLongBytes` (`cmd/lym/clitree_test.go:169,280-281`). That test's refusal says "move the long page into the package doc", and the diff does exactly that.
15. **C15. Doc updates** (`docs/overview.md` rows, `fabricengine/doc.go`, `boardengine/doc.go` "Event record" section). Forced by C1, C4, C6 and C8.
16. **C16. PATTERN text** (`PATTERN.md` line, `pattern/PATTERN-hub-events.md`, the `PATTERN-sole-parsers.md` list row). Traces to G8.

**Per decision** (the board entry's Goal, Delivers and Exports, then the `Added after Discussion` entries)

- **G1. Package, one JSONL file under Bolt `_lym` named in `lymdirs`, line fields, unknown keys kept.** Built by C1 and C2.
- **G2. Append under a held lock or a 5-second bounded wait, time stamped under the lock, event file committed alone through the new verb.** Built by C1 (`record.go` `Append`, `AppendHeld`, `appendLocking`, `write`) and C3.
- **G3. Git off under `BOARD_SKIP_GIT`.** Built by C1 (`Recorder.SkipGit`), with C8 and C9 passing the skip setting.
- **G4. Bolt pusher started.** Built by C1 (`commit` calls `StartPusher`) and C8 (`eventRecorder`; the write section's `spawnSync`).
- **G5. Pruning past `report.event_retention_days`, default 14, at least 1.** Built by C1 (`prune`) and C6.
- **G6. A failed append logged, never failing its verb.** Built by C1.
- **G7. Replayer registered in `cmd/lym` and boardkit.** Built by C1 and C7.
- **G8. PATTERN-hub-events line and the sole-parsers row.** Built by C16.
- **G9. One event per committed write-section board write, with actor, net change and optional why; intake imports with their outcome; none for `SetRunStatus` or `writePushed` writes.** Built by C8 and C12.
- **G10. Push and PushRecorded losses carried across every retry, appended by every named caller before a failed push's error returns.** Built by C4, C9, C10 and C11.
- **G11. Intake close event with its reason.** Built by C13.
- **G12. Exports: an append for a lock holder and for a non-holder, and a span reader.** Built by C1 (`AppendHeld`, `Append`, `ReadSpan`).
- **F21 (D6 held set).** Built by none. It amends D6, the dobby's held set. This task's Goal delivers only D8 and the named D9 bullets, so F21 is outside this part's scope and its absence is no gap.
- **F22 (losses from a failed push and from the dobby's catch-up pull).** Built by C4, C9 (`syncBoard` and `pushOwnerCommit` append before the error returns) and C11.

**Findings**

None. Every change traces to a goal point or is an edit a traced change forces, and every goal point and F22 is built. No commit carries a `Pattern-Departure:` trailer, and no difference needs one.

**Tool calls**

1. `git show --stat 49e480b81` and a grep for the long-help byte cap. My context lacked whether the help-text removal in C14 was forced by a guard; `cmd/lym/clitree_test.go:167-281` confirmed the cap and its "move into the package doc" way forward.

I created no throwaway repositories.
