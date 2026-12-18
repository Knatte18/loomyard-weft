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
---

# Fixer-report, round 1

## Changes

- F1 (`internal/boardcli/verbs_test.go`): the unlisted-hub upsert now requires the session name and the substring `no orch of the entry's beam`; the `t.Errorf` names both.
  Red-checked: `refuseSandboxProfile` returned nil for an unlisted hub, and `lym gate test --tier 1 ./internal/boardcli -- -run TestCLI` failed the subtest at `verbs_test.go:1453`, since the task-creation refusal lacks the substring.
  The break was restored, and `git diff` was empty afterwards.
- F2 (`docs/overview.md`): the sandbox write sentence and the `internal/sandboxhub/` tree line name setting a task's profile.
  The self-check found two sibling lists with the same gap; `internal/creelconfig/doc.go` and `internal/boardengine/doc.go` now name the profile too, in a commit of their own.
- F3 (`internal/boardengine/config.go`): `Config.SandboxOwnerRun`'s doc no longer names `Board.SandboxOwnerRun`.
- F4 (`internal/boardcli/runsettings.go`): the permit-failure refusal gives the session, then the cause wrapped with `%w`, then a way forward; the function's doc line matches.

Each finding has its own commit.
`lym gate test --guards` passed on the changed packages, and `lym loom lint-comments` was clean.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-code-consistency, LOW: `internal/creelconfig/doc.go:17` and `internal/boardengine/doc.go:608` omit the task profile. Fixed as proposed.
- fix-code-consistency, LOW: `plugins/ly/skills/board/SKILL.md:155` listed as seen only, since the review rejected it. Not changed, and no change was owed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
