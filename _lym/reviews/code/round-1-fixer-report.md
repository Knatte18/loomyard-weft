---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The premise holds. The rule now names the skill's topic specs and the intake spec in a shorter form than the proposed text, which made a line of about 150 characters."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed one-sentence comment passes the line-length limit for the longer names, and wrapping it before `which` is refused by the comment lint. Each comment is two sentences in the file's terms."
---

# Fixer report, code review round 1

## Changes

- F1: `plugins/ly/skills/board/SKILL.md` keeps only which verbs refuse a waiting issue.
- F2: `contracts/orchrole/orch-role.md` names `lym board policy notes` for the `user` note rule.
- F3: `pattern/PATTERN-autonomy-table.md` binds the board-policy skill's topic specs and the intake spec to the no-restating rule (fixed differently).
- F4: `_lym/landing/summary.md` gives the blast radius as `agents`; `lym loom validate-description` passes. It is a run record, so it is not committed.
- F5: `contracts/specs/specs.go` says what each of the five board-policy spec-name constants is (fixed differently).
- Gate finding: `lym board policy` with no verb, or with an unknown one, ran the board's config setup and failed outside a repository.
  `internal/boardcli/cli.go` skips that setup for the group.
  `TestCLITree_EveryCommand` failed on `board_policy/bare` and `board_policy/bogus` before the change and passes after it.
- Self-check finding: `internal/heddleengine/shipped.json` names `lym board policy tasks` for the trial rule.

No test was added or changed.

`TestStartCapture/an_unreadable_wait_record_keeps_a_queued_child_queued` in `internal/driftengine` failed in the first gate run and passed in the later whole-diff runs.
The branch does not change that package, and nothing was done about it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `shipped.json` pointer to the board policy by description: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
