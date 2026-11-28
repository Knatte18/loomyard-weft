# Card 6 — prune-rule

**Create:**
- `plan:internal/fabriccore#FieldPrune` -> `const FieldPrune Field = "prune"`
- `plan:internal/fabriccore#PruneFacts` -> `type PruneFacts struct`
- `plan:internal/fabriccore#PruneCandidate` -> `type PruneCandidate struct`
- `plan:internal/fabriccore#PruneEntries` -> `func PruneEntries(facts PruneFacts) []fabriclayout.PruneEntry`
- `plan:internal/fabriccore#Prune` -> `func Prune(snapshot Snapshot) Answer`
- `plan:internal/fabriccore_test#TestPruneEntries` -> `func TestPruneEntries(t *testing.T)`
- `plan:internal/fabricengine#PruneSnapshotForTest` -> `func PruneSnapshotForTest(t *Topology, l *lymcwd.Location, apply, force bool) (fabriccore.Snapshot, PruneResult, error)`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#Topology.Prune`
- `internal/fabricengine#applyStalePairOwnership`
- `internal/fabricengine#applyStalePairProtection`
- `internal/fabricengine#removeStalePair`
- `internal/fabricengine_test#TestPrune_ProtectsDirtyWeftWorktreeUntilForced`

**Delete:**
- `internal/fabricengine_test#TestPrune_RefusesUnrelatedGitCloneInHub`
- `internal/fabricengine_test#TestPrune_ReportsANonWorktreeDirectoryAtAPairPath`

**Extends:**
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#validateWorktreeSlug`
- `internal/fabricengine#isRegisteredLinkedWorktreeIn`
- `internal/fabricengine_test#TestPrune_RefusesHubDirectoryItDoesNotOwn`
- `internal/fabricengine_test#TestPrune_StaleRegistrationReportedOnce`
- `internal/fabricengine/doc.go`

**Intent:** Move the rules of `Prune` into `internal/fabriccore`'s new `prune.go`.

`PruneFacts` holds the code worktree list with whether each directory is missing, the hub's directory names, and per candidate (`PruneCandidate`) the records worktree path, whether it exists, whether the records store registers it, whether its tracked files are dirty (read only when force is unset and the path exists, as today; a probe that cannot run reads not dirty, as today, so it neither protects the entry nor stops the sweep), and the records-root read failure; it also holds which hub names are valid pair slugs, read through `validateWorktreeSlug` as config-derived facts (D12), and the apply and force flags.
`PruneEntries` builds today's three passes: a missing code worktree, a records worktree with no code sibling (each slug once), and a hub directory named as a valid slug that no registration covers; it sets `Unowned`, `Protected` and their `Error` texts as today, force never lifting ownership, and keeps `Entries` non-nil.
`Prune` lists, under apply, one `ActionWorktreeRemove` of each removable records worktree; its runner is `removeStalePair`, which keeps the forced gated removal, the fallback for a registered worktree and the best-effort `worktree prune` of both stores with their recording, as today (D4); the outcome fills `Removed` or `Error`.
Only an applying prune regenerates the workspace, as today.

**Tests.** `internal/fabriccore`'s new `prune_test.go` is tier0, about 0.1 seconds added to one tier0 run.
`TestPruneEntries` holds each pass, ownership in both modes and under force, tracked dirtiness until forced, the stray directory's entry and text, and the hidden and live names left out.
`TestPrune_ProtectsDirtyWeftWorktreeUntilForced`, tier1, becomes the prune flow's seam test (D6): through `PruneSnapshotForTest` it asserts what was read on a real hub, and it asserts the end state and the exact `Mutations` entries of the forced removal (D4, D5).
Kept as they stand: `TestPrune_RefusesHubDirectoryItDoesNotOwn` (the registration read over a real directory) and `TestPrune_StaleRegistrationReportedOnce` (a real stale registration).
Deleted: `TestPrune_RefusesUnrelatedGitCloneInHub`, held by `TestPrune_RefusesHubDirectoryItDoesNotOwn` and `TestPruneEntries`; `TestPrune_ReportsANonWorktreeDirectoryAtAPairPath`, held by `TestPruneEntries`.

**ImpactSummary:** `Prune` keeps its signature and result; only `prune.go` and its tests change, and `fabriccli`'s prune verb is unaffected.
