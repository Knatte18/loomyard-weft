---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1, F2, F3, F4 (one commit, shared files): `internal/boardengine/project.go`, `board.go`, `doc.go`, `project_test.go`, `internal/boardcli/cli.go`, `doc.go`, and `_lym/landing/summary.md`.
  - F1: `checkProjectRules` now judges a loaded project as removed when it is gone or no longer a project; the refusal ends "then remove the project or change its kind".
    The `remove` help line and the engine doc say a kind change is judged the same way.
    New row `KindChangeAwayFromProjectWaitsForEveryMemberToBeDone` in `TestProjectMembers`; no other rule refused the kind change first.
  - F2: `ListMembersBrief` loads the store unless the stat reports not-exist, and returns the load error.
  - F3: under `root`, `ListMembersBrief` keeps every entry whose project names no project entry; doc comment, `list` help, `--project` flag text and both `doc.go` files say so.
    `RemovalWaitsForEveryMemberToBeDone` now asserts the root listing holds `m`, `p2` and `paired` after `p1` is removed.
  - F4: engine doc names `remove` and a kind change for the new rule and states that a merge keeps its stricter refusal counting done members; `summary.md` says the same and passes `lym loom validate-description`.
- F5: `plugins/ly/skills/board/SKILL.md` teaches the project column, `--project <slug>` and `root`, `get`'s `members`, and the `--project` example.
  A second commit adds the root widening the fork reported stale.
- F6: removed the duplicate `list --project outside` refusal check from `stepProjectMembers` and its doc comment.

Red-check, run through `lym gate test ./internal/boardengine -- -run TestProjectMembers` with the fixes broken:

- `KindChangeAwayFromProjectWaitsForEveryMemberToBeDone` failed with `error = nil; want a refusal`.
- `RemovalWaitsForEveryMemberToBeDone` failed with `m`, `p2` and `paired` missing from the root listing.
- Each break was restored by editing; `git diff` was empty afterwards.

Gate repair: three comments the round added wrapped mid-sentence in `internal/boardengine/board.go`, `doc.go` and `project.go`.
They are rewritten one sentence per line, and the tier0 gate passes again (1079 passed, 0 failed).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the skill's `--project root` line was narrower than the code — fixed as proposed, commit after the group commits.
- fix-consistency, LOW: refusal text reads oddly on a `remove` — not raised by the lens; the reviewer prescribed it, no change.
- fix-proposal, LOW: same skill line as above — duplicate, fixed once.
- fix-affected-set, LOW: same skill line as above — duplicate, fixed once.

## Disputed

None.

## Deferred

None.

## Rulings

None.
