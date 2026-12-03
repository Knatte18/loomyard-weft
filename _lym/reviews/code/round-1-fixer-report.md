---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: disputed
    ground: premise false
    rebuttal: "snapshotConfig reads the local override files as well as the files in _lym/config: it adds configengine.LocalFile for every registered module and for every cross-move module. snapshotAnchors and reconcileWorktree both take their snapshot from it, so configChangeDrafts finds each local file in prior and records its rewrite in the local layer. The proposed helper would capture the same paths a second time."
    evidence:
      - internal/hubreconcile/walk.go:692
      - internal/hubreconcile/walk.go:697
      - internal/hubreconcile/walk.go:413
      - internal/hubreconcile/events.go:83
      - internal/hubreconcile/events.go:53
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1 (`715035d95`): `openingSlug` in `internal/creelengine/slackpost.go` trims the colon that ends the slug word, and its comment says so.
  A lone `:` trims to "", so no separate empty check was needed.
  `TestOpeningSlug` now uses the colon forms for held, merge ready and split ready, and adds the keyless severe halt row.
  The old first-line row stays as `SlugOnFirstLine`.
  Red check: run before the code change, `Held`, `MergeReady`, `SplitReady` and `SevereHaltUnkeyed` failed with `= "fix-login:"; want "fix-login"`.
- F4 (`e908969fa`): the sentence in `internal/hubevents/doc.go` is replaced as proposed.
- F5 (`292c5a1c8`): `chaseStall` records the chase event only when the send succeeded, and `ChasedAt` is set as before.
  Its comment and `internal/dobbyengine/doc.go` state that a chase with no orch strand writes no event.
- Self-check, F5 regression row (`b3eda8383`): `TestRecordEvents_DobbyActs/AChaseThatFindsNoOrchStrandIsNotRecorded`.
  Red check: with the record call moved back inside the old branch, the row failed with an extra `chase task` event.
  The break was restored and `git status` was clean.
- Self-check, change description: `_lym/landing/summary.md` now says the record holds the config rewrites of `lym config` and hubreconcile, not every config change.
  `lym loom validate-description` passes.

Tier0 passed on `internal/creelengine`, `internal/dobbyengine` and `internal/hubevents` after the three fixes.
After the regression row was added, tier0 passed on `TestRecordEvents_DobbyActs`.

## Self-check

- fix-code-correctness, LOW (no test failed with the F5 change reverted): fixed.
- fix-consistency, LOW (the change description still said every config change is recorded): fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

- F2, premise false: see the frontmatter entry.
  `snapshotConfig` appends `configengine.LocalFile(anchor, module.Name)` beside each `ConfigFile`, and the same pair for each cross-move module.
  The directory listing of `_lym/config` it starts with is only one of its two sources.

## Deferred

None.

## Rulings

None.
