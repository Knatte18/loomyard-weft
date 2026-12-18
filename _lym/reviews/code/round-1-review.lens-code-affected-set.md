```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** Task: find everything outside the touched lines that the diff's changes force, and report each piece the diff leaves wrong.

**Per change, the affected set and whether the diff covers it**

1. **New `gate_retired` key in `roundSnapshot`** (`internal/shedadapters/roundsnapshot.go:38`).
   - Writers: `markGateRetired` (`burlerfix.go:252`), the clear in `Call` (`burlerfix.go:381`), and `recordRoundStart`, which keeps a record that already exists (`burlerreview.go:233-234`). Covered, except for the stale-mark path in F1.
   - Other snapshot writers keep the key through `internal/state`: `bouncerstalemate.go:79` and `recordRerun` at `burlerfix.go:227`. Covered.
   - Readers: `gateRetired` reads it. `roundcontext.go:163,324`, `bouncerverify.go:184` and `bouncerstalemate.go:64,95` never read the new field. Covered.
   - Fixtures that write snapshot JSON (`shedrecipe/entries_burlerhalves_test.go:86,270`, `shedrecipe/entries_bouncer_test.go:1365-1376`, `burlercli/validate_integration_test.go:38`) never carry the key. Because of `omitempty`, a cleared mark is not written. Covered.
   - `PATTERN-tolerant-records` holds: the write goes through `state.UpdateJSON` and adds no `DisallowUnknownFields`.
   - Doc lines: the file header (`roundsnapshot.go:3`), the type doc (`roundsnapshot.go:27-28`) and `doc.go:93` all stay correct.
2. **New hand-on in `Call`: a BudgetExempt Stuck with an empty Path and a new reason string.**
   - The engine routes a BudgetExempt Stuck through OnStuck and skips the budget check (`shedengine/run.go:375,442`).
   - Nothing outside the package matches on the reason string. `StuckCause` is empty, so the sheddriver class lookup (`driverules.go:387-426`) is unaffected.
   - The new branch of the existing test asserts the new reason (`burlerfix_test.go:584`).
   - Docs: the `BurlerFixProducer` type doc, the `Call` doc and `doc.go:150-158` are updated. No stencil, spec or `docs/` page describes the refusal or the gate-failed exit; `docs/overview.md` and `_bolt/_lym/specs` / `stencils` don't mention it. Covered.
3. **The refusal `round N has no accepted review; way forward…`.**
   - Unchanged text. Tests at `burlerfix_test.go:81,137,588` still assert it.
   - The only outside mention is a comment at `burlercli/run.go:216`, which is unaffected. Covered.
4. **`fixedExit` now writes the mark.**
   - Its doc (`burlerfix.go:499`) and `doc.go:156` are updated.
   - The changed-review exit (`errorExit`, `burlerfix.go:485`) and the terminal-gate exit (`haltOnTerminalGate`) write no mark, as their docs say. Covered.
5. **Commit message and change description.**
   - The `Root-Cause:` trailer names the gate-failed exit archiving the round before the budget block. That is a defect the diff touches.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed.
   - No PATTERN changes are declared and no stencil is touched.
   - `summary.md` makes one claim the code does not bear out (F1).

**Findings**

- **F1 — LOW, consistency.** Location: `internal/shedadapters/burlerfix.go:381`; the claim it falsifies sits at `_lym/landing/summary.md:18-19` and `internal/shedadapters/doc.go:156`.
  - Summary: a stale gate-retired mark survives a fans refusal. The change description says the next fix clears the mark when it starts and that a round retired for any other reason is still refused, but the code contradicts both.
  - How it happens:
    1. After a gate-failed exit, the Bouncer's fresh review reuses the same round number.
    2. `recordRoundStart` keeps the existing snapshot (`burlerreview.go:233-234`), so `GateRetired=true` carries into the newly accepted round.
    3. On a `requiresFans` row with no recorded fan names, the unrecorded-fans refusal archives the whole round and returns an error (`burlerfix.go:372-377`). This happens before the clear at `burlerfix.go:381`.
    4. The row's next call (a resume) then finds no accepted review but still finds the mark. It hands on BudgetExempt (`burlerfix.go:342-347`) instead of refusing with the goto way forward.
  - Proposed fix: clear `GateRetired` once the round's accepted review is confirmed, that is right after the check at `burlerfix.go:341-350` and before the `requiresFans` read and `probeLiveFix`. Or clear it inside the unrecorded-fans refusal branch before it archives.

**Not raised**
- The `two-way` door in `summary.md`: the diff adds a tracked record key. An older binary keeps and ignores it under `PATTERN-tolerant-records`, so reverting leaves only an inert key. Not a finding.

**Tool calls**
1. Grepped for snapshot-key and refusal-text readers, docs and specs. My context lacked the readers outside the four diffed files.
2. Grepped `doc.go`, `round.go`, `roundcontext.go` and the other `readRoundSnapshot` callers, plus `docs/` mentions. My context lacked the reader sites and the overview doc.
3. Grepped `docs/overview.md` and the `_bolt` specs and stencils for fix-row descriptions. My context lacked whether any doc describes the refusal or the gate-failed exit.
4. Grepped the snapshot-JSON fixtures in `shedrecipe` and `burlercli` tests and the uses of the refusal text in tests. My context lacked the fixtures that byte-compare the record.

No throwaway repository was created.
