# Card 7 — configsync-cross-pass

**Create:**
- `plan:internal/configsync#crossLayer` -> `type crossLayer struct`
- `plan:internal/configsync#moveAcrossModules` -> `func moveAcrossModules(layer crossLayer, apply bool, pending pendingFiles) ([]Result, error)`
- `plan:internal/configsync#pendingFiles` -> `type pendingFiles map[string][]byte`
- `plan:internal/configsync#pendingFiles.read` -> `func (p pendingFiles) read(path string) ([]byte, error)`
- `plan:internal/configsync#retiredStub` -> `func retiredStub(oldModule, newModule string) []byte`
- `plan:internal/configsync#TestReconcileHubWideAt_MovesAcrossModules` -> `func TestReconcileHubWideAt_MovesAcrossModules(t *testing.T)`
- `plan:internal/configsync#TestReconcileAll_MovesAcrossModules` -> `func TestReconcileAll_MovesAcrossModules(t *testing.T)`

**Edit:**
- `internal/configsync#HubWideOptions`
- `internal/configsync#ReconcileAll`
- `internal/configsync#ReconcileHubWideAt`
- `internal/configsync#reconcileSparseFile` -> `func reconcileSparseFile(m configreg.Module, dirs configengine.Dirs, path string, layer configengine.Layer, apply, pruneUnknown bool, pending pendingFiles) (result Result, present bool, err error)`
- `internal/configsync#reconcileBaseWorktreeFile` -> `func reconcileBaseWorktreeFile(m configreg.Module, baseDir string, apply bool, pending pendingFiles) (Result, error)`
- `pattern/PATTERN-config-layers.md`
- `PATTERN.md`

**Uses:**
- `plan:internal/yamlengine#AreaLeafMoves`
- `plan:internal/yamlengine#MoveBetween`
- `plan:internal/configreg#RetiredModules`
- `internal/configreg#Modules`
- `internal/configengine#SparseBaseHeader`
- `internal/configengine#KeyName`
- `internal/configsync#writeModuleFile`
- `internal/configsync#Result`
- `internal/loomengine#LoadTapestryConfig`
- `plan:internal/loomengine#LoadMotifConfig`

**Intent:**
Run the cross-module move at the head of every `ReconcileAll` and `ReconcileHubWideAt` call (D2), leave the old files as D3 says, and state the move in `PATTERN-config-layers` (D7).

