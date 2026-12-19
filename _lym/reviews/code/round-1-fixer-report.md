---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The code and doc change are as proposed. The test checks the Bolt name through NamedWorktreeForWrite on a plain directory instead of ResolveWorktree after `git init`, because the extra git calls took internal/lymcwd past its tier1 cost baseline."
  - id: F2
    disposition: fixed-differently
    reason: "A sentinel, ErrRecordsSiblingMissing, is wrapped by the refusal, and lymcwd.ResolveForCleanup holds the fallback, so the three cleanup sites do not each repeat it. CodeWorktrees, PairCompleteAt and taskWorktreeComplete behave as proposed. The test is in internal/fabriccli so it also drives the removal. The unverified point: `lym fabric remove` completes for such a pair only with --force."
  - id: F3
    disposition: fixed-differently
    reason: "Blank and absent markers are told apart as proposed. For a missing sibling the way forward is `lym fabric remove --force`, since a plain remove refuses the pair as dirty, and `lym fabric reconcile` is named first for a deleted records worktree."
  - id: F4
    disposition: fixed-differently
    reason: "The three callers use a new lymcwd.NamedWorktreeForWrite, which applies the refusal to a worktree with a directory in the hub, instead of ResolveWorktree. It spawns no git, resolves no symlinks and works on the plain-directory layout internal/hubgeom tests use."
  - id: F5
    disposition: fixed-differently
    reason: "summary.md is rewritten to what the code does. It does not say every location in an unmarked worktree is refused, because NamedWorktree's other callers still get the root."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, code round 1

## Changes

Commit `4874ecea6` (F1, F2, F3, F4, F6, F7) and commit `a7107109a` (self-check).
`_lym/landing/summary.md` carries F5, and `lym loom validate-description` passes.

- `internal/lymcwd`: the Bolt checkout and a records sibling keep `"."`;
  new `ErrRecordsSiblingMissing`, `ResolveForCleanup` and `NamedWorktreeForWrite`;
  the refusal text tells a missing sibling, a blank marker and an absent marker apart;
  the package doc names the old-suffix gap.
- `internal/fabricengine/codeworktrees.go`: a pair with no records sibling is skipped from the listing and reported incomplete.
- `internal/battencli`: `taskWorktreeComplete` reports such a pair present and incomplete;
  the orphan-pair listing uses `ResolveForCleanup`.
- `internal/pairteardown`: the bench-pair loop, `taskLocation` and the run reader use `ResolveForCleanup`.
- `internal/hubgeom`, `internal/beamcli`: the dobby paths and the root-driven describer use `NamedWorktreeForWrite`.
- `docs/overview.md`, `docs/shared-libs/lymcwd.md`, `pattern/PATTERN-cwd-resolution.md` follow.

### Red checks

- `TestResolve_AnchorScenario`: with the exemption removed, both new rows got `ErrAnchorNotRecorded`.
- `TestDobbyGeometry`: with `DobbyGeometry` back on `NamedWorktree`, the unmarked worktree returned a nil error.
- `TestCommand_APairWithNoRecordsSiblingIsIncompleteAndRemovable` (tier1), each broken in turn:
  `PairCompleteAt` and `CodeWorktrees` returned the refusal; `remove --force` exited 1 without the cleanup fallback;
  the marker assertion after `reconcile` failed with the records recreation disabled.

No test was added for these changed branches, so none is red-checked:
`taskWorktreeComplete`, the orphan-pair listing, the bench-pair loop, the run reader, `namedDobbyBeamDir`,
`drivenDescriber` and the blank-marker wording.

The last tier1 runs that included `internal/fabricengine` skipped host-capability tests (no Landlock ABI);
they cover the confined git start, which this round does not change.

### Observed, not changed

A plain `lym fabric remove` of a half-made pair writes `.lym/` into the code worktree and then refuses it as dirty.
The pair resolved to its root before this branch too, so `--force` is the way through, as the batten refusal already says.

## Self-check

- fix-code-correctness, MEDIUM, `ResolveForCleanup` doc claimed no files are written under it: fixed-differently;
  the doc now states that removal writes there, and the writes themselves are unchanged.
- fix-code-correctness, LOW, the missing-sibling refusal offered no reconcile: fixed.
- fix-code-consistency, MEDIUM, `taskWorktreePresent` still reads a half-made pair as absent: disputed (see below).
- fix-code-consistency, LOW, the run reader kept `ResolveWorktree`: fixed.
- fix-code-consistency, LOW, summary.md overstated who calls `ResolveForCleanup`: fixed.
- fix-proposal, BLOCKING, the refusal sent a deleted records worktree to `remove --force`: fixed-differently;
  `reconcile` is named ahead of removal, after the advice to run the command again, and a test covers that reconcile restores it.
- fix-proposal, LOW, the same doc claim as the first line: fixed-differently, merged with it.

The fix-code-consistency fork did not check `NamedWorktree` callers outside the dobby-path family for writes.

## Disputed

- Self-check, fix-code-consistency MEDIUM (`taskWorktreePresent`): ground `every fix worse`.
  Its contract is that a path which stands but does not resolve reads as gone, so that verbs do not fail on it
  (`internal/battencli/wire.go:264-283`).
  Reading a half-made pair as present would make the verbs behind it, such as the teardown push at
  `internal/battencli/teardownpush.go:22`, resolve it and fail with the refusal.
  Worktree creation still reports the pair as incomplete, through `taskWorktreeComplete`.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
