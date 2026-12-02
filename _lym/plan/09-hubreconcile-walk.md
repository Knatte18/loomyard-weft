# Card 9 — hubreconcile-walk

**Create:**
- `plan:internal/hubreconcile_test#TestEnsure_MovesKeysAcrossModules` -> `func TestEnsure_MovesKeysAcrossModules(t *testing.T)`

**Edit:**
- `internal/hubreconcile#snapshotConfig`
- `internal/hubreconcile#reconcileHubWide`
- `internal/hubreconcile#reconcileWorktree`

**Extends:**
- `internal/hubreconcile/doc.go`

**Uses:**
- `plan:internal/configreg#RetiredModules`
- `plan:internal/configengine#CrossMove`
- `internal/configreg#Modules`
- `internal/hubreconcile_test#newStaleHub`
- `internal/hubreconcile_test#geometryOf`
- `internal/hubreconcile_test#orchMail`
- `internal/hubreconcile_test#boardRunSettings`
- `internal/hubreconcile_test#loomDefaultRel`
- `internal/loomengine#LoadTapestryConfig`
- `plan:internal/loomengine#LoadMotifConfig`

**Intent:**
Make the walk snapshot and commit every file the cross-module pass touches, and pin the whole move in one broad walk test (D2, D3, D4, acceptance).

`snapshotConfig` adds, to the files it records, the worktree file and local file of each old module a registered module's `CrossMoves` names (today `tapestry` and `loom`, `loom` already covered as a registered module), and the hub base file of each `configreg.RetiredModules` entry; `restoreConfig` then puts each old file back and removes each new one when the walk fails after the pass (D3).
`tapestry.local.yaml` is the file this closes, since the snapshot covered local files of registered modules only.
`reconcileHubWide` and `reconcileWorktree` build their commit file lists without duplicates, since the pass and the owning module's own turn may both report an applied `motif.yaml` or `jacquard.yaml`; the worktree commit then carries a removed `tapestry.yaml` as the pass reported it, and the moved-keys mail carries the pass's lines with no change of its own (D2).

`TestEnsure_MovesKeysAcrossModules` is the acceptance's broad tier1 walk test, built on `newStaleHub` like `TestEnsure_MovesOldConfigKeysAndMailsTheMoves`, committing every old place to its fixture before one walk:
- a hub `tapestry.yaml` with `{plan: {max_bounces: 2}}`, and a pair worktree `tapestry.yaml` with `implementer: weaver` and `plan_max_bounces: 3`;
- a hub `loom.yaml` holding only `discussion: {reviewer_fan: full, max_bounces: 1}`, beside a hub `motif.yaml` holding `discussion: {reviewer_fan: standard}`;
- a pair worktree `loom.yaml` holding `discussion: opus`, `discussion_max_bounces: 2` and `code: {max_bounces: 4}`;
- a pair `loom.local.yaml` holding `discussion: {timeout_min: 30}`, a key the local layer accepts at a value other than the template's, and a pair `tapestry.local.yaml` holding `plan: {timeout_min: 30}`;
- a board entry whose `run_settings` hold `tapestry.implementer` and `loom.discussion.max_bounces`, committed as `board.json` through `gitkit.CommitFile` the way `commitOldRunSettings` commits its fixed settings, and a `profiles.yaml` whose `light` profile's `tapestry` and `jacquard` recipe blocks hold both.
After the walk it asserts: loads of `jacquard` and `motif` in the pair return `implementer: weaver`, `plan.max_bounces: 3`, `plan.timeout_min: 30`, `discussion.model: opus`, `discussion.max_bounces: 2` and `discussion.timeout_min: 30`; the hub `motif.discussion.reviewer_fan` is still `standard` and the hub `motif.discussion.max_bounces` is 1; the worktree and local `tapestry` files and `loom.local.yaml` are gone, the hub `tapestry.yaml` is the stub naming `jacquard.yaml`, the hub `loom.yaml` is the header-only base, and the worktree `loom.yaml` keeps `code.max_bounces: 4`; `boardRunSettings` and the hub `profiles.yaml` hold only `jacquard` and `motif` module names, and no profile's `jacquard` recipe block holds a `motif` module; `orchMail` holds lines ending in `moved tapestry.plan.max_bounces to jacquard.plan.max_bounces` and `dropped loom.discussion.reviewer_fan, since motif.discussion.reviewer_fan is set`, each opening with its old file's path; and `assertClean` holds for the board, the prime and the pair checkouts, so each created, rewritten and removed file reached a commit.
A second walk changes no file and commits nothing.
A last step, as the failed-walk step of `TestEnsure_MovesOldConfigKeysAndMailsTheMoves` does, sets up a failing walk.
It removes the pair's `jacquard.local.yaml`, which the first walk created, so the pass creates that file afresh;
it then gives the pair a new `tapestry.local.yaml` holding `plan: {timeout_min: 30}` and a worktree `weaver.yaml` that does not parse, committed in the pair the way that step commits its broken `loom.yaml`.
`weaver` is a per-worktree module the cross pass does not read, so `ReconcileAll` fails in weaver's own turn, after the pass has moved `tapestry.local.yaml` into a new `jacquard.local.yaml`.
After the failed walk `tapestry.local.yaml` holds its bytes and the pair has no `jacquard.local.yaml` file, pinning both branches of the D3 restore: a recorded file written back and a file recorded as absent removed.
The test is tier1 and adds nothing to a tier0 run.

**ImpactSummary:** The walk's snapshot covers more files and its commit lists drop duplicates; no other walk behavior changes.
