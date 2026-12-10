# Make the Bolt checkout's config the prime's own tracked config

A hub had two places that both read as hub-wide config:
the repo defaults in the Bolt checkout's `_lym/config/<module>.yaml`, and the prime's own worktree files in its weft.
This change makes the Bolt checkout's file the prime's tracked config, P0's, and removes the prime's worktree layer.
The config chain that resolves a worktree up through its parents is unchanged and now ends at the Bolt file.

## What changes

- **The prime has no worktree layer.**
  `configengine.Dirs` gains `Prime`, which `fabricengine.ConfigDirs` sets when the worktree is its repository's main worktree beside a Bolt checkout.
  `configengine.LayerFile` then gives no worktree file for any module, so the prime stacks the template, the Bolt file, the machine file and its local file.
- **`lym config <module>` in the prime writes the Bolt file** for every module, through the hub write path.
  `--layer worktree` in the prime is refused, naming `--layer default`, no layer, or `--layer local`.
- **Per-task beam settings read P0 from the Bolt `beam.yaml`.**
  `TaskSettingPlace` gains `Board`, and the prime's place reads the Bolt file and the prime's local file in place of a worktree file.
  `OwnTaskAccount` and `OwnAccountFile` take a `configengine.Dirs`, and `hubgeom.OwnSettingDirs` builds it for the prime or a beam.
  The board files' `max_runs` source, the account letter scan and `lym claude account set` read the prime's values from there.
- **`DefaultDenied` is gone**, with the refusals of a per-task key in the Bolt `beam.yaml`, the seed's strip of those keys,
  `dobbyengine`'s `HubDefaultSettings`/`MoveHubDefaultsToPrime`/`DropHubDefaults` and `hubreconcile`'s move of those keys into the prime.
- **`dobbyengine.LoadConfig` checks per-task values from every layer**, the Bolt file included.
  A refused value from the Bolt file names that file and `lym config beam --layer default --set <key>=<value>` from the prime.
  So a set of `autonomy=maybe` in the prime is refused before it is committed.
- **The reconcile walk folds the prime's config files into the Bolt checkout** (`internal/hubreconcile/primefold.go`).
  Inside the hub-wide write, each per-worktree module's file in the prime's anchor is merged over the Bolt file and removed.
  The prime's value wins on a key both set, since it is the value the prime ran on.
  Once the Bolt commit lands, the prime commits the removal under `PrimeFoldCommitSubjectPrefix`.
  A failed or skipped Bolt write puts the prime's files back.
  A file is held back, leaving the build stamp stale, when it has uncommitted changes, does not parse,
  or is a `beam.yaml` holding an account number whose letter the committed list lacks;
  in that last case the file is put back to its bytes from before the value rename.
  A removal an earlier walk left uncommitted is committed by the next walk.
- **A prime config file makes the stamp stale.**
  `hubreconcile.Geometry` gains `PrimeAnchor`, which `hubgeom.ReconcileGeometry` fills through `PrimeWithoutGit`.
  `configAwaitsWalk` replaces `repoDefaultAbsent` and also stats each per-worktree module's file there,
  so a prime file restored by an older build's commit is folded by the next verb.
- **A reconcile failure on a prime file** (`WorktreeError.Prime`) names only "fix <file> or delete it, then re-run this command",
  since no config command writes the prime's own files any more.
- **`lym harden sandbox`** commits its `loom.yaml` override into the sandbox hub's Bolt checkout instead of the prime's records.
- **Tests** seed config the prime reads through the new `hubforge.SeedBoltConfig`,
  which replaces the per-package helpers in `webstercli` and `reedcli`.
  `SeedConfig` stays for tests that drive the fold or want later pairs to fork with the layer.
- Docs: `docs/overview.md`, `pattern/PATTERN-config-layers.md`, the package docs and the `hub_max_runs`/`land_notice` template comments describe the Bolt file as the prime's.

## Design decisions

- **Every per-worktree module folds, not `beam` alone.**
  The prime keeps no tracked worktree layer for any module.
- **Worktree-wide keys the prime set become every worktree's default.**
  Every beam and task worktree already stacks the Bolt file under its own,
  so a key such as `beam.max_runs` that only the prime set now applies to every beam and task that leaves it unset.
  There is no prime-only layer, since that would bring back a second hub-wide place.
- Rejected: keeping the config in the prime's weft and mirroring it to the Bolt checkout;
  keeping both stores and showing them as one layer; a full copy per beam with no inheritance.
- Prime detection reads the `.git` entry (`GitDir == CommonDir`) and spawns no git.

## Check by hand

- **Held account number in the prime's `beam.yaml`** (`internal/hubreconcile/primefold.go`, `renamePrimeBeamValues`):
  a number whose letter the committed list lacks is put back and the fold waits.
  `TestEnsure_RenamesLegacyAccountValuesToListedLetters` asserts three walks: held, renamed in the prime, then folded as a letter.
  Check that this sequence settles on a real hub with `claude.account_letters` set.
- **Prime file that does not parse** (`foldPrimeConfig`):
  the fold holds it, but the walk then fails at the prime's own worktree step, which parses the same file.
  The error ends with "fix <file> or delete it, then re-run this command",
  so `lym beam start`, `lym batten run` and adopt check fail until the file is fixed.
  Check that this way forward is acceptable.
- **Prime file that comes back after the stamp** (`internal/hubreconcile/walk.go`, `configAwaitsWalk`):
  covered by a walk in `TestEnsure_FoldsThePrimesConfigIntoTheBoard`.
  When `PrimeWithoutGit` fails, `PrimeAnchor` is empty, the check is skipped with a warning, and such a file waits for the next build's walk.
- **Test fixtures that still seed the prime's weft** (`internal/hubforge/seed.go`):
  the loomcli smoke fixtures in `smoke_helpers_test.go` stay on `SeedConfig`, since they seed before `AddPair` and read only in the pairs.
  The moved fixtures were not checked one by one against a red run.
  The orchcli smoke tests and the loomcli smoke and parked-resume tests above tier 1 were not run; run them.
- **Mixed builds across machines.**
  An older build reads P0's per-task values from the prime's weft file, which this walk removes,
  so it falls back to the template for them until it is upgraded.
  An older build's walk may also move per-task keys from the Bolt `beam.yaml` back into the prime;
  this build's next walk folds them again.

## Merge danger

**Door:** one-way
**Blast radius:** config
