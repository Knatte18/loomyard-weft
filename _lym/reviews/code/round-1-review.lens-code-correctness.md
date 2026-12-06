```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. Trace each function and branch the diff adds or changes through concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `discussionparser.WriteRuling`, record with no section ("## Goal…\n"): the section goes after the last non-blank line, and the trailing newline is kept. Correct.
- `WriteRuling`, empty file: gives `["", "## Rulings", "", block…, ""]`, which parses. Correct.
- `WriteRuling`, section present with one block, new ID: the block is inserted after the last non-blank line before `section.end`. Correct.
- `WriteRuling`, section followed by another H2: the block is inserted before the blank lines that come before the next H2. Correct.
- `WriteRuling`, known ID: the block is spliced in place. Replaying the same ruling writes the same bytes. Correct.
- `WriteRuling`, last non-blank line inside an unclosed fence: the new heading would be fenced, so the re-scan finds no block and refuses. Correct.
- `WriteRuling`, empty ID, ID with a space, blank call, unclosed block, missing file: each refuses and writes nothing. A missing file wraps `ErrNotExist`. Correct.
- `RulingLines`, no section, empty section, two blocks, malformed markers: returns nil, nil, the lines in order, and an error. Correct.
- `dropRulingBlocks` and `IdentityText`, record with trailing blank lines plus two written blocks: they strip back to the original bytes. A writer's line under the section keeps the heading. A malformed set drops nothing. Correct.
- `Citations`, line inside `## Rulings`: skipped up to the next `## ` heading, and a `###` line does not end the section. Correct.
- `ReadArbiterVerdict`: `follow_up: null` gives nil. `{}` is refused. A label-less follow-up is refused. A string `follow_up` (old shape) fails to unmarshal, as the change description states. A label of `" "` or a type label is accepted (see F4).
- `SettleRulings`, no rulings: nil, nil, and `RecordRulings` is not called. Correct.
- `SettleRulings`, two rulings, one with a follow-up: two records and one note. The ID and the slug come from the slug, row, round and finding. Correct.
- `SettleRulings`, the `RecordRulings` error path: the error is returned and no notes come back. The record can be left dirty (see F3).
- `SettleRulings`, two rulings on the same finding in one verdict: both get the same ID and the same follow-up slug, so the second silently overwrites the first (F5).
- `arbiterRulingRecorder`, relaunch on the same day: the record is unchanged and `StageAndCommit` returns committed false with nil error (`gitrepo.go:165-170`). Idempotent. Correct.
- `arbiterRulingRecorder`, the commit fails: the error is returned with the working copy already written (F3).
- `arbiterVerb`, resume with rulings and a deferred note: rulings are recorded first, then the deferred note and the follow-ups are filed in that order. A filing failure gives `FilingFailure`. Correct.
- `seam.Judge`: the same order. The driver files the notes and hands back on failure (`arbitrate.go:191-196`). Correct.
- `boardNoteFiler`, `InTaskProject` with the task in a project, with no project, and with a `GetTask` error: the project is set, omitted, and a wrapped error is returned. Correct. Labels are the type label plus the module labels, so a type label inside `Labels` gives two type labels (F4).
- `FilingFailure`, with and without labels: the module-labels line appears only when there are labels. Correct.
- `decisionRuleVerb`, `--by arbiter`, blank call, a refused caller, a lock error: each refuses before writing. Correct.
- `decisionRuleVerb`, current row is Finalize: `InClosedScope` returns false at or past Finalize (`scopeline.go:39-41`). The refusal then says the run stands "before its first Code-Review round". That is misreported (F1).
- `decisionRuleVerb`, no status file (found false): the refusal reads "the run stands at , before…" (F1).
- `decisionRuleVerb`, `WriteRuling` refuses a malformed marker set: the way forward is `decisionWayFabricCommit`, "run lym fabric commit to commit the record", although nothing was written (F2).
- `decisionRuleVerb`, `--finding " D2"`: `rulingID` hashes the untrimmed finding while `Ruling.Finding` is trimmed. Repeating the call with `"D2"` adds a second block instead of rewriting the first (F6).
- `decisionRuleVerb`, the commit fails: the record is written and `decisionWayFabricCommit` is the right way forward. Correct.
- `rulingsSection`, record missing, no blocks, blocks, malformed: "", "", the section, and an error. Correct.
- `completeSummary`, `Rulings` nil, returning "", returning a section, returning an error: no change, no change, the section appended after the regression check, and a wrapped error. Correct.

**Findings**

- **F1.** LOW, design. `internal/loomcli/ruling.go:105-106` (`decisionRuleVerb`, open-scope refusal). At Finalize, or with no status file, `scopeClosed` answers false. The refusal still says "the run stands at &lt;row&gt;, before its first Code-Review round". At Finalize that is false, and with no status the row is empty. Evidence: `internal/loomrecipe/scopeline.go:39-41`, and `ruling.go`'s refusal text.
- **F2.** LOW, design. `internal/loomcli/ruling.go:118-121` (`decisionRuleVerb`, write error). A `WriteRuling` refusal other than a missing record, such as a malformed `## Rulings` marker set, gets the way forward `decisionWayFabricCommit`. That tells the caller to commit a record that was never written. Evidence: `ruling.go` error branch, and `decision.go:106`.
- **F3.** LOW, design. `internal/loomcli/ruling.go:34-41` (`writeRulings`, inside `arbiterRulingRecorder`). If the second `WriteRuling` or the commit fails, the earlier blocks stay in the record's working copy, uncommitted, after the lock is released. `Judge` then returns an error. If no re-Judge follows, a later commit of the record or discussion directory sweeps them in under another message. Examples are the carry-over commit or `commitRunRecord`. Evidence: `ruling.go writeRulings`, `wiring.go:604-616`, `decision.go:1824`.
- **F4.** LOW, design. `internal/loomengine/arbiter.go:261` (`ReadArbiterVerdict`, follow-up check). The check accepts a blank label and a type label in `follow_up.labels`. `boardNoteFiler` then files `[enhancement, &lt;type label&gt;]`, which the board refuses, because a note takes exactly one type label. The run is handed back after its rulings were already recorded. The verdict reader is the boundary that should refuse it. Evidence: `arbiter.go:261`, and `drivewiring.go:199-200` in the diff.
- **F5.** NIT, design. `internal/shedarbiter/rulings.go:133-145` (`SettleRulings`). Two rulings on one finding in one verdict share one ID and one follow-up slug, so the second silently replaces the first block and note. No refusal names the duplicate. Evidence: `rulings.go` key and ID derivation, and `ReadArbiterVerdict`, which has no duplicate-finding check.
- **F6.** NIT, design. `internal/loomcli/ruling.go:113-115` (`decisionRuleVerb`, `rulingID`). The ID is hashed from the untrimmed `in.finding`, while the stored `Finding` is trimmed. Two calls that differ only in whitespace around `--finding` write two blocks instead of rewriting one. Evidence: the `ruling` literal in `ruling.go`.

**Tool calls**

1. Read `withSection` (`finalize_pr.go`), `sanitizeCarryOverField`, `dropBlankAbove`, the `decisionDeps` construction and `gitrepo.StageAndCommit`. My context held only their names, and I needed their bodies to trace the empty-section, sanitize, blank-drop and no-op-commit cases.
2. Read the Judge flow in `shedarbiter/seam.go`, the `commit`, `now` and `scopeClosed` deps in `decision.go`, and the note filing in `sheddriver/arbitrate.go`. I needed the failure path after `SettleRulings`, and the driver's handling of filing errors.

I created no throwaway repositories.
