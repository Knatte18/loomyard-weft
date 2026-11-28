```yaml
lens: repo-invariants
outcome: reported
```

Repo-invariants lens over cards 1–9: reflective seam tests and tier tags, doc text a card falsifies, and card order.

**Per card, each invariant checked**

- **Card 1**
  - Reflective seam test: no reflective test covers `fabriccore.Snapshot` or the job type. `assertStructFieldsSideFree` covers only the result types its callers pass, and `TeardownJob` is not one of them. Held.
  - New test file `teardownjob_test.go`: tier0. Held.
  - Docs: `fabricengine/doc.go` describes teardown by behaviour, and `fabriccore/doc.go` is extended. Held. `remoteteardown.go`'s file header says "The file holds the job"; the card moves the job out without editing that header. Broken (LOW).
  - Card order: every engine and test user of `remoteTeardownJob` and its kinds is in Edit or Delete. Held.
- **Card 2**
  - Seams: `Snapshot` gains `Teardown`, and no reflective test walks `Snapshot`. Held.
  - `teardownchild_test.go`: tier0. Held.
  - Docs: the engine `doc.go` and the `prune.go` comment are edited. Held. `archive.go`'s file header and the stale test comments are broken (LOW).
  - Card order: broken (BLOCKING). It deletes `weftArchive` while `removePair` and `cleanupOrphan` still read `out.archive.localTag` and `out.archive.originTag`, and only cards 3 and 4 edit those.
- **Card 3**
  - `removal_test.go`: tier0. The new engine tests are tier1. Held.
  - `doc.go` Remove paragraph is edited. Held.
  - Card order: it uses `SetTeardownChildReadHookForTest` from card 2, which comes earlier. Held.
- **Card 4**
  - `cleanup_test.go`: tier0. Held.
  - `doc.go` text stays true. Held.
  - Card order: held, given the card 2 break above.
- **Card 5**
  - `remotewarp_test.go`: tier0. Held.
  - `doc.go` line 266 stays true. Held.
  - Card order: `OwedTagPushes` comes from card 2, which is earlier. Held.
- **Card 6**
  - `prune_test.go`: tier0. Held.
  - The `prune.go` header edit is card 2's, earlier. Held.
- **Card 7**
  - `ownerarchive_test.go`: tier0. The moved rows stay tier1 in `pairteardown`. Held.
  - Docs: `doc.go` line 174 stays true. Held.
- **Card 8**
  - `remoteleftover_test.go`: tier0. Docs held.
- **Card 9**
  - `teardownlock_test.go`: tier0. Docs held.
- **All cards, PATTERN and pattern/:** a search of `PATTERN.md` and `pattern/` found no entry naming a moved file or symbol. Held.

**Findings**

1. **BLOCKING, design.** Card 2 (`_lym/plan/02-teardown-child-rule.md`, Delete `internal/fabricengine#weftArchive`) cannot pass its own card gate.
   - Card 2 deletes `weftArchive` and edits `remoteOutcome`, whose `archive` field has that type.
   - `Topology.removePair` reads `out.archive.localTag` and `out.archive.originTag` (`internal/fabricengine/remove.go:373`).
   - `Topology.cleanupOrphan` reads the same fields (`internal/fabricengine/cleanup.go:284`).
   - Neither function is in card 2's targets. Only the later cards 3 and 4 edit them, so the engine does not build after card 2.
   - Fix: add `internal/fabricengine#Topology.removePair` and `internal/fabricengine#Topology.cleanupOrphan` to card 2's Edit list, or have card 2 keep the tag fields `remoteOutcome` exposes to those two callers.
2. **LOW, consistency.** Card 2 deletes `archiveWeftTip` and its three tests, but four comments still name it, and no card lists them:
   - the file header of `archive_integration_test.go` (line 1), which keeps the helpers `tagTargetAt` and `countKind`;
   - the comment on `wantArchiveTag` (`internal/fabricengine/pairbranch_archive_integration_test.go:24`);
   - two comments in `TestRemove_ReusesSameTipArchiveTag` (`internal/fabricengine/remove_archive_integration_test.go:81` and `:96`);
   - the file header of `internal/fabricengine/archive.go` (lines 1–4), whose decision of which tips to tag moves to the core rule.

   Card 2 updates only the `prune.go` comment.
3. **LOW, consistency.** Card 1 falsifies `remoteteardown.go`'s file header.
   - The header says "The file holds the job and the hold…" (`internal/fabricengine/remoteteardown.go:7`).
   - Card 1 moves the job type to `fabriccore/teardownjob.go`.
   - No card targets the file header (`internal/fabricengine/remoteteardown.go` self glyph).

**Tool calls**

1. Grep for `reflect.` and `NumField` in the core and engine tests: the manifest held no reflective seam test.
2. Grep of `PATTERN.md`, `pattern/` and both `doc.go` files for moved or deleted symbols and files: the manifest held no pattern background.
3. Read of `assertStructFieldsSideFree`, the vocabulary scan's users and `fabricengine/doc.go`'s teardown lines: needed to see what the reflective scan covers and the doc text.
4. Grep of the test files that import `internal/fabriccore` for vocabulary scans: needed to check the core is in the owner set.
5. Grep for users of `remoteTeardownJob` and `out.archive` in the engine tests and verbs: needed for the card 1 and card 2 order check.
