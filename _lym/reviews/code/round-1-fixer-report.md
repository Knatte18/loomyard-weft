---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The numbering test is Dependencies.Pending as proposed. The held branch of the Queue cell was not left on unmetHandles: it would list a dependency the board no longer holds as one of the holders, so it names the pending slugs alone."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The expectation that every other value reads is false for the broken beam: beam.max_runs is read through dobbyengine.LoadConfig, which refuses a beam.yaml holding autonomy bogus (internal/dobbyengine/config.go, the per-task key loop), so the test wants that beam's MaxRuns unread and the docs state the exception."
  - id: F6
    disposition: fixed-differently
    reason: "Front tasks are grouped by the entry's project key, not by ParentBeam: openFront matches TaskView.Project against the dobby's beam slug (internal/dobbyengine/starts.go), so ParentBeam would block a parent's tasks for a front task filed in a plain project, which the dobby never does."
  - id: F8
    disposition: fixed-differently
    reason: "A reconcile re-renders once, not once per rewritten module, since each render writes the whole board and starts a push. The unverified field is Result.Applied, which reports a file written or deleted (internal/configsync/configsync.go)."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1, F3** (`c7d9b7f14`): the four warnings render their keys with `configengine.KeyName`.
  A beam whose chain, origin record, worktree resolution or landing record does not read stays in `Beams`, losing only what that read feeds.
  Only the worktree stat leaves a beam out.
- **F2, F6** (`afe969583`), F2 and F6 fixed differently as above: the Queue cell numbers a released task unless a pending dependency or its parent's open front task holds it.
- **F4**: `_lym/landing/summary.md` now reads `one-way` and `hub`, and describes the changes of this round.
  `lym loom validate-description` passes.
  The file is not committed by this session.
- **F8** (`a4b2ee74a`), fixed differently as above: both reconcile apply paths re-render the board.
- **F9** (`ad0cb59bb`): rows for `--unset`, the gate and beam keys and a dotted key under `profiles` `defaults`.
  The profiles row's unverified facts hold: the copied hub accepts `defaults.darn=solid`, and the default-layer guard passes from the prime.
- **F5** (`b4a2f337f`), fixed differently as above: `TestBeamModes_AFailedReadCostsItsOwnValue`, including the unreadable landing record.
- **F10** (`fb7f0dee1`): an empty commit with a `Loosened-Check` trailer.
  Measured by a temporary test, since removed, that rendered the old fixture's first case at HEAD: no `Hub-wide default:` line and no two-setting mode line in `README.md` or `project-beam-a.md`.

- **F8, comment wrapping**: a later check found two of its comment sentences broken mid-sentence, in `internal/configcli/configcli.go` and `internal/configcli/doc.go`.
  Both are rewritten with one sentence per line.

`lym gate test` over `internal/boardengine`, `internal/hubgeom` and `internal/configcli` passed at tiers 0 and 1 after the last change.

## Self-check

All four forks reported.

- fix-consistency, MEDIUM, `docs/overview.md` Queue sentence stale: fixed.
- fix-consistency, LOW, After cell and Queue cell judge a pruned dependency differently: fixed differently.
  The After column keeps listing the slug, which tells the operator the dependency is gone, and `boardengine/doc.go` now says so.
- fix-consistency, LOW, reconcile doc comments omit the re-render: fixed.
- fix-affected-set, MEDIUM, `docs/overview.md` Queue sentence stale: fixed (same as the first).
- fix-affected-set, LOW, no re-render row for `board.default_recipe`: fixed.
- fix-code-correctness, MEDIUM, "costs only its own cell" overstated for max runs: fixed.
  The two `hubgeom` texts and the change description state the exception; the code keeps reading `max_runs` as the runs load it.
- fix-code-correctness, LOW, pruned dependency under After beside a queue number: fixed differently (same as the second).
- fix-proposal, MEDIUM, "costs only its own cell" overstated: fixed (same as the max runs finding).
- fix-proposal, LOW, pruned dependency under After beside a queue number: fixed differently (same as the second).

## Disputed

## Deferred

## Rulings
