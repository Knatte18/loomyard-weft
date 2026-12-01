# Card 2 — commit-flow

**Create:**
- `plan:internal/fabriccore#FieldCommitPaths` -> `const FieldCommitPaths Field = "commit_paths"`
- `plan:internal/fabriccore#FieldCommitSecrets` -> `const FieldCommitSecrets Field = "commit_secrets"`
- `plan:internal/fabriccore#FieldCommitWarpHead` -> `const FieldCommitWarpHead Field = "commit_warp_head"`
- `plan:internal/fabriccore#ActionWeftCommit` -> `const ActionWeftCommit ActionKind = "weft_commit"`
- `plan:internal/fabriccore#SecretHit` -> `type SecretHit struct`
- `plan:internal/fabriccore#CommitFacts` -> `type CommitFacts struct`
- `plan:internal/fabriccore#CommitRule` -> `func CommitRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#CommitWeftMessage` -> `func CommitWeftMessage(message, warpSHA string, unborn bool, tags []string, trailers []fabriclayout.Trailer) (string, bool, error)`
- `plan:internal/fabriccore#CommitOutcome` -> `type CommitOutcome struct`
- `plan:internal/fabriccore#CommitVerdict` -> `func CommitVerdict(snapshot Snapshot) CommitOutcome`
- `plan:internal/fabriccore_test#TestCommitFlow` -> `func TestCommitFlow(t *testing.T)`
- `plan:internal/fabricengine#commitSteps` -> `type commitSteps struct`
- `plan:internal/fabricengine#commitSteps.read` -> `func (s *commitSteps) read(phase fabriccore.Phase, fields []fabriccore.Field, snapshot *fabriccore.Snapshot) error`
- `plan:internal/fabricengine#commitSteps.runners` -> `func (s *commitSteps) runners() map[fabriccore.ActionKind]actionRunner`
- `plan:internal/fabricengine#CommitSnapshotForTest` -> `func CommitSnapshotForTest(f *Fabric, files []string, msg string, tags []string, opts SyncOptions) (fabriccore.Snapshot, error)`

**Edit:**
- `internal/fabriccore#Action`
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#Fabric.commit`
- `internal/fabricengine#Fabric.commitWeftLocked` -> `func (f *Fabric) commitWeftLocked(pathspec []string, message string, allowEmpty bool) (sha string, committed bool, err error)`
- `internal/fabricengine#CommitWeftForTest`
- `internal/fabricengine#CommitWeftWithTrailersForTest`
- `internal/fabricengine#AnchoredPathHasContent`
- `internal/fabricengine#CommitEmptyWithTrailers`
- `internal/fabricengine#commitRecordsPathsHeld`
- `internal/fabricengine#exemptPathspec`
- `internal/fabricengine_test#TestCommit_ResultFields`
- `internal/fabricengine_test#TestCommit_SecretPath_RefusedAndCommitsNothing`
- `internal/fabricengine/doc.go`
- `internal/fabriccore/doc.go`

**Delete:**
- `internal/fabricengine#Fabric.refuseSecretPaths`
- `internal/fabricengine#Fabric.commitBothSides`
- `internal/fabricengine#weftCommitPathspec`
- `internal/fabricengine#TestWeftCommitPathspec`
- `internal/fabricengine_test#TestCommit_DotLymPath_HardErrorsAndCommitsNothing`

**Uses:**
- `internal/fabricengine#runRule`
- `internal/fabricengine#keepingLastError`
- `internal/fabricengine#PartialCommitError`
- `internal/fabricengine#SecretPathsKey`
- `internal/fabricengine#Fabric.RecordCorrespondence`
- `internal/fabriclayout#ClassifyPaths`
- `internal/fabriclayout#ScopedPathspec`
- `internal/fabriclayout#CommitResult`
- `internal/fabriccore#ActionCorrespondenceWrite`
- `internal/fabriccore#AppendSnapshotTrailers`
- `internal/fabriccore#AppendWarpSHATrailer`
- `internal/fabriccore#AppendTrailerLine`

**Intent:**
`Fabric.Commit` and `Fabric.CommitWithTrailers` run as a core flow: `fabriccore.CommitRule` decides every refusal it can decide over facts, every phase request, the action list and its order, and `fabriccore.CommitVerdict` maps the facts and outcomes to the result;
`internal/fabricengine` reads the facts the rule asks for and runs the actions under the lock it takes today (D2, D3).
`Commit`'s secret-path refusal becomes a pre-lock snapshot fact, as the parent's added entry "The secret-path refusal reaches the core as a snapshot fact" decides:
the engine runs `internal/secretpath`'s matcher over the paths the commit would add and puts each hit in `CommitFacts.SecretHits` as a `fabriccore.SecretHit` of path and pattern,
and the core refuses when the list is non-empty, so `internal/fabriccore` keeps its closed import set.

