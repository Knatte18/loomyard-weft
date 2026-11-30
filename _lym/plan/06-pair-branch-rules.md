# Card 6 — pair-branch-rules

**Create:**
- `plan:internal/fabriccore#PairBranchNames` -> `func PairBranchNames(prefix, slug string) []string`
- `plan:internal/fabriccore#SlugOfBranch` -> `func SlugOfBranch(prefix, branch string) string`
- `plan:internal/fabriccore#TaskBranchSlugs` -> `func TaskBranchSlugs(prefix, slugPrefix string, branches []string) []string`
- `plan:internal/fabriccore#PairBranchMode` -> `type PairBranchMode string`
- `plan:internal/fabriccore#PairBranchLocal` -> `const PairBranchLocal PairBranchMode = "local"`
- `plan:internal/fabriccore#PairBranchOrOrigin` -> `const PairBranchOrOrigin PairBranchMode = "or_origin"`
- `plan:internal/fabriccore#PairBranchTaskOnOrigin` -> `const PairBranchTaskOnOrigin PairBranchMode = "task_on_origin"`
- `plan:internal/fabriccore#PairBranchOriginOnly` -> `const PairBranchOriginOnly PairBranchMode = "origin_only"`
- `plan:internal/fabriccore#FieldPairTaskWorktree` -> `const FieldPairTaskWorktree Field = "pair_task_worktree"`
- `plan:internal/fabriccore#FieldPairRecordsWorktree` -> `const FieldPairRecordsWorktree Field = "pair_records_worktree"`
- `plan:internal/fabriccore#FieldPairLocalBranches` -> `const FieldPairLocalBranches Field = "pair_local_branches"`
- `plan:internal/fabriccore#FieldPairOriginTask` -> `const FieldPairOriginTask Field = "pair_origin_task"`
- `plan:internal/fabriccore#FieldPairOriginRecords` -> `const FieldPairOriginRecords Field = "pair_origin_records"`
- `plan:internal/fabriccore#FieldPairOtherPrefix` -> `const FieldPairOtherPrefix Field = "pair_other_prefix"`
- `plan:internal/fabriccore#PairBranchFacts` -> `type PairBranchFacts struct`
- `plan:internal/fabriccore#PairBranchRule` -> `func PairBranchRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#PairBranchVerdict` -> `func PairBranchVerdict(snapshot Snapshot) (branch string, found bool, ambiguous []string)`
- `plan:internal/fabricengine#Topology.runPairBranch` -> `func (t *Topology) runPairBranch(l *lymcwd.Location, slug string, mode fabriccore.PairBranchMode) (fabriccore.Snapshot, error)`
- `plan:internal/fabricengine#PairBranchSnapshotForTest` -> `func PairBranchSnapshotForTest(t *Topology, l *lymcwd.Location, slug string) (fabriccore.Snapshot, error)`
- `plan:internal/fabriccore_test#TestPairBranchFlow` -> `func TestPairBranchFlow(t *testing.T)`

**Extends:**
- `internal/fabriccore#Snapshot`
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#pairBranchNames`
- `internal/fabricengine#slugOfBranch`
- `internal/fabricengine#Topology.PairTaskBranch`
- `internal/fabricengine#Topology.PairTaskBranchOrOrigin`
- `internal/fabricengine#Topology.TaskBranchOnOrigin`
- `internal/fabricengine#TaskBranchSlugs`
- `internal/fabricengine#Topology.pairTaskBranchLocal`
- `internal/fabricengine#Topology.originTaskBranch`
- `internal/fabricengine#Topology.originPairBranch`
- `internal/fabricengine_test#TestPairTaskBranch_ReadsThePairItself`

**Delete:**
- `internal/fabricengine#Topology.originTaskBranchByName`
- `internal/fabricengine#Topology.originOtherPrefixBranch`

**Uses:**
- `internal/fabriccore_test#checkFlow`
- `internal/fabriccore_test#flowRow`
- `internal/fabriccore_test#read`
- `internal/fabricengine#worktreeBranchAt`
- `internal/fabricengine#firstOnOrigin`
- `internal/fabricengine#runRule`

**Intent:** Run the read of a pair's task branch, `pairbranch.go` and `pairparts.go`, as a core flow, so the order of local and origin reads is a rule a table walks (D2, D6).
Each read today's code makes before a decision becomes a field, read only when the rule asks, so no call starts more git processes than today; nothing is written.

`PairBranchNames` and `SlugOfBranch` are today's rules over the prefix; the engine's `pairBranchNames` and `slugOfBranch` stay as one-line callers of them, since `cleanup.go`, `cleanupremotewarp.go`, `originreads.go` and `addparent.go` call them (`grep -n 'pairBranchNames\|slugOfBranch' internal/fabricengine/*.go`), so those files do not change.
`TaskBranchSlugs` is the filter `TaskBranchSlugs` applies to the branch names its two reads return: each branch's slug, kept when it starts with the slug prefix, deduplicated and sorted.

`PairBranchFacts`, the snapshot's new `PairBranch` field, holds the handed mode, prefix and slug, and per field: the task worktree's branch with whether its records branch exists; the records worktree's branch with whether its code branch exists locally (an unresolvable records repository reads as none, as today); the first name with a local task or records branch; the first name whose task branch origin holds; the first name whose records branch the records origin holds; whether either repository has an origin remote; and the origin branches ending in `/<slug>` with whether the records origin holds each one's records branch.
Each per-name field is read as today's loops read it: the reader asks the names in order and stops at the first that answers, recording which, so `FieldPairLocalBranches` stops where `pairTaskBranchLocal`'s loop returns, and `FieldPairOriginTask` and `FieldPairOriginRecords` start one `git ls-remote` per name only until one answers, as `firstOnOrigin` does.
`FieldPairOtherPrefix` lists the code origin's tips, and lists the records origin's tips only when a code origin branch ends in `/<slug>`, as `originOtherPrefixBranch` does.

