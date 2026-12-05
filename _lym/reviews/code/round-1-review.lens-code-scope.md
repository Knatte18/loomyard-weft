```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, which traces each change in the diff to the Goal points and added entries that ask for it.

**Decisions** (decision record alone: the `## Goal` points, which take D8 and D10 with their added entries):

- **G1, convergence slow orch settles per stop class.** Built by `reportengine/orchsettles.go`, the `OrchSettles` field and call in `report.go`, `markdown.go` `HeadingOrchSettles` and `orchSettleRows`, `reportcli/cli.go`'s `orch_settles` key and `HaltChaseMin` read, and the `weeks_test.go` case.
- **G2, digest wake and batched counts per class.** Built by `reportengine/digest.go` `DigestDelivery` and `digestDeliveries`, the `digestmarkdown.go` section, the `reportcli/digest.go` `deliveries` key, and the `digest_test.go` rows. The acceptance test of one wake and one batched landing is present.
- **G3, actor of each lym-settle event in the digest.** Built by `digest.go` `add`, whose `ClassLymSettle` case lists the event as a choice, and by `DigestEvent.Class`.
- **G4, each flush's event names its reported ids.** Built by `hubevents/importance.go` `ReportFlushWhat` and `ReportFlushIDs`, `dobbyengine/reportflush.go`, and the `reportflush_test.go` assertion.
- **G5, a flag showing important events alone.** Built by `reportcli/digest.go` `--important` and `ComputeDigest`'s `importantOnly`.
- **G6, importance mark derived in hubevents from kind, class and actor.** Built by `hubevents/importance.go` `Important`, with the `agentname` `RoleArbiter`, `RoleTackler` and `RolePiecer` constants it needs.
- **G7, digest.md in the Bolt root, rendered mechanically on every append and replay, committed with the record, last 24h, newest first, grouped by entry, important only, with actor and why.** Built by `hubevents/digestfile.go`, `record.go` (`write` and `commit`), `replayer.go` (`Claims` and `Apply`) and `lymdirs.HubDigestFileName`. It is not built through the README render path; see finding 1.
- **G8, board skip flag holding its reason, settable through `lym board upsert`.** Built by `boardengine/task.go` (`TriageSkip`, `TriageSkipKey`, `normalizeTask`), `store.go` (`UpsertPayloadKeys`, `ListTasksBrief`), `replay.go` `replayFields`, `brieftask.go`, and `boardcli` `cli.go`, `doc.go` and `text.go`, with the tests.
- **G9, triage at full leaves a flagged note out and takes enhancement and feature notes.** Built by `dobbyengine/triage.go` `covered` through `stopclass.Decide`, `NoteView.TriageSkip`, `beamcli/dobbytriage.go`, and the two new `intake_test.go` subtests. The acceptance test is present.
- **Exports** (note field, upsert key, importance function): `Task.TriageSkip`, `TriageSkipKey` and `hubevents.Important` are all present.
- **Added entries for parts this task does not take** (arbiter frame, D5/D6 rulings, D9 triage agent out of scope, D1 piecer, D3 actor naming, D4 hard cap, knock-off term, D5 and D7 stand, D6 chain, D4 to the arbiter and D9 seating): no change, and none is expected here. The Goal's `Takes:` line names D8 and D10 only.
- **Operator entry "Notes full autonomy skips"** → G8 and G9.
- **D8 entry "a rendered digest file"** → G5, G6 and G7. Its dobby-flush render is replaced by the next entry.
- **D8 entry "rendered mechanically"** → G7.

**Changes:**

- **`orchsettles.go`, `report.go`, `markdown.go`, `reportcli/cli.go`** → G1.
- **`readSettles` moved from `timing.go` into `selectRuns` in `runs.go`, with the `fake_test.go` `pathReads` and the `runs_test.go` change (Loosened-Check trailer)** → forced by G1.
- **`digest.go` deliveries, `digestmarkdown.go`, `reportcli/digest.go`, the `DigestEvent` class** → G2, G3 and G5.
- **`importance.go` `Important` and the `agentname` roles** → G6.
- **`importance.go` flush wording and `reportflush.go`** → G4.
- **`digestfile.go`, `record.go`, `replayer.go`, `lymdirs`** → G7.
- **The board's `triage_skip` across `task.go`, `store.go`, `replay.go` and `boardcli`** → G8.
- **`BriefTask` moved to `brieftask.go` and the ratchet entry lowered to 1322** → forced by G8. `store.go` is on the length ratchet and may only shrink.
- **`boardengine` `LabelBug`, `LabelEnhancement` and `LabelFeature`, and `reportengine/landings.go` reusing them** → forced by G9 (triage names the labels), with landings deduplicated under PATTERN-code-conventions' one-named-constant rule.
- **`triage.go` and `beamcli/dobbytriage.go`; the `intake_test.go` off-type note changed to `docs`** → G9, and forced by G9.
- **`docs/overview.md`, the package `doc.go` files, the commit "keep the board upsert help within its byte cap"** → forced by the traced changes.
- No change traces to no decision.

**Findings:**

1. **LOW, scope, `internal/hubevents/record.go:170` and `internal/hubevents/replayer.go:73`.** The D8 "rendered mechanically" entry asks for digest.md "by the same render path" as README.md, but the diff renders it from hubevents' own append and replay paths.
   - The summary gives an import cycle as the reason.
   - That reason only blocks hubevents calling into the board. The board's render path already imports hubevents, and README.md renders on board writes, so a board-side render was possible.
   - The rest of the entry is built: mechanical, on every append and replay, committed with the record.
   - Evidence: `_lym/discussion/decision-record.md` (the "digest.md is rendered mechanically" entry); `_lym/landing/summary.md` (Design decisions, second bullet).

The rest of the trace is clean. One note for the handler: `reportcli/cli.go:146` reads `beam.halt_chase_min` from the prime worktree, while D8's Decisions text says "read in the run's own worktree". The Goal point does not name the worktree, and the record's Decisions section is not the measuring stick here, so this lens raises no finding on it.

I made no tool calls and created no throwaway repository.