The merge refusals stay in the engine.
`Fabric.commit` keeps its two merge checks ahead of `runRule`, unchanged: a recorded merge returns `*ErrMergeInProgress` and foreign merge state `*ErrForeignMergeState`, the foreign state read only when no record stands.
These are engine error types a core rule cannot build, and they are held on real repositories by the `Commit` rows of `internal/fabricengine/mergesiblings_integration_test.go`, `TestMergeSiblings_CommitRefusesForeignMergeState` among them.

`CommitFacts` holds what the verb is handed (files, message, snapshot tags, trailers, `SkipGit`), the fields read so far, and what each read found, each read keeping its own error, as `CheckoutFacts` does;
and, as `CheckoutFacts` does, what the actions record about what they made: the warp commit's SHA and whether it committed, the weft commit's SHA and whether it committed.
The reads keep today's order and today's git processes:
`FieldCommitPaths` resolves the layout, loads the config, builds the push request and classifies the files into the warp and weft lists and the never-committed bucket `fabriclayout.ClassifyPaths` gives;
`FieldCommitSecrets` lists the new paths each side would add (the weft side only when it commits), matches them and records the hits with the key name `fabricengine.SecretPathsKey` the refusal names (the core takes the name as a fact), and it is asked only once nothing before it refused;
`FieldCommitWarpHead` reads the warp HEAD and whether it is unborn, only when the weft side commits, and only after the warp commit has run, as today's `commitWeftLocked` reads it after `commitBothSides` ran the warp commit, so the Warp-SHA trailer names the warp commit of the same call.
A failed warp HEAD read is kept in the facts as the weft side's failure, as today's `fabricengine: warp CurrentSHA: %w` fails the weft side into a `*PartialCommitError`.

The rule, in today's order:
a read error of `FieldCommitPaths` or `FieldCommitSecrets` is returned unchanged;
a non-empty never-committed bucket is refused as a `*fabriccore.Refusal` whose `Reason` is today's `fabricengine: refusing to commit %q: paths under .lym are never committed` text and whose `WayForward` is empty, so its `Error()` is today's text byte for byte;
secret hits are refused with `Reason` today's text up to `"; way forward:"` (the hits named as `<path> (pattern <pattern>)` items joined by `", "`, then the key) and `WayForward` today's text from `"way forward:"`, so `Refusal.Error()`, which joins them with `"; "`, gives today's text byte for byte.
A refusal before the lock asks for no later phase, so a refused commit takes no lock, reads no warp HEAD and spawns no push.
With nothing to commit (no warp files, and no weft side because there are no weft files or tags or `SkipGit` is set) the rule answers done with no lock and no action.
Otherwise it asks `PhaseUnderLock`, whose lock is the weft write lock, the one `commitBothSides` takes today; with no warp files that phase reads `FieldCommitWarpHead`.
With warp files it lists the warp commit alone (`ActionCommit` on `StoreCode` with the warp files and the message), whose runner records the SHA and whether it committed; a weft side rereads `FieldCommitWarpHead` once that list ends.
A failed warp commit ends the flow with no weft commit, as today:
`Fabric.commit` then returns a zero `fabriclayout.CommitResult` and `fmt.Errorf("fabricengine: warp commit: %w", ...)` of the kept runner error, with no `*PartialCommitError`, no `KindCommitCreated` entry and no spawned push.
For the weft side the rule composes the message through `CommitWeftMessage`, as `commitWeftLocked` does today:
on a born warp it appends the Warp-SHA trailer, then the snapshot trailers through `AppendSnapshotTrailers`, then the caller's trailers, and allows an empty commit when tags or trailers are given;
on an unborn warp the tags are dropped, no empty commit is allowed, and the trailers alone end the message.
A composition error, an invalid tag, lists no weft commit and ends the flow; the warp commit has already landed, as today.
Otherwise it lists `ActionWeftCommit`, which reads Paths (the weft pathspec), Message and a new `Action.AllowEmpty` field asking for an empty commit when nothing is staged (`Action` gains it, documented beside `NoFastForward`); its runner records the weft SHA and whether it committed, and the list ends there.
A weft commit that committed on a born warp is followed by `ActionCorrespondenceWrite` with SHA the warp HEAD and RecordsSHA the weft commit, which the engine runs through `Fabric.RecordCorrespondence`; an unborn warp records none, as today.

