```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case step by step.

**Per function or branch: the case I ran, and the result**

- `ValidatePlan`'s new prologue (`internal/loomshed/gates.go:272-278`):
  - Skip false, record unmerged, one parseable snapshot: the scope is set and the checks run. Correct.
  - `aheadScope` fails: returns `nil, err` before any stage runs. Correct.
  - Skip true on a plan whose `Ahead` was already set: the old scope stays and the exemption still applies. Defect, F2.
- `AheadSnapshotDirs` (`internal/loomshed/aheadscope.go:21-45`):
  - No record: nil. Merged record: nil. Unmerged record with no snapshots directory: `snapshotSlugs` returns nil, so dirs are empty. Unmerged record with one slug: one directory. All correct.
  - Unreadable record or snapshots directory: an error with no way forward. Defect, F3.
- `aheadScope` (`aheadscope.go:50-72`):
  - Absent or empty plan directory: skipped. Correct.
  - Overview malformed: error naming `lym loom goto --to Ahead-Check`. Correct: `aheadCheck.startOver` (`internal/loomshed/aheadcheck.go:327-335`) clears a record that holds a verdict, so the goto takes the snapshots again.
  - `ReadDir` fails with something other than not-exist: error with no way forward. Defect, F3.
- `planparser.AheadCreates` (`internal/planparser/ahead.go:29-65`):
  - Go plan `plan:internal/dep#Widget`: refs gain `internal/dep#Widget`, paths gain `internal/dep`. Correct.
  - `internal/dep/new.go#`: refs and paths both gain it. Correct.
  - Plan with `language: none` and `docs/new.md`: path added, `ParseRef` fails, no ref added. Correct.
  - Rename New side `plan:...#Renamed`: body added. Correct.
  - Empty plans: an empty, non-nil scope. Correct.
- `AheadScope.Creates` and `CreatesPath` (`ahead.go:68-82`):
  - Nil receiver: false. Correct.
  - Self glyph of a created path: true. Correct.
  - Edited ref: false. Correct.
- `checkPathMissing` (`internal/planparser/validate.go:1268`):
  - Nil `Ahead`: unchanged behaviour. Correct.
  - Ahead path present: satisfied, and `rootRelativeGlyphRemedy` sees the same predicate. Correct.
- `Plan.Reparse` (`internal/planparser/overlay.go:98`): keeps `Ahead`. Correct.
- `resolvePass` exclusion (`internal/planglyph/planglyph.go:389-392`):
  - Uses or Edit naming a member the snapshot creates, which resolves not_found: excluded from `statusFindings` and from `missingMemberSiblings`. Correct.
  - Rename Old side naming a member the snapshot creates: still fails earlier, in `CanonicalizeHandles`. Defect, F1.
- `planGatePass` with a not_found member target: skipped as unreadable. Correct.
- `aheadSnapshotsBlock` (`internal/loomengine/plan.go:89-106`):
  - Nil dirs: `""`, so the marker line stays blank and the prompt's bytes are unchanged. Correct.
  - One dir: `setOffParagraph` returns `"\n"+block+"\n"` (`internal/loomengine/prompt.go:10-15`), which keeps the paragraph spacing. Correct.
  - Stencil missing: wrapped error. Correct.
- Wiring (`internal/loomcli/wiring.go:1157-1161`): an error from `AheadSnapshotDirs` fails the table build and carries no way forward (F3).
- Anchor-path helpers in `internal/loomengine/planaheadpaths.go`: the same paths as before. Correct.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/planglyph/planglyph.go:331` and `:389-392`. A Rename pair whose Old side names a member a snapshot plan creates fails the gate with blocking `rename-old-unresolved`.
  - The ahead exclusion is applied only to `statusFindings`, after `CanonicalizeHandles` has run.
  - `renameDeclSource` reports blocking `rename-old-unresolved` for any Old side that does not resolve found (`internal/planglyph/handle.go:97-111`).
  - So such a card still fails the glyph resolve pass while the record is unmerged, against D4 ("Such a ref passes `path-missing` and the glyph resolve pass").
  - Path-missing does pass it (`checkPathMissing` at `validate.go:1298-1301` with `CreatesPath`), so only the resolve half refuses it.
- **F2 — LOW, design.** Location: `internal/loomshed/gates.go:272-278`. `SkipAheadSnapshots` leaves an `Ahead` scope already set on the caller's plan in place, so a reused plan keeps the exemption.
  - With the skip set, the branch is not entered and `plan.Ahead` is never cleared.
  - A caller that validates the same `*Plan` twice, first without the skip and then with it, still gets the exemption on the second run.
  - Today's callers each parse a fresh plan (`gates.go:238`, `internal/loomcli/validate.go:276`), so nothing breaks now. The Export's consumer, the realign step-5 gate run, would be silently exempted if it reuses a plan.
  - Fix: set `plan.Ahead = nil` when skipping.
- **F3 — MEDIUM, design.** Location: `internal/loomshed/aheadscope.go:28-31`, `:36-39` and `:62-64`. These errors surface through the plan gate, `lym loom validate-plan` and the Plan-Write table build, and none names a way forward:
  - an unreadable plan-ahead record;
  - an unlistable snapshots directory;
  - an unreadable snapshot plan directory.

  `PATTERN-refusal-way-forward` and the record's Constraints ("an unreadable snapshot") ask that each such stop name its way forward and that a test reach it. No test reaches these paths. Only the parse-failure path carries the Ahead-Check goto and has a test.

**Tool calls**

1. Read `renameDeclSource` and `setOffParagraph`: needed to trace the Rename Old-side path and the marker spacing, which my context lacked.
2. Grepped Ahead-Check's snapshot handling: needed to check whether the goto way forward re-takes the snapshots.
3. Printed part of `entries_aheadcheck.go` and searched for the Ahead-Check producer: needed for the same question, and found nothing conclusive.
4. Read the `aheadCheck` call and `startOver` doc lines: confirmed that the goto clears the record and takes the snapshots again.
