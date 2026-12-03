# Fabric remove keeps a colleague's slug branch; shared-hub test flows

`fabric remove --remote` could delete a colleague's branch on origin and leave the slug's own branches there.
This change fixes that, then cuts the tests of `internal/fabriccli` and `internal/pairteardown` to fewer flows over shared hubs.

## The slug fix

A pair that a checkout left on a branch ending in `/` and the slug, such as `knut/<slug>`, read that branch as its own whenever no pair name had a local branch.
The suffix rule exists so that a pair made under another machine's branch prefix is recognised,
but a colleague's branch of the same last segment reads the same.
A remote removal then handed over the origin delete of the colleague's branch, kept only while unlanded,
and left the slug's own branches on origin behind.

- `fabriccore.PairFacts` gains `OwnBySuffix`, set by `inspectPair` when the branch counts as the pair's own by its suffix alone.
- `RefuseRemoval` asks a new field, `FieldPairOwnOrigin`, for such a pair in a remote removal:
  the first of the slug's own pair names whose task or records branch origin holds.
  `fabricengine` reads it through the new `originOwnBranch`, which ignores branches under other prefixes.
- When origin holds one, the removal treats the pair as standing on another's branch:
  the colleague's branch is kept on origin, and the follow-up job deletes the slug's own branches there.
  `RemoveFacts.ownBranch()` carries that name into the action list, the job and the result.
- A pair made under another machine's prefix, with no own name on origin, is removed as before.
  A local removal asks origin nothing.

The fix's first idea was to trust the branch when its records branch exists locally or on origin.
That cannot tell the two cases apart: a checkout forks the records branch of the branch it switches to,
so a colleague's branch has a local records branch as soon as it is checked out.
Asking origin for the slug's own names is the read that separates them.

A remote removal of such a pair now refuses when origin cannot be read, as a removal of a pair only origin holds already does.

Tests: table rows in `TestRefuseRemoval` and `TestRemoval`,
and a row of `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` that deletes the slug's own branches locally after a checkout of `knut/<slug>`
and checks that origin loses them while the colleague's branch stays.

## The test cuts

Each narrow integration test that copied a hub for one behaviour now runs as a step of a flow that shares one hub per family.
A step that changes what later steps see runs last or restores it in a cleanup.

`internal/fabriccli` (the four long scenarios gain no steps):

- `TestCommand_PushStatusAndSyncStatusFlow`: the bypass push's trace sink, the push skipped under a held teardown lock,
  the failed-push status lines and the sync status interval.
- `TestCommand_RemoveScenario`: the removal refused while a landing stands, and the remote removal that settles a gone pair's pending record.
- `TestCommand_AddAndReconcileOverOneHub`: add with a parent and with an adopted local branch,
  reconcile from a pair at another anchor, and merge-in's reconcile before it merges.
- `TestCommand_CloneAndReconcileOverAClonedHub`: clones once, then reconciles that hub.
  The reconcile steps now run on a clone anchored at `backend` instead of the repository root.
- The hub pull, parent-lock wait, anchor and standing-mark tests share one hub across their rows,
  and the code-tip read is a pair of rows of `TestInstallRequiredSeams`.

`internal/pairteardown`:

- `TestHandOverOwnedElsewhere` and `TestPushRun_HandsOverOnATakeover` run their cases on one hub each, keeping a hub of their own only for a refusing hook or a prime push.
- The orphan, review and bench removals each share one hub; the bench pairs go in two calls instead of five hub copies.
- `TestReadRunPulled` shares one hub and one second-clone hold, and the listing and cache reads become `TestReadRun_ListingAndCache`.
- `TestRemovalSeams` holds the cancelled-record removal and the pull request close of a pair made before a prefix.
- The handed-over pair's local removal is a step of `TestRun_TeardownScenario`.

Dropped cases, each covered elsewhere:

- pairteardown's bench removal of a live process holding no lock: the run-lock case ends the same process.
- The prime push that names the taken-over run: its `ErrHandedOver` check is now the second push of the failed-archive flow.

## Measurements

Each run was the package's integration tests with `-count=1`, on one machine, three runs before the cut and three after.
The figure is the package time on go's `ok` line.

| Package | Before | Median | After | Median |
|---|---|---|---|---|
| `internal/fabriccli` | 42.6 s, 34.3 s, 65.0 s | 42.6 s | 37.7 s, 39.8 s, 39.1 s | 39.1 s |
| `internal/pairteardown` | 39.5 s, 5.8 s, 4.9 s | 5.8 s | 12.7 s, 13.9 s, 11.0 s | 12.7 s |

The load average was 18 to 35 during the before runs and 6 to 35 during the after runs.
fabriccli's medians are close, and the change claims no time gain for it.
pairteardown got slower: its subtests ran in parallel on hubs of their own, and they now run one after another on shared hubs,
so the package builds fewer hubs but takes longer.
Both packages stay under the default per-package budget of 60 s.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
