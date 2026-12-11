```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. `writeArbiterJSON` now writes through `fsx.AtomicWriteBytes` (`internal/loomengine/arbiter.go:398-409`). This also drops the `os.MkdirAll` and its error text "create arbiter record directory".
   - Writers: `WriteArbiterAttempt`, `WriteArbiterEnvelope` and `WriteArbiterMarker`, called from `shedarbiter/call.go:257,273,363,401,611`. All are covered, since the helper still creates the directory.
   - Readers: `ReadArbiterAttempt`, `ListArbiterAttempts`, `ReadArbiterEnvelope` and `ReadArbiterMarker`, called from `arbiterstop`, `battencli`, `loomcli/checklist.go`, `drivewiring.go`, `circling.go` and `shedarbiter`. All read by path; none holds a handle, watches the file or links to it. Covered.
   - The removed error text: no test or caller asserts it (grep of `internal` and `cmd`). Covered.
   - Mode bits: no test asserts `Perm()` or `Mode()` on these files. Covered.
   - Temp file location: same-directory `CreateTemp` is allowed by `pattern/PATTERN-lym-files.md:129-130`, and the sibling `sheddriver/recordjson.go:22` already does the same. Covered.
   - File length: `arbiter.go` is 424 lines and not on the ratchet. Covered.
   - The `docs/research/bug-hunt-runs.md` study, which files this exact fault. **Not covered**, see F1.
2. The `writeRecord` wiring in `newDecisionDeps` and `restoreRecord` now write through `fsx.AtomicWriteBytes` (`internal/loomcli/decision.go:345,894-897,1797`).
   - Callers: `decision.go:929,937,1627-1628,1685` and `aheadwiring.go:114` reach the same deps. Covered.
   - Fake: the `decisionFake.writeRecord` in `decision_test.go:478` is an independent fake and needs no change. Covered.
   - File length: `decision.go` is 2154 lines, equal to its ratchet entry at `cmd/lym/filelength_test.go:44`. Covered.
   - The same study files this as `decision-record-inplace-write`. **Not covered**, see F1.
3. The `decisionParentUnresolved` doc comment is folded to one line with the same meaning. No set outside it.
4. Commit messages and departures: both commits carry a `Root-Cause:` trailer naming the truncating in-place `os.WriteFile`, which is the defect the diff removes. There is no `Pattern-Departure:` and no `Loosened-Check:` trailer. Covered.
5. Declared PATTERN changes: the directive declares none. Nothing to land.
6. Stencil wording: the diff changes no stencil. Not applicable.

**Findings**

- **F1. BLOCKING, class consistency.** Location: `docs/research/bug-hunt-runs.md:3-10` and `docs/research/README.md:400`.
  - Summary: the diff acts on the `bug-hunt-runs` study but leaves its preamble and index entry stale.
  - The diff fixes two of the study's filed notes: `arbiter-attempt-torn-record` (line 41) and `decision-record-inplace-write`.
  - The preamble still reads `status: open`, with outcome "open; nothing has yet acted on the study." (lines 7-9). The index entry at `README.md:400` is unchanged.
  - `PATTERN-research-preamble` (`pattern/PATTERN-research-preamble.md:18`) requires: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
  - Fix: update the preamble's `status` and `outcome` to record the two fixed notes, and update the index entry's outcome to agree. A partial fix may keep `status: open`, but the outcome must say what acted on the study. Leave the rest of the report as it was.

**Tool calls**

1. Grepped the ratchet, docs, mode assertions and the `lym-files` temp rule: the manifest held no ratchet entry and no doc references.
2. Read the `lym-files` temp-root rule and the ratchet line for `decision.go`: needed to check same-directory `CreateTemp` and the line cap.
3. Grepped for the removed error text and for docs naming `attempt.json`: tests or docs asserting the dropped message were outside the manifest.
4. Read `bug-hunt-runs.md` line 41 and the package docs: the doc hit needed context.
5. Read `bug-hunt-runs.md`'s preamble, the README index reference and the preamble pattern: to check whether the study is indexed and what an act-on requires.
6. Read the preamble pattern's status rules and the index's outcome lines: to state the fix precisely.

I created no throwaway repositories.
