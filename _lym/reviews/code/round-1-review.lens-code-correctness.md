```yaml
lens: code-correctness
outcome: reported
```

Task: run every function, branch and error path the diff changes on concrete input.

**List**

`internal/fabricengine/anchoredrecords.go`
- `NewAnchoredRecords`: `(root, ".")` and `(root, "backend")`. Correct; it opens nothing.
- `repoPath`, marker `backend\n` and path `_lym/usage`: gives `backend/_lym/usage`, and the second call uses the map. Correct.
- `repoPath`, marker `.`: the path is unchanged. Correct.
- `repoPath`, blank or absent marker with hub anchor `.`: correct.
- `repoPath`, absent marker, tree with `_lym` at its root, hub anchor `backend`: gives `backend/_lym/...`, which the tree lacks. **Wrong result, F1.**
- `repoPath`, marker `../x`: an error naming file, revision and repository, with nothing cached. Correct.
- `repoPath`, unknown or non-hex revision: the marker read fails, and the `%w` chain keeps the cause. An absent marker never comes out as `ErrPathNotAtRevision`. Correct.
- `FileAtRevision`: an absent file still gives `ErrPathNotAtRevision`. Correct.
- `FilesInDirAtRevision`, `FilesUnderDirAtRevision`, `SubdirsAtRevision`, `TreeEntriesUnderDirAtRevision`: an absent dir gives none, and names stay relative to `dir`. With dir `""` under `backend` the path is `backend`. Correct.
- `Log`, empty prefix (`readCheckpoints`, `walkTagHistory`): passes through; `Paths` is nil and those callers read only message, time and SHA. Correct.
- `Log`, prefix `_lym/shed`, anchor `backend`: the prefix is joined once and stripped once, so `statusPathSlug` matches. Anchor `.`: nothing is stripped. Correct.
- `Log`, history crossing an anchor move: earlier commits are absent, as its doc says. The batten caller then **loses data silently, F2.**
- `Log`, failed inner log or marker read: the error is returned. Correct.
- The unsynchronised `anchors` map: no goroutine in `reportengine`, `reportcli`, `gatecli/report.go` or `tokencount` shares a reader, and `computeCosts` opens its own. Correct.

Callers
- `PrimeGeometry`, `reportengine.Open`: the prime's `AnchorRel` is carried through. `Open` still uses the plain repository for tips and branches. Correct.
- `CodeReader`: `*gitrepo.Repo` satisfies it, and blame and pre-image reads use `src.Code` only. Correct.
- `landed --extract`: anchor-relative paths feed both the tree read and the destination. The anchor is joined once, for the read only. Correct.
- `KeptRecords`, `Finding.File`: anchor-relative, never joined onto a disk path. Correct.
- `readBatchWaits`: tip, log and per-commit reads agree within one anchor. Correct; across a move it has the limit in F2.
- `readSlugFixers`: called from a pair worktree, it passes that pair's anchor as the hub's. It differs from the constructor's contract only when the pair and the prime have different anchors and the tag has no marker. See F1.
- `tokencount` `run`, `-weft` given: marked tags are read correctly. Unmarked tags are read at the root, as the header says; on a subdirectory hub the unmarked runs are not found, the same class as F1.
- `tokencount` `run`, default `-weft`, cwd `hub/prime/dotnet`: **wrong result, F3.**
- `readShedRecord`, `findLanding`: missing files still map to nil or "no change description". Correct.
- The remaining hunks in `reportengine`, `shedrun` and `requiredseams.go` change comments only.

**Findings**

**F1. LOW, design.** `internal/fabricengine/anchoredrecords.go:47`
- Summary: a revision with no marker, or a blank one, is read under the hub's current anchor even when its own tree holds `_lym` elsewhere.
- Case: a tag made at the root with no marker, on a hub later anchored at `backend`. The seed read asks for `backend/_lym/shed/<slug>/seed.json`, so the run is reported as "the tag holds no seed". Before the diff it was read.
- Evidence: `treeAnchor` (`internal/fabricengine/anchormarker.go:84-105`) derives the anchor from the tree before it falls back, and `SlugRecordsTags` (`snapshotrecords.go:191`) uses it for the same tags. The unmarked state is supported: `moveForkedWeftToAnchor` handles a branch that "records none" (`addanchor.go:79`).
- Reach is narrow, since a move writes the marker (`anchormove.go:121`) and later tags carry it.
- Fix: settle an unmarked revision as `treeAnchor` does, at one `ls-tree` for each such revision.

**F2. LOW, design.** `internal/fabricengine/anchoredrecords.go:108`, felt at `internal/reportengine/batten.go:75`
- Summary: after the prime's anchor moves, a run that finished before the move loses its batten snapshots, with no finding.
- Case: the walk from the tip uses prefix `backend/_lym/shed`, so the oldest touching commit is the move commit. For a run whose tag predates it, `newestSeed` skips that commit as later than `until` and returns -1. `snapshotsOfRun` then returns no snapshots and `Sources["batten"]` is false, as if the run never had any.
- A run that straddles the move can take the move commit as its fresh seed: once the floor is zero, `isFreshSeed` returns true for `k == 0` without reading the parent (`batten.go:174-175`). Its span then starts too late.
- The `Log` doc states the limit, but no report shows it. Before the diff, a root-to-subdirectory move lost the later runs instead.

**F3. LOW, design.** `tools/tokencount/main.go:297-302`
- Summary: the default anchor branch cannot find a run on a subdirectory-anchored hub, because the hub directory is resolved wrongly there.
- Case: `lymcwd.Resolve(wd)` accepts only the anchor directory, so `wd` is `hub/prime/dotnet`. `resolveHub` takes `filepath.Dir(wd)`, which is `hub/prime`, as the hub (`main.go:208-211`). Sessions are then looked up at `hub/prime/<slug>`, giving "no finished ... runs". Passing the real `-hub` is refused without `-weft` (`main.go:216-217`).
- So `loc.AnchorRel` takes effect only when it is `.`. Such a hub is readable only with both `-hub` and `-weft`, where the fallback is the root.
- Fix: derive the default hub from the resolved location's `HubPath`, and the prime's name from its worktree name instead of `filepath.Base(wd)`.

No swallowed or misreported error and no inconsistent state on a failure path was found.

**Tool calls**
1. Searched for goroutines and shared use of the sources in the report packages and `tokencount`: the new reader is not concurrency-safe, and the manifest did not cover that.
2. Read the marker writers, `addanchor.go` and `anchormove.go`: needed to tell whether unmarked revisions and moved histories can occur.
3. Read the anchor lines of `clone.go`, `readGoGit` and `anchorchange.go`: the same question, plus how marker read errors surface.

No throwaway repository was created.