`crossLayer` names one layer of one directory: `Layer` (the `configengine.Layer` the results report), `Path func(module string) string` (the module's file at that layer), and `Base bool`, true when the file is the strict load's base: the hub base file in the board dir, or a standalone checkout's worktree file.
`moveAcrossModules` runs, for each registered module and each entry of its spec's `CrossMoves`, over that layer's files:
it reads the old module's file, absent skipping the entry; builds the leaf table with `yamlengine.AreaLeafMoves(old, nil, entry.Key, entry.Path, entry.ScalarLeaf)`, an empty table skipping the entry; and moves with `yamlengine.MoveBetween` into the owning module's file at the same layer.
An absent new file the move gives a value starts as `configengine.SparseBaseHeader` at a base layer and empty otherwise (D2); a clone and `lym fabric reconcile`, which call `ReconcileHubWideAt` without `SeedDefaults`, create it the same way, and a later seed finds it present.
An old file the move empties becomes, in this order of checks (D3):
the `retiredStub` when its module is one `configreg.RetiredModules` names and the layer is the hub base, written only after the new file is written, unless `RemoveRetiredStubs` is set, when the file is removed at once and reported as one removal result;
removed when its module is a retired one at any other layer (a worktree file, a standalone one included, or a local file), since no later reconcile visits an unregistered module's file;
`configengine.SparseBaseHeader` at any other base layer (the hub `loom.yaml`, a standalone worktree `loom.yaml`);
removed otherwise (a worktree file over a hub base, any local file).
An old file the move does not empty keeps every other key, its comments included.
A file the pass cannot read or parse is a `*FileError` naming the old module when it is registered and an empty `Module` when it is retired, so `hubreconcile`'s `WorktreeError` names the file alone and never `lym config tapestry`, which Card 8 refuses.
`retiredStub` is a comment-only file: `# <old>.yaml: the <old> config module is now <new>; its values live in <new>.yaml.` and a line saying the operator's `lym config reconcile --layer default --apply` from the hub's prime worktree removes this file.
The pass returns one `Result` per file it creates, rewrites, stubs or removes, with the file's module (the retired one included), its layer, `Applied` on an apply, and `Moved` holding one line per leaf, opening with the old file's path as `moveOldKeys`'s lines do, `<old file> moved tapestry.plan.max_bounces to jacquard.plan.max_bounces` or `<old file> dropped loom.discussion.reviewer_fan, since motif.discussion.reviewer_fan is set`, the names rendered through `configengine.KeyName`, so the walk's notice over several worktrees places each line; `Result.ChangedFilesRel` then covers a hub file the pass touched, and `hubreconcile` builds its commits and moved-keys mail from these results (D2).
With `apply` false it writes and removes nothing and reports the same results.
In either mode the pass records in `pending` the bytes it leaves in each file it rewrites, stubs or creates, and a nil entry for each file it removes.
`pendingFiles.read` answers a path's recorded bytes, `fs.ErrNotExist` for a nil entry, and the disk otherwise.
Each read of the document a module's turn reconciles goes through it: `reconcileSparseFile`'s, `reconcileBaseWorktreeFile`'s and `ReconcileHubWideAt`'s own read of a hub base file.
The template reads, `templateUnderBase`, `readTemplateBase` and `primeConfig`, stay on disk: in a dry run they only shape what a turn prunes from a document the pass has already left without the moved keys.
So in a dry run each module's turn judges the document the pass would leave, as it reads that document from disk on an apply, and neither `PruneUnknown`, the forced local prune nor a module's own move reports a moved key as removed.

`ReconcileAll` makes one `pendingFiles` per call and calls `moveAcrossModules` before its module loop, once for the worktree layer (`ConfigFile(baseDir, …)`, `Base` when `boardDir` is empty) and once for the local layer (`LocalFile(baseDir, …)`), and prepends the results; every module's own move, the forced local prune and `PruneUnknown` then meet no key another module's table names (D2).
`ReconcileHubWideAt` makes its own `pendingFiles` and calls it before its module loop for the hub base layer (`ConfigFile(boardDir, …)`, `Base` true) and prepends the results.
A second call over the result finds no old leaf and returns no cross result: a stub and a header-only base hold no key (D2, D3 Bound).
`HubWideOptions` gains a field `RemoveRetiredStubs bool`: when set, `ReconcileHubWideAt` removes a hub base file of a retired module that holds no key, a stub already there after the pass and a file the pass empties in place of its stub, each reported as one applied removal result, so a commit list holds the path once; nothing sets it but Card 8's `reconcileDefaultLayer`, so no walk, clone or `lym fabric reconcile` removes the stub (D3).
The input that reaches the stub branch is a hub `tapestry.yaml` holding only tuned keys; the removal branch is reached by a header-only `tapestry.yaml` with `RemoveRetiredStubs` set.
The file comment of `internal/configsync/configsync.go`, which says a module's move table moves keys, says a cross-module table moves keys first.

`TestReconcileHubWideAt_MovesAcrossModules` is a new tier0 table test in `configsync_test.go`, since the existing `ReconcileHubWideAt` tables reconcile one module per row. Rows:
- the acceptance row, called with `SeedDefaults` off as a clone calls it: a board dir holding `tapestry.yaml` with `{plan: {max_bounces: 2}}`, a header-only `loom.yaml` (the strict load reads loom's review keys) and no `jacquard.yaml`; after it `jacquard.yaml` starts with `SparseBaseHeader` and parses to `{plan: {max_bounces: 2}}`, `loomengine.LoadTapestryConfig` over `configengine.Dirs{Board: boardDir}` with module `jacquard` returns 2, and `tapestry.yaml` is the stub naming `jacquard.yaml`;
- a hub `loom.yaml` holding only `discussion: {reviewer_fan: full, max_bounces: 1}` beside a `motif.yaml` holding `discussion: {reviewer_fan: standard}`: `motif.yaml` keeps `standard` and holds `max_bounces: 1`, the result lists the dropped line, and `loom.yaml` is the header-only base;
- a dry run with `PruneUnknown` on, as `lym config reconcile --layer default` calls it, over a dir holding the first row's `tapestry.yaml` and the second row's `loom.yaml` and `motif.yaml`: it reports the moves, loom's result reports no `Removed` path under `discussion`, and every file stays byte for byte;
- `RemoveRetiredStubs` over a dir holding the stub removes it and leaves `jacquard.yaml`;
- `RemoveRetiredStubs` over the first row's dir moves the value, removes `tapestry.yaml` and reports it in one removal result.
Each applied row runs a second call and asserts it returns no cross result and changes no file.
`TestReconcileAll_MovesAcrossModules` is a new tier0 table test over a worktree under a board dir, with `PruneUnknown` on as `lym config reconcile --apply` calls it:
a worktree `tapestry.yaml` with `implementer: weaver` and `plan_max_bounces: 3` gives a worktree `jacquard.yaml` holding `implementer: weaver` and the nested `plan.max_bounces: 3`, and `tapestry.yaml` is removed;
a worktree `loom.yaml` holding `discussion: opus`, `discussion_max_bounces: 2` and `code: {max_bounces: 4}` gives `motif.yaml` holding `discussion.model: opus` and `discussion.max_bounces: 2`, and `loom.yaml` keeps `code.max_bounces: 4`;
a `loom.local.yaml` holding `discussion: {timeout_min: 30}` gives `motif.local.yaml` holding it, and `loom.local.yaml` is removed;
the same `loom.local.yaml` with `Apply` off: the results report the move, loom's local result reports no `Removed` path under `discussion`, and every file stays byte for byte;
standalone (`boardDir` empty), a worktree `loom.yaml` holding only `discussion: {max_bounces: 1}` and a worktree `tapestry.yaml` holding `implementer: weaver`: the results hold a line ending in `moved loom.discussion.max_bounces to motif.discussion.max_bounces`, `loom.yaml` holds no `discussion` key after loom's own turn fills it from the template, and `tapestry.yaml` is removed.
Both tests write files with `writeModuleFile` and together add about 0.6 s to one tier0 run.

`pattern/PATTERN-config-layers.md` states the cross-module move (D7): its overview line takes the PATTERN changes wording;
"Config reinterpretation" and "Keys the template lacks" say a move table may move a key across modules, run ahead of every module's own move and prune in the same reconciles, and that a retired module's hub base file stays as a header-only stub until the operator's `lym config reconcile --layer default --apply`;
the Layers rule says a reconcile moves a key that any module's move table names, across modules too;
the Local files section adds a reconcile's removal of a local file a move emptied to its listed removals;
and its examples name `jacquard.plan.lenses` and `motif.discussion.lenses` for `tapestry.plan.lenses` and `loom.discussion.lenses`.
`PATTERN.md`'s `PATTERN-config-layers` line becomes, verbatim:

```
- `PATTERN-config-layers` — Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, across modules too, run by `hubreconcile`; a per-task setting is read only via `dobbyengine`'s lookup up the project chain. — [background](pattern/PATTERN-config-layers.md)
```

**ImpactSummary:** Every reconcile entry point now moves cross-module keys first and may create, stub or remove a file of another module; one new HubWideOptions field, off for every existing caller; the two per-file reconcile helpers re-signed, both called only from ReconcileAll.
