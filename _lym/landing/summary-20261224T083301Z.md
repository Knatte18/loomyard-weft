# Refuse git push in the sessions of a run

lym's own push paths refuse a code commit that adds a secret file, but an agent's raw `git push` passed no such check, and both edit directives allowed it.
The shell guard now refuses `git push` in the sessions lym launches, and the edit directives tell an agent to commit and leave the push to lym.

## Design decisions

- A new `push` row in `internal/shellguard` (`push.go`) refuses the command on both engines.
  Its text says that lym pushes the commits by itself, after it checks them for secret files.
- The refusal is on by default, so a new run role cannot forget it.
  A launch spec opts out with the new `AllowPush` field.
  Only two set it: the orchestrator, which pushes its own branch by hand, and `lym shuttle run`,
  whose hand-written prompt may run in a worktree lym never pushes.
- The operator's own shell is untouched, and no git hook is installed.
- The push reading moved out of the `publish` row, which now covers `gh` alone.
  Sessions with that row get the `push` row too, so they still cannot push.
  The new row also reads a quoted value after `-c` or `-C`, as in `git -c "user.name=a b" push`, which the old reading missed.
- The row reads the command text and cannot tell where a push goes, so it also refuses a push between two throwaway repositories.
  The review forks' instructions now point to `git fetch` instead.
- It is a guardrail, not a barrier: a script file, a git alias or `eval` still passes.
- One role had a raw push of its own: the driver guide deleted a stranded remote code branch with `git push --delete`.
  It now uses `lym fabric cleanup --remote`, with `--apply` only when the report would delete that branch and nothing else.
  Otherwise the driver escalates, so some cases it used to repair now reach the operator.
  No other role needed a push, so no new lym verb is added.
- `git push` with any flags is now a denied form in the scan that keeps refusals, stencils and specs from offering denied commands.
  It replaces the two forced forms, so `git push --force-with-lease` is caught as well.

## Tests

No new top-level test function or test file.
New rows cover the push pattern in `rows_integration_test.go`, and the `AllowPush` exemption in both engines' `manifest_test.go` and in the Codex engine's `guards_test.go` and `prepare_test.go`.
`start_test.go` asserts the orchestrator's exemption.

To check by hand: `git push` is refused in a run's live session and works in the orchestrator's.
Neither was tried in a live session.

## Merge danger

**Door:** two-way
**Blast radius:** hub
