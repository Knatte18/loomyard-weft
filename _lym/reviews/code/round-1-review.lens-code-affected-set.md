```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** I traced what the diff forces outside the lines it touches and found one finding, at MEDIUM.

### Change → affected set → covered?

1. **New `FieldPairOwnOrigin`, `RemoveFacts.OwnOriginRead`/`OwnOnOrigin` and `PairFacts.OwnBySuffix` (`fabriccore/removal.go`), with the reader `originOwnBranch` (`fabricengine/pairbranch.go`, `remove.go:254`).**
   - `RefuseRemoval`'s doc: updated. Covered.
   - `Remove`'s doc at `remove.go:58-59` and `inspectPair`'s doc: updated. Covered.
   - The `TestRefuseRemoval` reader loop handles the new field. Covered.
   - The removal probe `Topology.RemoveRefusal` (`remove.go:542-548`), called by `pairteardown/teardown.go:238`: **not covered** (F1).

2. **`RemoveFacts.ownBranch()` replacing `Pair.OwnBranch` in `ownRecordsBranch`, `removalOwnBranchActions`, `isOwnBranchAction`, `RemovalJob` and `RemovalResult`.**
   - `RemoveResult.OwnBranch` doc (`fabriclayout/verbresults.go:552-556`, "set when a checkout left the pair on another branch") still reads true. Covered.
   - The CLI key `own_branch` (`fabriccli/fabric.go:1094`) passes the value through. Covered.
   - `pairteardown/originseams.go:193` reads only the kept reasons. Covered.
   - `readOwnRecordsTip` (`remove.go:442`) still reads `Pair.OwnBranch`, but it returns early because `OwnSiblingBranch` is false on the suffix path. Covered.
   - The `OwnRecordsTip` field doc (`removal.go:89`) still says "of Pair.OwnBranch", which is still literally what is read. Covered.

3. **Deleted, renamed and merged tests in `internal/fabriccli` and `internal/pairteardown`.**
   - Outside `docs/research/`, no live reference names a removed file or test: no allowlist, no `gate.yaml` entry, no `//testtiming` list, no `docs/benchmarks` entry. Covered.
   - Hits remain under `docs/research/**` (calls.tsv, the candidates/redundant JSON, the test-time report line 106 naming `TestCommand_ReconcileBoardFailureFailsTheVerb`). These are dated measurement records, which the prose rule exempts. Covered.

4. **Process-global state comments on the tests now serial** (`TestAcquireBranchLock_…`, `TestCommand_PushStatusAndSyncStatusFlow`, `TestCommand_RemoveScenario`, `TestRemovalSeams`).
   - Each names its state, as `PATTERN-test-speed` "Tests run in parallel" asks. Covered.
   - `traceSinkMu`'s comment in `testmain_test.go` is unaffected: the moved push step runs in a serial test. Covered.

5. **Moved `RemoveHandedOverPair` step** (was tier 2 in its own file).
   - It now sits in the tier-2 test `TestRun_TeardownScenario` (`teardown_integration_test.go:213`), so its tier is kept. Covered.

6. **Rubric checks.**
   - Declared PATTERN changes: the directive declares none.
   - Commit trailers: the slug fix carries `Root-Cause:`; no `Pattern-Departure:` or `Loosened-Check:` trailer appears.
   - Stencils: the diff changes none.

### Findings

**F1 — MEDIUM, design.** Location: `internal/fabricengine/remove.go:542-548` (`RemoveRefusal` and its doc), reached from `internal/pairteardown/teardown.go:238`.

The probe and the removal can now disagree, contrary to the stated contract. `RemoveRefusal` calls `refuseRemoval(l, slug, force, false, false)`, so it runs with `remote=false`. Under the new `RefuseRemoval` case (`fabriccore/removal.go:170`), only a remote removal asks `FieldPairOwnOrigin` and refuses `origin_unread` when that read fails.

The doc at `remove.go:544` ("the removal calls it first, so the two cannot drift") and the comment at `remove.go:102` therefore no longer hold for a remote removal of an `OwnBySuffix` pair. pairteardown runs the probe before its teardown (`teardown.go:238`) and then calls `Remove` through its interface (`teardown.go:288`). A remote removal of such a pair can then be refused after the probe passed. The change description itself admits the new refusal ("A remote removal of such a pair now refuses when origin cannot be read").

I did not confirm the `remote` argument pairteardown passes, because my tool-call budget ran out.

Fix: either have the probe take `remote` and pass it from pairteardown, or correct both drift claims to name the remote-only own-origin read.

### Tool calls
1. `git grep` for the deleted and renamed test names and files across the repo. My context lacked references outside the diff.
2. The same search, which failed on a pathspec-magic error.
3. The search retried with `:(exclude)`, plus a search of docs and non-test code for the suffix rule and `OwnBranch`. My context lacked the consumers outside the diff.
4. `sed` of `fabriclayout/verbresults.go` 545-562, plus `git grep` of `.OwnBranch` readers and `PhaseOrigin` users. My context lacked the `RemoveResult.OwnBranch` doc and its readers.
5. `git grep` for `RemoveRefusal(` and `.Remove(` callers. The match was too broad to answer.
6. A narrowed `git grep` for `RemoveRefusal` and `Topology.Remove` callers. My context lacked who calls the probe; the result showed `pairteardown/teardown.go:238` and `:288`.

I created no throwaway repositories.
