---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer-report, round 1

F2 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- **F1** (`farmwire: fix F1, F3, F5`, then `farmserve: fix F1`).
  A Python package's marker is now `held/<normalized name>/<version>/cp<major><minor>`.
  The tag travels in `farmwire.Dependency.Version`, as the reviewer preferred: `farmwire.WheelVersion(version, tag)` forms `<version>/<tag>`.
  `WheelHeldFile` and `isWheelHeldMarker` take and check the tag through a new `pythonTagPattern`.
  `farmlisten`'s `lockedPackage` carries the tag, and its `dependency()` feeds `worktreeDependencies`, `archive` and `holdWheels`.
  The doc sentences of `farmserve/doc.go`, `farmwire/doc.go` and `farmlisten/doc.go` are updated, and so are `TestHeldFiles`, `TestIsDependencyFile`, `TestMissingDependencies`, `TestCacheItemsOfEachLanguage`, the trim test and `uvlock_test`'s `Archive` call.
  `TestMissingDependencies` has the row in which a package held for cp312 is missing for a cp313 request.
  The self-check found a second defect of the per-CPython marker.
  A pure-Python wheel is one flat file that the markers of two CPythons both list, so a trim of the older marker deleted it under the other.
  `cacheItems` now gives such a wheel to the marker used last (`ownSharedWheels` in `internal/farmserve/python.go`), and counts its bytes once.
  `TestCacheItemsOfPythonMarkersSharingAWheelGiveItToTheMarkerUsedLast` pins it.
- **F3** (`farmwire: fix F1, F3, F5`).
  `uvEdge` has an `Extra` field.
  `reachedPackages` walks visits of a package or of one of its extras.
  A lock's own project follows every group as before, and any other package follows its own edges and the extras a followed edge names.
  `farmlisten/doc.go`, the `reachedPackages` comment and `docs/python-hub.md` are updated.
  No test row was added, since the recorded lock holds no registry package's optional-dependencies, and the review marked such a row optional.
- **F5** (`farmwire: fix F1, F3, F5`).
  `markHeldDependenciesUsed` in `farmserve/language.go` runs in `answerLease` after the grant, while the run holds slots, so no trim races it.
  A dependency kind that implements `usageMarker`, which only the uv-lock kind does, touches each held marker.
  `python.go`'s `cacheItems` comment and the `farmserve/doc.go` trim paragraph say last use is the latest grant that named the package.
- **F4** (`gatecli: fix F4`).
  `internal/gatecli/farmdoc.go` names the language through the table's row, adds the anchor-toolchain drain, extends the dependency paragraph and lists the Python local causes.
- **F6** (`farmlisten: fix F6`).
  `TestWorktreeDependencies` has a `toolchainVersion` field and the no-uv.lock row, and the separate test is deleted.
- **F7** (`gatecli: fix F7`).
  `TestListenerDrainCause` has a `provisioned` field, and the did-not-read case is a row.
- **F8** (`gatecli: fix F8`).
  `TestFarmBar` gives every row a `t.TempDir()` request root, and the python row's want holds the `{root}` placeholder for its path.

## Red-checks

Each was broken in the working tree, run through `lym gate test` on the package, and restored.
`git diff` was empty after each restore.

- `TestWorktreeDependencies/APythonHubWithNoUVLockIsRefused` failed with the `readUVLock` message changed.
- `TestMarkHeldDependenciesUsed` failed with `markUsed` skipping every marker.
- `TestMissingDependencies/APythonPackageHeldForAnotherCPythonIsMissing` failed with `WheelHeldFile` fixing the tag at cp312.
- `TestListenerDrainCause/AnAnchorToolchainTheListenerDidNotReadAtStart` failed with the drain message changed.
- `TestFarmBar/a_python_hub_whose_worktree_holds_no_uv.lock_stays_local` failed with `dependencyCause` reading an empty root.
- `TestCacheItemsOfPythonMarkersSharingAWheelGiveItToTheMarkerUsedLast` failed with the owner rule keeping the first marker.
- The `TestHeldFiles` and `TestIsDependencyFile` rows were not broken apart: they pin the marker path and tag form, and the cp313 row above breaks with the tag.

## Self-check

- fix-proposal, BLOCKING: a trim of one CPython's marker deletes a wheel the other still lists. Fixed with my own addition to F1, `ownSharedWheels`.
- fix-code-correctness, MEDIUM: the same defect, merged with the one above.
- fix-proposal, LOW: `listed` must stay correct across markers. No change: `ownSharedWheels` leaves `listed` as the union of every marker's wheels.
- fix-code-correctness, LOW: the Go row of `TestMarkHeldDependenciesUsed` could not fail. Fixed by dropping it.
- fix-consistency, LOW: `Dependency.Version` has no comment on the Python form. Fixed.
- fix-consistency, LOW: `docs/gate-farm.md` says nothing of wheels per CPython. Fixed with one sentence.
- fix-affected-set: no findings.

## Gate findings

The verify run failed `gatecli.TestFarmPair` in tier1, and I made no change for it.
Its `ssh -G` call exits 255 with `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`, so the root-destination refusal never appears.
That file is a symlink on this machine, and the failure sits in the machine's ssh configuration, not in the repository.
This round changed no file the pair test or the pair verb reads: `git diff` against the merge base shows no change under `internal/gatecli/pair*`.
Only a change to the machine's `/etc/ssh` files, which is outside my write surface, can clear it; the parent or operator must make it or accept the failure.
The same failure came back in the next verify run (`verify-10.log`).
In my own shell `ssh -G root@127.0.0.1` succeeds and the target file is `root:root` mode 644, so the failure depends on the environment the verify run uses, such as a user mapping that makes that file look wrongly owned.
That points further from this round's code.
A third verify run (`verify-11.log`) failed the same way.
I then ran `lym gate test --tier 1 ./internal/gatecli -- -run '^TestFarmPair$'`: the gate placed it on the farm machine septim, where it fails with the same message.
With `--host local` the same test passes on this machine (`1 passed 0 failed`).
So the failure is the farm machine's `/etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf` ownership or mode, and the fix is on that machine, outside this repository.

## Disputed

None.

## Deferred

None.

## Rulings

None.
