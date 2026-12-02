```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each Decision run end to end on one concrete case, checking the end state against the Decision's stated purpose.

**Decisions checked**
- **D1**, the `loom` move table losing its flat `discussion_*` names: purpose **not met**. The old scalar `discussion: <model>` is not a `discussion_*` name, so nothing owns it (F1).
- **D2**, the first-walk cross-module pass on the hub base `tapestry.yaml` (`plan.max_bounces: 2`), plus `lym fabric reconcile` and a clone on a hub not yet walked: **met only in the walk**. Under `lym fabric reconcile` and clone the pass is handed an absent `jacquard.yaml`, and the record never says the pass creates it (F2).
- **D2/D3**, the worktree `tapestry.yaml` holding `implementer: weaver` and a flat `plan_max_bounces`: the values land in `jacquard.yaml` and the flat name nests. **Partly met**: the removal and the hub stub rewrite are not reported in any `configsync.Result`, and the commit lists are built from those results (F3).
- **D3**, the hub `loom.yaml` as it is today: it holds only `discussion:`. **Not met**: after the move it is a zero-byte file, neither "keeps every key but the block" nor the header-only base. A `loom.local.yaml` holding only `discussion:` is left empty (F4).
- **D4**, `run_settings` `{tapestry: {implementer: weaver}}` through `carryMovedRunSettings`, then `MoveRunSettings` and `MoveSettings`: **met**.
- **D4**, a profile `tapestry` recipe block `{loom: {discussion}, tapestry: {plan}}` on a fresh hub: the block move runs in `ReconcileHubWideAt` before `applyReinterpretations`, and the derived `jacquard` block leaves out `motif`. **Met**.
- **D4**, `PrepareRunSettings` on `{tapestry: …}` written by an older build: `Lookup` fails unless the in-memory move runs first, which D4 asks for. **Met**.
- **D5**, `lym config loom --set discussion.x`: refused, naming the new key. A worktree `loom.yaml` holding `discussion:` warns through `warnUnknownKeys`. **Met**, apart from the command-name issue the handler already holds.
- **D6/D7**: prose only, no mechanism to walk.

**Findings**

**F1 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D1/D2.
- **Problem:** D1 drops only the flat `discussion_*` names from `loom`'s move table. That table also maps the bare old key `discussion` (scalar) to `discussion.model`: `"discussion": discussionModelKey` at `internal/loomengine/movedkeys.go:12`, with `discussionModelKey = areaDiscussion + "." + leafModel` at `internal/loomengine/keys.go:92`.
- **Effect:** once `loom`'s template loses `discussion:`, that entry points into a template `loom` no longer has. D2's cross table moves `loom.discussion` whole to `motif.discussion`, so an old scalar `discussion: opus` would land as a scalar where `motif`'s template holds a mapping. That fails the shape check at load.
- **Gap:** D2 gives `jacquard` its own in-module table to nest flat names but gives `motif` none.
- **Fix:** have D1/D2 state that `loom`'s table drops the bare `discussion` entry too, and that `motif` carries an in-module table with `discussion` → `discussion.model`, applied after the cross-module pass the way `jacquard`'s is.

**F2 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D2, Constraints bullet on the new modules' hub base files.
- **Problem:** D2 lists clone and `lym fabric reconcile` among the reconciles that run the cross-module pass. Both call `ReconcileHubWideAt` without `SeedDefaults` (`internal/fabriccli/clone.go:73`, `internal/fabriccli/fabric.go:705`). With it off, an absent per-worktree default stays absent (`internal/configsync/configsync.go:515`).
- **Walk case:** a new build clones, or runs fabric reconcile on, a hub whose `_bolt` still holds `tapestry.yaml` with `plan.max_bounces: 2`. The pass is handed no `jacquard.yaml` to fill. Per D3 it still rewrites `tapestry.yaml` to a stub, so the value is lost unless the pass creates the target.
- **Contradiction:** the Constraint also says the seed runs "before the cross-module pass fills them". D2 runs the pass before any module's turn, and the seed happens inside the module's turn.
- **Fix:** state that the pass creates an absent target file at the same layer (sparse hub base, worktree file or local file), and drop the Constraint's premise.

**F3 — LOW, design.** Location: `_lym/discussion/decision-record.md` D2/D3.
- **Problem:** the walk commits only the paths that `Result.ChangedFilesRel()` names for registered modules. See `internal/hubreconcile/walk.go:267-276` for the hub and `:394-404` for a worktree (worktree-layer results only); `ChangedFilesRel` names `ConfigFileRel(r.Module)` at `internal/configsync/configsync.go:97-106`.
- **Effect:** `tapestry` is no longer registered, so the worktree removal D3 says "goes out in that worktree's reconcile commit" and the hub stub rewrite reach no commit list. The removal is left unstaged in each worktree, and the stub is left uncommitted in `_bolt`.
- **Fix:** have D2 state that the pass reports its own results (old-module files written or removed, and its moved lines) into the commit lists and the moved-keys notice.

**F4 — LOW, design.** Location: `_lym/discussion/decision-record.md` D3.
- **Problem:** this hub's `_bolt/_lym/config/loom.yaml` holds only `discussion: reviewer_fan: …`, read with `cat`. `yamlengine.MoveKeys` returns `[]byte{}` when the root empties (`internal/yamlengine/move.go:121-122`).
- **Effect:** the hub `loom.yaml` becomes zero bytes, not the `configengine.SparseBaseHeader` base. A `loom.local.yaml` or worktree `loom.yaml` holding only `discussion:` is left empty, not removed. `reconcileSparseFile` deletes an emptied file only when `loom`'s own turn moved or removed something (`internal/configsync/configsync.go:380-386`).
- **Gap:** D3 handles emptied files only for `tapestry`.
- **Fix:** have D3 say what an emptied `loom` file becomes: header-only for the hub base, removed for a worktree or local file. The acceptance fixture's hub `loom.yaml` should include the only-`discussion:` shape this hub has.

**Tool calls**
1. `grep` over the `loomengine` move-table functions, `Result.ChangedFilesRel` and `snapshotConfig`: the manifest had neither the move tables nor the commit-list builder.
2. `grep` to locate `movedkeys.go` and the table entries: the first grep missed where the tables live.
3. Read `internal/loomengine/movedkeys.go`: needed `loom`'s and `tapestry`'s actual entries to walk D1/D2.
4. `cat` of `_bolt/_lym/config/loom.yaml` and `tapestry.yaml`, a listing of the worktree config dir, and a grep for `discussionModelKey`: needed the hub's real files and the target of the bare `discussion` entry.

I created no throwaway repositories.
