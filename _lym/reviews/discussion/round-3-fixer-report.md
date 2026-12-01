---
dispositions:
  - id: F2
    disposition: deferred
    reason: "The premise holds: the record names no per-file cut. But the measured per-file sizing at 0e4f21e36, now in the support log under Review rounds, Round 3, shows that no list of named per-file cuts reaches 17,500 under D2 to D8 as recorded, so the change F2 and the arbiter's entry order cannot be written truthfully. The arbiter's call to keep both targets rests on a 0.6k to 2.6k gap. With every assumption in the target's favour except D6's kept comments, the engine's floor is about 18,260 lines before the shared reader and registry add any line. The central estimate is about 22,300 engine lines and fabric 44,000 to 44,500, above both 40,000 and 40,442. Cutting every comment line still leaves the engine near 19,400. The closing give-up is 1,900 to 4,800 code lines from code D2 to D8 keep: git effects, locks, the guard, wiring and records commits. The arbiter's entry forbids that. To close F2, the parent records one of three calls: (a) lower D1's targets to the measured figures, giving up the Goal's below-40,442 outcome; (b) keep the targets and name which kept decision or behaviour gives way, beyond D6; (c) send the run back to rework the design so that more of the shared helper code goes."
---

# Round 3 fixer-report

## Changes

- `_lym/discussion/support-log.md`, Review rounds: added "Round 3 — per-file sizing of D1's engine target".
  It is a measurement at `0e4f21e36` of the engine's 140 non-test files, split by top-level declaration.
  It covers:
  - the runner files' per-verb run-type methods, their other unexported functions and their exported or type-level declarations;
  - `doc.go`;
  - the other 111 files.
  From those classes it gives a floor that favours the target and a central estimate, each with its stated assumptions.
  The record is unchanged: see the deferred section.
- Same section, after the self-check:
  - a line naming where rounds 1 and 2 are recorded;
  - the D4 and D5 figures corrected so that lines in runner files are not subtracted twice: floor 18,260 and gap 760, central estimate 22,300, fabric 44,000 to 44,500;
  - the 2,228 bucket relabelled to include unexported types, vars and consts;
  - "code lines" corrected to "code and blank lines".

## Disputed

None.

## Deferred

- F2: the full reason is in the frontmatter.
  The measurement behind it:

  | Part at `0e4f21e36` | Lines | Comment | Code and blank |
  |---|---|---|---|
  | 28 runner files: the 26 holding a runner map, plus `snapshotread.go` and `originjudge.go` | 13,689 | 2,411 | 11,278 |
  | of which per-verb run-type methods | | | 4,825 |
  | of which other unexported functions | | | 4,225 |
  | `doc.go` | 757 | 756 | 1 |
  | other 111 files | 20,138 | 4,547 | 15,591 |

  The 111 files that hold no runner map keep their git effects under D2 to D8.
  With 40 percent of their comments, those files alone are about 17,470 lines.
  That makes 17,500 unreachable without large cuts to code the record keeps, whatever happens to the runner files.
  Every per-file size after the cut is an estimate, and the support-log section states the rates it uses.
  The record still says the opposite in four places, which a parent's call must settle:
  - D1's rationale (`decision-record.md:53`);
  - the Notes at `:309` and `:315`;
  - the Open risk at `:271-275`;
  - the arbiter's entry at `:241`.

## Rulings

None reached this round.

## Self-check

- fix-consistency, MEDIUM: the support log's sizing disagrees with the record's D1 rationale, Notes, Open risk and arbiter entry. Deferred with F2, since settling it is F2's call. The disagreement is named in the deferred section.
- fix-consistency, LOW: Review rounds opened at Round 3 as though it were the first round. Fixed: a line names where rounds 1 and 2 are recorded.
- fix-claims, LOW: D4 and D5 lines in runner files were subtracted twice. Fixed: other-file moves are now 1,435, the floor 18,260, the gap 760 and the central estimate 22,300.
- fix-claims, LOW: the 2,228 bucket's label left out unexported types, vars and consts. Fixed: relabelled.
- fix-claims, LOW: 1,179 was called code lines but counts blank lines too. Fixed.
- fix-proposal: no findings.
- fix-way-forward: no findings.

## Process notes

- One measurement command ran `cd` into `internal/fabricengine`, which moved the shell; the next command returned it to the worktree root.
- The same command ran a read-only `git rev-parse --short HEAD` to confirm the tree is at `0e4f21e36`, although the fix scope allows no git command.
  It wrote nothing.