`CommitVerdict` reads the facts and outcomes into a `CommitOutcome`: the `fabriclayout.CommitResult` fields; whether the weft side failed, and then whether it landed (a done weft commit whose correspondence write failed) or not (a failed weft commit, a failed warp HEAD read or a composition error); and whether anything landed.
`Fabric.commit` wraps the runners with `keepingLastError` and builds `*PartialCommitError` from the outcome with the error the weft side failed with: the kept runner error, the facts' warp HEAD read error, or the composition error, which `CommitVerdict` returns as `*ErrInvalidSnapshotTag`, so `errors.As` still matches it.
`Fabric.commit` records `KindCommitCreated` for each landed side exactly as today, and spawns the detached push only when something landed, after `runRule` has released the lock, so the push still starts outside it.
`commitWeftLocked` keeps only the staging mechanics (the pathspec filter, the stage and commit, and the empty commit), taking the message and the empty-commit verdict; the correspondence record moves to its own action, so its empty commit calls `f.records.CommitEmpty` directly, while `commitEmptySnapshot` stays for its caller in `pull.go`'s re-anchor.
`recordsgit.go`'s file header drops its claim that a `commitWeftLocked` commit carries a Warp-SHA trailer and records the correspondence at once, and the unborn-warp line that goes with it:
`CommitWeftMessage` composes the trailer and `ActionCorrespondenceWrite` records the correspondence.
`CommitWeftForTest` and `CommitWeftWithTrailersForTest` compose the message through `CommitWeftMessage`, record the correspondence as the flow does, and keep their own signatures for their callers.
`commitBothSides` and `refuseSecretPaths` go.
`weftCommitPathspec` is a one-line wrapper of `fabriclayout.ScopedPathspec`, which `fabriclayout`'s own `TestScopedPathspec` covers, so its callers listed above call `fabriclayout.ScopedPathspec` and the wrapper and its test go.
`commitweftpaths_test.go`'s header drops `weftCommitPathspec` and names only `CommitRecordsPaths`' git-free early returns.
`CommitSnapshotForTest`, in `export_test.go`, runs the flow as `Commit` does and returns the snapshot it ended with.

Tests.
`TestCommitFlow` is a tier0 table in `internal/fabriccore` over made-up snapshots, adding about 0.1 seconds to one `tier0` run, with a row for each branch:
a read error returned; a path under `.lym` refused naming the first one, its `Error()` today's text; secret hits refused with every hit and the key named, its `Error()` today's text, and a secret refusal asking for no `PhaseUnderLock` and no other later phase (the D2 criterion: a verb that refuses before its lock reads nothing more);
nothing to commit answered done with no lock; `SkipGit` with only weft files answered done; tags alone making a weft side;
warp files only listing one warp commit and no warp HEAD read; both sides listing the warp commit alone with `FieldCommitWarpHead` reread, then the weft commit whose message's Warp-SHA is the reread head; a failed warp commit listing no weft commit;
the composed weft message on a born warp (Warp-SHA, snapshot and caller trailers in order, empty allowed with tags or trailers) and on an unborn warp (no Warp-SHA, tags dropped, no empty commit);
an invalid tag after a landed warp commit listing no weft commit, with the verdict a weft failure that did not land and the warp commit landed;
a committed weft commit on a born warp listing the correspondence write, on an unborn warp listing none, and a weft no-op listing none;
and the verdict rows: both landed, weft landed but its correspondence write failed, weft commit failed after the warp landed, warp HEAD read failed, a failed warp commit (nothing landed and no weft-side failure), nothing landed.
`TestCommit_DotLymPath_HardErrorsAndCommitsNothing` goes, its rule held by the never-committed row; `TestWeftCommitPathspec` goes with the wrapper.
`TestCommit_SecretPath_RefusedAndCommitsNothing` keeps its rows, since they hold the behaviour that rests on lym's shipped patterns and a hub's `fabric.secret_paths` loaded through the real config (D12), and it keeps asserting that a refused call stages nothing on either side.
`TestCommit_ResultFields` is the flow's seam test on a real repository (D6): through `CommitSnapshotForTest` it asserts the phases read (`pre_lock`, then `under_lock`) and the classified files, and that the weft commit's Warp-SHA trailer names the warp commit the same call made;
it also asserts the printed mutations, one `commit_created` entry per landed side with its SHA, unchanged from before the move (D4, D5).
`TestCommit_InvokesPushRecorder`, the partial-failure tests (the committed-but-unrecorded one now failing the correspondence write, and `TestCommit_PartialFailure_WarpCommitFails`, which holds the failed warp commit's return on a real repository) and `TestCommit_DirtyWeftIndex_UnchangedContentWithTags_SurfacesPartialCommitError` keep passing unchanged: they pin the spawn, the lock-free push and the partial errors on real repositories.
`internal/fabriccore/doc.go` gains the commit flow's paragraph and `internal/fabricengine/doc.go`'s commit paragraph points at it.

**ImpactSummary:** `Fabric.Commit`'s body becomes a core flow behind unchanged signatures, so its ten production callers outside fabric are untouched; inside fabric `commitWeftLocked` is re-signed with its callers on this card, and four `weftCommitPathspec` callers switch to `fabriclayout.ScopedPathspec`.

**Commit:** 2: fabric: run Commit as a core flow with the secret-path hits as a pre-lock fact
