```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced its callers, readers, tests, docs and rule documents, and checked which ones the diff leaves wrong.

**Per change: the affected set, and whether it is covered**

- **Anchor resume** (`resume`, `refuseUnaccountedMoveChanges`, `UnaccountedMoveChanges`, the `BeginAnchorChange` doc):
  - The `BeginAnchorChange` and `resume` docs are updated. Covered.
  - `refuseUnsettledMoveSource` still has its one caller, `start`, and its doc is unchanged and still true. Covered.
  - `restoreMovePathsToHead` still says "The move record ... proves the changes there are the move's own". That now holds behind the new pre-restore refusal. Covered.
  - `runMovePathsRestore` (the rollback path) gets no pre-check. That is correct, since it runs in-process on its own fresh changes. Covered.
  - No other doc or stencil describes the resume order. The grep for "before the clean tree is judged" hits only `anchorchange.go`. Covered.
  - `docs/research/bug-hunt-fabric.md` lists this as a filed fault (`anchor-resume-drops-edits`). Not covered: finding 1.
- **DropLocal re-read and keepArchiveTag** (`requireTipStands`, the `untrackedOnPaths` move, the ratchet, `export_test.go`):
  - The one caller of `DropLocal` is `runDropLocal` (`destroy.go:1777`), which passes the new refusal through. Covered.
  - `untrackedOnPaths` has one caller (`destroy.go:2454`) in the same package. Covered.
  - The `destroy.go` ratchet entry 2957 matches `wc -l`. Covered.
  - The `originreconcilemoves.go` header line is added. Covered.
  - The `export_test.go` header line is updated. Covered.
  - The `fabricengine/doc.go:77` no-op rule now holds for `keepArchiveTag`. Covered.
  - The study lists `droplocal-resets-unread-tip` and `archive-tag-noop-recorded`. Not covered: finding 1.
- **Records pull** (`weftEndedCandidates`):
  - The pull caller, `pull.go:309` → `readWeftEnded`, sets `EndedErr`, and `fabriccore/pull.go:305` stops on it. Covered.
  - The push caller, `weftEndedByOrigin` via `pushclassified.go:984`, returns the error before `replayWeft`. Covered.
  - The removed warning text has no other reader. The two remaining "no run origin ended is set aside" warnings (`bolt.go:487`, `runners.go:437`) are about hub resolution, not the board tip. Covered.
  - The study lists `pull-replays-ended-runs`. Not covered: finding 1.
- **Prune** (`PruneCandidate.DirtyErr`, `judgePruneCandidate`, `applyStalePairProtection`, the `Prune` and `PruneEntries` docs):
  - The docs of `Prune` and `PruneEntries` and the protection comment are updated. Covered.
  - `pruneGroups` reads `judgePruneCandidate`, so a protected candidate is skipped. Covered.
  - `PruneCandidate` is in-memory core data, not a record. Covered.
  - The study lists `prune-failed-probe-reads-clean`. Not covered: finding 1.
- **fabric remove** (`reconcileForRemove`):
  - The `fabriccli/doc.go` Remove section and the function doc are updated. Covered.
  - The caller `remover.run` wraps the error with a re-run way forward. Covered.
  - The study lists `remove-any-error-reads-no-origin`. Not covered: finding 1.
- **PruneLedger** (`ledgerEntryOwesWork`, the re-check under the lock):
  - The `runpusher/doc.go` line and the `TestPruneLedger` doc are updated. Covered.
  - The caller is `beamcli/dobbydeps.go:404`, which only logs or returns. Covered.
  - `settleLevelEntry` keeps the same set, as the summary claims. Covered.
  - The sibling removal `pairteardown.dropPairLedgerEntry` still keeps an entry only for `len(entry.Landings) > 0`. Not covered: finding 2.
  - The study lists `ledger-prune-drops-handovers`. Not covered: finding 1.
- **Commit messages:** each of the six messages matches what its commit does. Each `Root-Cause:` trailer names the defect the commit removes, not a symptom. No `Pattern-Departure:` or `Loosened-Check:` trailer is needed: no test assertion was widened, since the `TestPruneLedger` map only gains rows. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land. Covered.

**Findings**

1. **BLOCKING · design** — `docs/research/bug-hunt-fabric.md:3-10` and its index entry `docs/research/README.md:60`. The diff fixes seven of the study's filed faults: the anchor resume, DropLocal, pull, prune, remove, ledger-prune and archive-tag notes. It does not update the study's preamble, which still reads `status: open` and `outcome: open; nothing has yet acted on the study.`, nor its index entry. `PATTERN-research-preamble` requires that "A change that acts on a study ... updates the report's preamble and its index entry in the same change". `git diff --stat` of the range over `docs`, `PATTERN.md` and `pattern` is empty. Evidence: `pattern/PATTERN-research-preamble.md` (rule list), and `bug-hunt-fabric.md:7-9` and `:39-49`. Fix: set the status to `acted-on` and the outcome to the faults this change fixed, and update the README index entry's outcome to match.
2. **MEDIUM · consistency** — `internal/pairteardown/landingstands.go:103-118`, `dropPairLedgerEntry`. It removes a pair's ledger entry unless `len(entry.Landings) > 0`, the same narrow rule this diff replaces in `PruneLedger` with `ledgerEntryOwesWork`. An entry carrying `HandOvers` or `Dropped` is still deleted when its pair is removed, which is the loss the record names ("The owed hand-over to the other machine is forgotten with no notice"). It happens through a second path the diff leaves on the old predicate, so the two ledger-removal sites now disagree on what an entry owes. Evidence: `landingstands.go:104` ("An entry holding landings is kept") and `:113`; `runpusher/targetreads.go:176-178`. Fix: decide whether pair removal should keep entries that owe hand-overs or dropped landings, as `PruneLedger` now does. If yes, share the predicate. If no, say in `dropPairLedgerEntry`'s doc why a removed pair's hand-overs owe nothing. (This site lies outside the record's literal goal, so the handler may judge it scope.)

I created no throwaway repositories.

Tool calls:
1. Grepped the repository for the changed behaviours' old wording and symbols. The manifest covered no docs outside the diff.
2. Read the matched lines in `runners.go`, `bolt.go`, `dobbydeps.go`, `landingstands.go` and `run.go`, plus the bug-hunt study's preamble and table, to check stale descriptions and the study's state.
3. Read the study's findings table, its README index entry, `dropPairLedgerEntry`, and the diff stat over docs and pattern, to confirm the study is not updated and to check the sibling ledger removal.
4. Read `pattern/PATTERN-research-preamble.md`, the rule behind finding 1, which the manifest had not read.
