```yaml
lens: code-scope
outcome: reported
```

Task: lens code-scope. Trace each change in the diff to a decision, and each decision to the changes that build it.

**Per change → decision (card)**
- Required-seam fact, refusal rule, `fabrickit` `Seam` → D13 (card 1).
- Shed `StatusLastMachine` and `StatusRecorded` → D13 and the added "status codec verdict" entry (card 2).
- Seam setters, installer, `main.go`, `hubforge` once-install, pre-run guard → D13 and the added "process-installed seams" entry (card 3).
- Bytes-returning `OriginRunStatus`, `OriginCodeTip` through the codec, `pairteardown` decode, `originStatusAtTip` moved to `handover.go`, origin-record, beam-mark and remote-only rules → D13, D3 (card 4).
- Failed-push merge, notice, texts and filters → D3, D11 (card 5).
- Lock-holder clause, progress test, loop rule, `readHeads` → D3 (card 6).
- `PushSide`/`JudgePush`, new outcome classes, push-lock seam refusal, PATTERN recorder clause → D2-D5, D13 and the added entries on protected refusals and the push lock (card 7).
- Records-landing loop, branch readings, pair-push seam refusal → D2, D3 and the added push-lock entry (card 8).
- Origin judge, entry classification, way forwards, `remoteRefsLockFetchAllowlist` → D2, D3 (card 9).
- Ended-run rule → D3, D13 (card 10).
- Move order and verdicts, run-lock seam, `uncontainedWriteAllowlist` → D3, D4, D13 (card 11).
- Test moves, `gitkit.CommitOnBare`, `boardkit.BoardFile`, planting-helper file → D6, D12 and the added card 12 entries.
- `testonlycode` allowlist removal, `doc.go` text, `rejectedtakeover` and `boltreplayers` test edits → forced by traced changes.
- Merge `98be3b800`, `--discard-work` carried into core → forced by the parent merge.
- No unrequested scope found.

**Per decision → changes**
- D2: cards 7-10.
- D3: cards 4-11.
- D4: executor use, PATTERN clause, live probe and guards kept in the engine.
- D5: all cards; the departures are findings 3 and 4.
- D6: core rows and the push and reconcile-judge seam tests; the gap is finding 5.
- D7: no result type is freed in this part.
- D9: concern files only. `handover.go` is licensed by card 4, `replay_integration_test.go` by card 12.
- D11: followed.
- D12: card 12; the gap is finding 2.
- D13: cards 1-4 and 9-11. The handover readers stay for part 4, as card 4 and the added entry say.
- Added, push-retry-not-halt waits: a board edge, no code expected.
- Added, `hubforge`/`boardkit`/`envkit` import sets: kept.
- Added, secret-path fact: part 7, no code expected.
- Added, process-installed seams: built.
- Added, test cuts: **not met** (finding 1).
- Added, protected rejection path: built, with both rows.
- Added, push verbs refuse before the push lock: built.
- Added, status codec verdict: built.
- Added, protected leased reset: built, with both rows.
- Added, round-3 plan fixes (two entries): `CommitOnBare` and no `pushkit` are built; the gaps are findings 6 and 7.

**Findings**

1. **MEDIUM, scope.** `internal/fabriccore/*_test.go`, `internal/fabricengine/*_test.go`.
   - The added entry "The restructure cuts fabric's test code" is not built: fabric's test code grows.
   - `fabricengine` plus `fabriccore` is +1997/−1960, net +37. With `fabriccli` and `fabrickit` it is net +195.
   - Another +1241 lines went to `boardengine`. The branch's test code as a whole is about net +1490.
   - The entry says review raises a part whose test code grows or barely shrinks.
   - Evidence: `git diff --numstat` over the review range.

2. **BLOCKING (constraint `PATTERN-test-stand-ins`), design.** `internal/fabricengine/originreads_integration_test.go:~58` and `boltreplayers_integration_test.go:105`.
   - Fabric tests still feed hand-written shed run records, against D12's "no hand-written shed run state".
   - The diff rewrites the literal `{"state":"paused"}`.
   - It also adds a call to `writeStatus`, which writes `{"current_producer":…}` by hand (`originreconcile_integration_test.go:200-206`). Shed's codec now reads that record through the `Recorded` seam.
   - Card 12 asks for the `writeStatus` call, but the pattern says no change adds a stand-in.

3. **LOW, design (D5).** `internal/fabricengine/handover.go:219-229`, `internal/pairteardown/runread.go:129-139`, `internal/fabricengine/originreads.go:~139`.
   - The error text for a status record that does not parse changed.
   - The base said `parse <statusPath> at <tip> in <root>`.
   - `handover.go` now says `parse the status record of <slug> at …`, without the path.
   - `pairteardown` now says `parse the child run record of <slug> on origin`, without path, tip or repository.
   - `OriginCodeTip` now says `read the status record of … : parse the status record: …`.
   - D13 says D5 holds for each caller of the byte readers.

4. **NIT, design (D5).** `internal/fabricengine/pushclassified.go`, `pushJob.sleep`.
   - The trace warnings "push failed in transit, retrying" and "rejected push retried" are now one "push failed, retrying".
   - The `attempt` field is gone.

5. **LOW, scope (D6).** `internal/fabricengine/originreconcileended.go:105-147`.
   - The ended-teardown flow, a seam-call action whose report feeds the next answer, has no tier1 seam test that asserts the snapshot its phases read.
   - Its phases and action kinds match neither the push test nor the reconcile-judge test.
   - The moved `boardengine` rows assert end state only.

6. **BLOCKING (constraint `PATTERN-test-isolation`), design.** `internal/boardengine/originreconcile_integration_test.go:~136` and `:~496-515`.
   - The moved tests restate shared test support as closures.
   - `entryOf` and `branchOf` copy fabric's helpers of the same names (`originreconcilemoves_integration_test.go:79`, `originreconcile_integration_test.go:173`).
   - `entryOf`, `reconcile`, `publishBoard` and `entry` are also written twice within the new file.
   - The added entry on the round-3 fixes and card 12 say shared support is never restated per package, and that a helper using neither git nor `hubforge` lives in one kit.

7. **LOW, design (added card 12 entry: no scripted replies).** `internal/boardengine/originreconcile_integration_test.go:~698-703`.
   - The `PairMayBeAbsent` row puts a hand-written `Teardown` func, which returns an empty report, in a seam that production fills from `pairteardown`. It does not wrap the real one with `teardownRecorder`.
   - It only fails the test if called, but it is still a scripted seam. By the constraints rule the handler may rank it BLOCKING under `PATTERN-test-stand-ins`.

Outside my lens: `fabriccore/pushside.go` spells `--reset --discard-work` as a literal where the merged parent change used the `DiscardWorkFlag` constant.

Tool calls:
1. A `grep` over `internal/fabricengine` test files for cut-module imports and the shared helper definitions. My context lacked the test files' remaining imports and the bodies of `writeStatus`, `entryOf` and `branchOf`.
