# A new beam drops the account keys its beam.yaml forked with

A beam's records branch forks from its parent's, so a new beam's `_lym/config/beam.yaml` started as a copy of the parent's.
When the parent set `beam.account` or `beam.task_account`, the copy carried them,
and the per-place lookup in `dobbyengine` read them as the beam's own setting.
The beam then stayed on the values its parent held when it was created,
and a later `lym claude account set` in the prime or the parent beam no longer reached it.
`docs/reference/claude-accounts.md` says a beam that sets no account of its own follows the place above it.
`lym claude account set` makes the copy likely: it writes `task_account` into the prime's `beam.yaml` when the prime set none.

## What changes

- The pawl run's beam mark (`MarkBeam` in `internal/loomcli/pawlwiring.go`) first calls `dropForkedAccounts`.
  While the pair is not yet marked a beam, it removes both account keys from the pair's worktree `beam.yaml` through `configengine.Unset`.
  It then commits the removal on the pair's records branch; Beam-Up's next step pushes it.
  The beam's other keys stay.
- A pair already marked is left as it is, so a re-run of Beam-Up and an adopted beam keep the keys their file sets.
- A key the worktree's local override file holds is left in the worktree file too, since the local file wins there.
- A landing's config-change notice (`configChangeNotice` in `internal/landingshed/finalize.go`) no longer names `beam.account` or `beam.task_account`.
  Before, it skipped only `beam.autonomy`.
  Each of the three is the worktree's own setting, so a beam that lands after the drop does not ask its parent to remove its keys.
- The package docs of `pawlengine`, the `MarkBeam` seam's comment and the accounts reference state the drop.

## Design decisions

- The drop covers `beam.account` as well as `beam.task_account`.
  The copy freezes both the same way: a beam's orch reads its own `account` first,
  and the reference promises that a beam with no `account` of its own follows the new value set above it.
- The drop runs at the first beam mark and not in `fabricengine`'s fork.
  Fabric knows nothing of `beam.yaml`'s meaning.
  The first mark is the one point where the pair is certainly a new beam whose file nobody has set yet.
- A copied value cannot be told apart from the same value set on purpose,
  but no one can set a value for the beam before its pair exists, so every account key in the file at that point is a copy.

## Tests

- `TestPawlDeps_MarkBeamDropsTheAccountsTheBeamForkedWith` (`internal/loomcli`) seeds the prime's `beam.yaml` with both account keys and `max_runs`, forks a pair and runs the production mark seam.
  It checks that neither account key is the beam's own afterwards, that `max_runs` stays, and that the drop is committed.
  It then checks that an `account` written after the mark survives a second mark.
  Before the fix, both keys stay in the beam's file after the mark.
- `TestFinalize_ConfigChangeNotice` (`internal/landingshed`) gains the two account keys in its row for the beam's own keys, which queues no notice.

## Merge danger

**Door:** one-way
**Blast radius:** beam

The drop removes committed keys from the `beam.yaml` of each beam created after the merge; a revert stops further drops but does not put those keys back.
