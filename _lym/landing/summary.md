# Make the Bolt checkout's config the prime's and fold the prime's into it

Two places read as hub-wide config: each module's file in the Bolt checkout's `_lym/config/`, and the prime's own tracked files in its weft.
This change makes the Bolt file the prime's tracked config, P0's, and ends the per-task chain there.
Every machine has a Bolt checkout, so the chain no longer depends on the prime's weft.

## What changes

- **Layers.** `configengine.Dirs` gains `Prime`.
  Beside a Bolt checkout, a prime has no worktree layer: it stacks the template, the Bolt file, the machine file and its local file.
  `fabricengine.ConfigDirs` sets `Prime` when the location's `.git` entry is its repository's main worktree, read through `dotgit` with no git spawn.
- **Writes.** In the prime, the `config` verb with no `--layer` writes a per-worktree module's Bolt file through the hub write path.
  `--layer worktree` is refused there, and the refusal names the default layer.
  The Bolt `beam.yaml` now takes the per-task keys.
  `configreg.Module.DefaultDenied`, the write refusals built on it, and the seed's strip of those keys are gone.
- **Per-task lookup.** The chain's last place, the prime, carries the Bolt dir.
  It reads the Bolt `beam.yaml` and the prime's local file.
  `hubgeom.OwnSettingDirs` names the own files of the prime or a beam.
  The account set, the account letter check and the max-runs source the hub files show all read through it.
- **Reconcile walk.** `hubreconcile`'s move of per-task keys from the Bolt `beam.yaml` into the prime is replaced by a fold.
  - Inside the hub-wide write, before the reconcile, each per-worktree module's file in the prime's anchor is laid over the Bolt file through `yamlengine.Merge`.
    The prime's value wins on a key both set, and the prime's file is removed.
  - Once the Bolt commit lands, the prime commits the removal under `PrimeFoldCommitSubjectPrefix`.
  - A failed Bolt write restores the prime's files.
  - A prime mid-merge, or a prime file with uncommitted changes, is left alone, and the stamp stays stale.
  - A rejected removal commit is unstaged and leaves the stamp stale, and the next walk commits the removal still on disk.
  - The prime's `beam.yaml` takes the per-worktree value renames before it folds, since the Bolt file gets none once its once-per-hub marker is set.

## Design decisions

- **Every module, not `beam` alone.** The decision names the prime's weft config as a whole.
- **Worktree-wide keys become every worktree's default.** Every worktree already stacks the Bolt file, so a worktree-wide key the prime set (`beam.max_runs`, the `loom`, `arras`, `orch` and `weaver` keys) now reaches each beam and task that does not set it.
  No prime-only layer remains, since that would bring back a second hub-wide place.
- **The prime wins the fold**, because its file is what the prime ran on.
  The Bolt file's comments and key order are kept.
- **Removal commits after the Bolt commit.** The prime's files are removed on disk inside the Bolt write, and their removal is committed only after the Bolt commit lands.
  A failure then leaves a value in both places, never in neither.
- **Old builds.** A build older than this one ignores the per-task keys in the Bolt `beam.yaml` and reads the prime's files, which the fold removed.
  Its own reconcile would move those keys back from the Bolt file into the prime, and this build's next walk folds them again.
  Every machine of a hub should run one build.

## Tests

- `configengine`'s layer table pins the prime's missing worktree layer.
- `configcli`'s layer rows pin the prime's default write and its refusal of `--layer worktree`.
  They also pin a per-task key written to the Bolt file.
- `dobbyengine`'s per-task rows pin that the prime's place reads the Bolt file over a worktree file in its anchor.
- `hubreconcile`'s `planPrimeFold` rows cover folding, holding and commit-only files.
- Its integration flows cover four cases:
  - the fold, with the prime winning;
  - a prime the fold must leave alone;
  - a failed Bolt write that restores the prime;
  - a rejected removal commit retried on the next walk.
- Hub fixtures elsewhere now seed the prime's values in the Bolt checkout.

## Merge danger

**Door:** one-way
**Blast radius:** config
