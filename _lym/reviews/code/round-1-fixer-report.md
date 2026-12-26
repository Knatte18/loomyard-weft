---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "A missing assets file does not show that the restore wrote elsewhere, since an earlier restore can leave one beside the project; after the restore the project's ProjectAssetsFile property is read with dotnet msbuild, and the proposed error is returned when it names another path and no lock file stands beside the project."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Stamping only when the assets file is older than the earlier project time misses a restore that rewrites the assets file after a mid-restore edit; the file also gets the earlier time whenever the project's time changed during the restore."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1 and F3: `placeTier` hands a failed read of the dependencies to the new `placeUnsendable`.
  A call with no local candidate is refused on every such error but `errOverFrameCap`.
  The package doc's sentence on other send failures now says "unless the call waits on peers alone".
- F2: `ErrRestoreElsewhere` in `lymnet/farmcaller/nugetrestore.go`, returned by `restoreProject`,
  and passed on by `farmDependencies` without the advice to restore again.
  A lock file beside the project makes such a restore succeed.
  The finding's unverified fact holds: with real `dotnet` under `UseArtifactsOutput`,
  the lock file is written beside the project.
- F4 and F5: `restoreProjects` names the time bound and keeps a failed restore in `execution.restoreErr`.
- F6: `stampRestoreResult` stamps the assets file with the project time read before the restore.
- F7: `docs/gate-farm.md` names every refused call and limits the finalize exception.
- F8: `internal/envconfig/doc.go`. F9: `lymnet/farmserve/doc.go`.
- `_lym/landing/summary.md` updated to the new behaviour; `lym loom validate-description` passes.

No test was added or changed, so none was red-checked and no `Loosened-Check` line is needed.
The guard gate over the changed packages passed, and so did
`TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` in tier 1.
A temporary probe test, removed before the commits, showed with real `dotnet` that a plain restore passes,
that artifacts output with a stale assets file gives `ErrRestoreElsewhere`, and that adding a lock file passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, finalize exception in `docs/gate-farm.md` too broad: fixed (merged with fix-proposal 1).
- fix-code-consistency, LOW, `restoreProject` doc comment stale: fixed.
- fix-proposal, MEDIUM, the same finalize sentence: fixed.
- fix-proposal, LOW, a stale assets file hides output written elsewhere: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
