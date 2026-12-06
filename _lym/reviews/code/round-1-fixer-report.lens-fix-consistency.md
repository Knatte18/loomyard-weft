```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set (the `Bolt` doc comment, the `hubWideRoles` comment and the change description) for twin text left stale.

no findings

- The grep for the old prime reason ("no task pair", "task pair to narrow to") found no stale twin of the replaced `hubWideRoles` sentence. The two hits in `internal/websterengine/reset.go` and `reset_test.go` are unrelated uses of "no task pair".
- The new `hubWideRoles` wording agrees with the reason the summary gives for `NarrowsToPair`, the package doc and the overview. It names the prime's verbs creating, starting, landing and removing task worktrees and acting across them.
- The `Bolt` field's list now names the board, specs, stencils, config and machine-local state. The summary's third bullet matches: the overview and package doc already stated the grant, and the field comment now names the config, stencils, specs and board.

Tool calls:
1. `grep -rn` for the old prime-reason phrasings across `.go` and `.md` files. My context had none of those files outside the changed ones.

I created no throwaway repositories.
