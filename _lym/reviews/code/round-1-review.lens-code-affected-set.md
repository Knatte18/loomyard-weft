```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each signature, output or behaviour the diff changes, find everything that reads or asserts it and check it is left right.

**The set, per change**

- **`gitrepo.Repo.FirstParentPathCommits` gains `limit` and `floor`.** Covered.
  - Callers: `committedfile.go:81` and `replay.go` `readEndedHistoryPage`.
  - Tests: every call in `firstparentreads_integration_test.go` is updated, and rows are added for the limit and the floor.
  - The boundary pin in `cmd/lym/gitrepoboundary_test.go:66` lists the method by name, so it is unaffected.
  - The file header of `firstparentreads.go` and PATTERN-gitrepo-client-boundary's "first-parent walk by path" bullet still read true.
- **`fabriccore.EndedSetFacts`: `HistoryRead` becomes `HistoryEnded`, and `Floor` is added.** Covered.
  - A grep over `internal`/`cmd` finds no other user of `HistoryRead` (fabriccore `endedrun_test.go` is updated).
  - `boltpull.go` `endedRuns` and `snapshot.go` `EndedSet` read the struct through `EndedSetNext` only.
  - The rule list in `fabriccore/doc.go:153-156` (ledger tip, then history, the next read) still reads true.
- **The `FieldEndedHistory` meaning changes to a page read.** Covered. Its readers are the cursor fields in `bolt.go:420-421` and `pull.go:314`, both through `readEndedStep`, which owns the page logic.
- **`readEndedSet` gains `floor`.** Covered. All five callers are updated: `bolt.go` `endedByOrigin`, `pull.go:670`, `pushclassified.go:836`, `landing.go:190` and `originreconcilemoves.go:625`.
- **`Bolt.endedByOrigin` gains `twin`.** Covered. Both callers are updated: `boltrealign.go:136` passes `facts.TwinCommit` and `pushclassified.go:1074` passes `""`.
- **`RealignFacts.TwinCommit` is added.** Covered. It is read in `bolt.go:478` and `boltrealign.go:136`, and `boltrealign_test.go` asserts it.
- **`repo.Log` with `PathPrefix` is dropped from fabricengine.** Covered. `LogQuery.PathPrefix` still has production users (`reportengine/batten.go:77`, `raddle.go:159`, `timingwaits.go:147`), so nothing is left dead.
- **Docs.** Covered. No doc outside `docs/research` describes the ended-set walk, and the research reports are measurement records, not claims to keep true.
- **PATTERN entries touched.**
  - PATTERN-gitrepo-client-boundary is covered.
  - PATTERN-fabric-core is not: see the finding below.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.
- **Commit trailers.**
  - No `Pattern-Departure:` or `Loosened-Check:` trailer appears.
  - `Root-Cause:` on `1c700aef` names the go-git whole-history `Log` walk, which the diff removes.
  - The `TestRealignVerdict` rows are widened, not loosened: they gain an assertion and drop none.

**Findings**

1. **BLOCKING · design · `internal/fabricengine/replay.go` `endedWalkFloor` and `readEndedHistoryPage`.** The new decision rules of the ended-set walk sit in fabricengine, interleaved with git reads, instead of in fabriccore as PATTERN-fabric-core requires ("rules only in `fabriccore`…tested at tier0"; "The engine holds no narrow test of one rule").
   - `endedWalkFloor` decides the floor: the twin wins, otherwise the one first parent outside `local`, and empty when there is none or more than one.
   - `readEndedHistoryPage` decides when the history ends (`len(page) < endedHistoryPageSize`) and that the floor's ledger is judged last.
   - The core's `EndedSetFacts.Floor` doc states that contract, but no core code reads `Floor`.
   - No tier0 row, and no test at all, pins the floor choice.
   - Evidence: `replay.go` `endedWalkFloor` (the switch on `parent == "" || slices.Contains(local, parent) || parent == floor`), `readEndedHistoryPage` (`facts.HistoryEnded = len(page) < endedHistoryPageSize … append(facts.History, facts.Floor)`), `fabriccore/endedrun.go:56-59` (the `Floor` doc), and `pattern/PATTERN-fabric-core.md` "Rule: A rule is tested in the core".
   - Fix: give the core the parents of the local commits and the twin as facts, and let it choose the floor (and own the floor-last and page-end rule) with tier0 rows.

No throwaway repository was created.

Tool calls:
1. Grep for `PathPrefix` users and for docs naming the ended set: to see whether dropping `repo.Log` from fabricengine left `LogQuery.PathPrefix` dead, and whether any doc describes the walk. The manifest held neither.
2. Production `PathPrefix:` users and the head of `cmd/lym/gitrepoboundary_test.go`: to confirm `PathPrefix` stays live and that `FirstParentPathCommits` is pinned. The manifest lacked the pin list.
3. Grep of non-research docs and the fabriccore/fabricengine package docs for the ended-set rules: no doc was in the manifest.
4. Read of `internal/fabriccore/doc.go:145-165`: the package-doc passage the grep found, to check it still reads true.