`PairBranchRule`, in today's order: `FieldPairTaskWorktree`, answering when the branch is one of the names or has a records branch; `FieldPairRecordsWorktree`, answering when its code branch exists or is a name; `FieldPairLocalBranches`, answering with the first name that has either branch.
In `PairBranchLocal` mode it then answers nothing more.
In `PairBranchOrOrigin` mode it asks `PhaseOrigin` for `FieldPairOriginTask`, then `FieldPairOriginRecords`, then `FieldPairOtherPrefix`, each only while nothing is found; in `PairBranchTaskOnOrigin` mode, `TaskBranchOnOrigin`'s, it asks only `FieldPairOriginTask` then `FieldPairOtherPrefix`, with no local field.
`PairBranchVerdict` gives the branch and whether a read found it, the current prefix's name otherwise, and the candidates when more than one other-prefix branch matches; the engine returns those as today's "origin holds more than one pair of slug %q under other prefixes: %s" error, which names no way forward and so is no `*Refusal` (the overview's "Stops that name no way forward").
A repository with no origin remote reads as holding none of the origin fields' branches, asking origin nothing, as `firstOnOrigin` and `originOtherPrefixBranch` do today.
A failed read is returned as today, before the rule decides.

`Topology.runPairBranch` drives it through `runRule` with no lock and no action; `PairTaskBranch`, `PairTaskBranchOrOrigin` and `TaskBranchOnOrigin` keep their signatures and call it.
`pairTaskBranchLocal`, `originTaskBranch` and `originPairBranch` stay, with their signatures, as thin callers of `runPairBranch` in the matching mode, since readers outside `pairbranch.go` call them: `Topology.pairRecordsTip` (`recordsreads.go`), `Topology.SettleGonePairTeardown` (`pendingteardown.go`), `removeRun.read` (`remove.go`) and `discardSteps.read` (`taskbranchdiscard.go`), found by `grep -n 'pairTaskBranchLocal\|originPairBranch\|originTaskBranch(' internal/fabricengine/*.go`; those files do not change.
`pairTaskBranchLocal` runs `PairBranchLocal`, `originTaskBranch` runs `PairBranchTaskOnOrigin`, and `originPairBranch` runs `PairBranchOriginOnly`, which asks `FieldPairOriginTask`, `FieldPairOriginRecords` and `FieldPairOtherPrefix` in that order with no local field, as `originPairBranch` reads today.
`PairBranchSnapshotForTest`, in `export_test.go`, returns the snapshot of an `OrOrigin` read.

**Tests.**
`TestPairBranchFlow` (tier0, parallel) walks the rule through `checkFlow`: each local field asked in order and the first that answers ending the flow; a task worktree on an unrelated branch read on; a records worktree answering before the local branches; the prefixed name winning over the bare one, and nothing left falling through to the prefixed name; the local mode stopping; the origin fields asked only in the origin modes and only while nothing is found, the origin-only mode asking no local field; a repository with no origin remote answering none; and the verdict for an origin task branch, an origin records branch, one other-prefix branch, none, and the ambiguous candidates; with rows for `PairBranchNames`, `SlugOfBranch` and `TaskBranchSlugs`.
It adds about 0.05 seconds to a tier0 run.
`TestPairTaskBranch_ReadsThePairItself` is the flow's seam test: one row runs through `PairBranchSnapshotForTest` and asserts the fields read on the real pair, that origin was not read when the local read answered, and that a per-name field whose first name answered recorded that name and asked no second one.
It drops the rows whose assertion is a read-order rule the flow's rows hold: `TaskWorktreeOnAnUnrelatedBranchIsNotRead`, `RecordsWorktreeStepAnswersBeforeLocalBranches`, `PrefixedBranchWinsOverBareBranch` and `NothingLeftFallsThroughToThePrefixedName`.
It keeps the rows that pin a read on a real repository no other test pins:
`DetachedTaskWorktreeIsNotRead` (the worktree list's detached entry), `OnlyTheRecordsWorktreeStands` (the records worktree's branch), `OnlyLocalBareBranchesLeft` and `OnlyTheLocalRecordsBranchLeft` (the local code and records branch reads), the two earlier-prefix rows (a worktree's branch under another prefix with its records branch read) and `UnresolvableRecordsRepositoryLeavesTheLocalBranchStep` (the records repository that cannot be resolved).
The change description lists the four dropped rows with the flow rows that hold them.
Kept: `TestBranchPrefixChange_PairWithNothingLeftLocally`, the only real-hub test of the origin reader answering found for a bare-name task branch; `TestBranchPrefixChange_PairMadeUnderAnotherMachinesPrefix` (the other-prefix read); `TestPairParts` and `TestTaskBranchSlugs` (the reads on a real repository).

`internal/fabriccore/doc.go` gains: the flow that reads which branch a pair stands on, locally first and from origin only when nothing local names it.

**ImpactSummary:** the pair-branch reads become one core flow behind the same three methods; their callers across fabricengine and its CLI see no change, and the tier1 read-order table loses the rows the flow holds.

**Commit:** 6: fabric: read a pair's task branch as a core flow
