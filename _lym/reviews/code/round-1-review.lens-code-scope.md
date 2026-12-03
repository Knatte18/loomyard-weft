```yaml
lens: code-scope
outcome: reported
```

I reviewed the code-scope lens: I traced each change in the diff to the amended board entry's goal points and the record's `Added after Discussion` entries.

**Decisions → the changes that build them**
- **G1: `lym report digest` registered in `internal/reportcli/cli.go`.** Built by C4 (`reportcli/digest.go` `digestCommand`, and `report.AddCommand(digestCommand())` in `cli.go`).
- **G2: `--since` takes an RFC 3339 time or a duration back from now, and defaults to 12h.** Built by C4 (`parseDigestSince`, `defaultDigestSpan = 12 * time.Hour`).
- **G3: a summary grouped by entry.** It covers what landed, what runs or stands halted and at which row, what was chosen and why, and what waits for the operator (held runs, severe halts, merge-ready beams and split approvals from the span's Slack posts still open on the board).
  - Built by C2 (`ComputeDigest`, `DigestGroup.add`, `operatorWait`, `digestRun`, `BoardTasks`).
  - C3 (`RenderDigestMarkdown`) renders it.
- **G4: events with no entry form a group of their own.** Built by C2 (the `noEntry` group, `Digest.NoEntry`) and C3 ("Events with no entry").
- **G5: a span older than the retention bound prints what the record holds and where it starts.** Built by C2 (`RecordStart`, `PredatesRecord`) and C3 (the note "The event record starts at …").
- **G6: "Exports: nothing new".** No cross-part export is added; the new exported reportengine symbols are used only by this part's own CLI. Covered, no change needed.
- **Added: Shared hub event kind names.** Built by C1. The block in `internal/hubevents/event.go:37-61` matches `loomyard/.scratch/hub-event-kinds.md` line for line. It sits directly after the block ending with `KindReplayRefused` and before `ActorOperator`, with one blank line on each side.
- **Added: F21 (D6's held set) and F22 (D9's replay losses).** No change builds them.
  - Both amend D6 and D9, which belong to other parts. This entry's goal delivers only D10.
  - They need no change here. Leaving them out is correct, so there is no finding.

**Changes → the decision each traces to**
- **C1** — the kind const block in `internal/hubevents/event.go` → Added "Shared hub event kind names".
- **C2** — `internal/reportengine/digest.go` (types, `BoardTasks`, `ComputeDigest`, `add`, `addWait`, `operatorWait`, `digestRun`) → G3, G4, G5.
- **C3** — `internal/reportengine/digestmarkdown.go` → G3, G4, G5 rendering. Its `--format` selection is part of finding 1 below.
- **C4** — `internal/reportcli/digest.go` and the registration plus `Long` text in `internal/reportcli/cli.go` → G1, G2.
- **C5** — tests: `reportengine/digest_test.go` and the `reportcli/cli_test.go` rows plus `TestParseDigestSince`. Forced by C2 and C4, and they build the record's acceptance criterion for D10.
- **C6** — docs: `docs/overview.md`, `reportcli/doc.go`, `reportengine/doc.go`. Forced, because C2 and C4 would leave each stale.
- **C7** — the `hubevents` import added to `allowedImports` in `reportengine/seam_enforcement_test.go`. Forced by C2's import.
- **Commit 32747bab6** — comment wrapping in the diff's own files. Forced.

**Findings**

1. **Severity: LOW. Class: scope.** Location: `internal/reportcli/digest.go:152` (the `--format` flag, default `formatJSON`).
   - The goal asks for a verb that "prints a short summary" the operator reads on return.
   - The diff adds a `--format json|markdown` flag the entry does not name, and makes JSON the default.
   - So the bare `lym report digest --since 8h` the entry describes prints a JSON envelope, and the readable summary needs `--format markdown`.
   - The flag follows the other report verbs' convention (`internal/reportcli/cli.go:164`), so the flag itself is defensible. The finding is the default: what the entry's bare form prints is not the short summary it asks for.
   - Fix: make markdown the default for `digest`, or record the JSON default as a parent call.
   - Evidence: the goal text in `_lym/discussion/decision-record.md:6` and `:20-22`; diff piece `003-internal-reportcli.diff` lines 152, 200-210, 215.

I found no other unrequested change and no other unbuilt decision.

Tool calls: none. I created no throwaway repository.
