---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Two departures from the proposed step. It also flags the prime on a second machine, whose local value would otherwise be neither rewritten nor flagged. It flags through the existing pass over each worktree's deciding value, so a tracked worktree file masked by a local `full` is not flagged: beam.yaml loads there, and the flag text would say it stops loading."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`63605ef9a`): `retiredFlag` says `--layer local` for a hit in a worktree's local file.
  The local-file rows of the three reinterpretation tests expect it.
- **F2** (`63605ef9a`, fixed differently): new `dobbyengine.CarryAutonomyFull`, run by `carryAutonomyFull` in the walk once per machine.
  It rewrites a local `unattended` to `full` in every worktree but the prime, then flags each worktree where `unattended` still decides the value.
  The proposed flag on every tracked worktree file that still sets it was not made, for the reason in the frontmatter:
  `flagRetiredValues` judges the deciding value only, and `retiredFlag` says "beam.yaml stops loading there".
  Pinned by `TestCarryAutonomyFull` and `TestEnsure_RenamesUnattendedInThisMachinesLocalFilesOfAMarkedHub`.
- **F3** (no commit, `_lym` file): `**Blast radius:**` is `hub`, and the migration section says every machine must take the new build together.
  `lym loom validate-description` passes.
- **F4** (`dd666845e`): the run_settings test holds a case with both renamed values, and asserts the mailed line's order.
- **F5** (`ad6d9aaab`): `role-autonomy.md` settles a notice reading `unattended` as `full`.
  The read triggers in `role-autonomy.md` and `orch-role.md` now name any `autonomy:` value other than `false`,
  since an orch with its own autonomy off would otherwise never read the new line.

## Gate repair

The round's own comments had lines that wrapped mid-sentence or reached 120 characters.
`9eeb571ff` rewrites them in `dobbyengine/reinterpret.go`, `dobbyengine/reinterpret_test.go` and `hubreconcile/doc.go`, with no code change.

## Self-check

- fix-code-correctness, LOW, first machine mails a flag and then the rewrite of the same file: fixed (`a74151c5a`).
  The carry's mail now says it settles an earlier notice's flag on a file it rewrote.
  A flag on a file neither pass rewrites still appears in both mails.
- fix-consistency, LOW, load and lookup refusals omit `--layer local`: fixed (`a74151c5a`).
- fix-consistency, LOW, the same two notices: duplicate of the first line, fixed.
- fix-consistency, LOW, `hubreconcile/doc.go` paragraph order: fixed (`a74151c5a`).
- fix-proposal, LOW, stale and duplicate flags: duplicate of the first line, fixed.
- fix-affected-set, MEDIUM, the summary's "flags are unchanged" was false: fixed (`_lym` file, no commit).
- fix-affected-set, LOW, load and lookup refusals: duplicate of the second line, fixed.
- fix-affected-set, LOW, `doc.go` paragraph order: duplicate of the fourth line, fixed.

## Verification

`lym gate test --tier 0 --tier 1` passed with no failures on `dobbyengine`, `hubreconcile`, `hubgeom`, `reedcli`, `configcli`, `configreg`, `landingshed` and `loomcli`.
`orchengine` and `./contracts/...` passed in tier 0 after the F5 commit.
After the gate repair, tiers 0 and 1 passed again on `dobbyengine` and `hubreconcile`.

## Disputed

## Deferred

## Rulings
