# Let a tented session run worktree code and Claude Code's rm wrapper

A session confined by tenter could not run the worktree's tests on its own machine, could not use `rm`,
and was sent to a host shell, which an agent cannot reach, when it tried `git revert`.

## What changes

- **Code a session starts inside its tent runs in a nested tenter start that reaches nothing of the session's account.**
  - `tenting.ForAgent`, called inside a tent, fills the policy's `account_dir` placeholder with an empty directory.
    That directory lies under the temp root, and the temp root's sweep removes it with its owner.
  - `shuttleengine.CodeRunConfinement` removes the account's variables, such as `CLAUDE_CONFIG_DIR`, from that code.
  - The Claude engine no longer makes the account's confined config directory ready when it resolves the account inside a tent.
    Doing so read the real login file, which no grant there reaches, and so refused the start.
- **The agent policy lets a session run Claude Code's `rm` wrapper.**
  - Claude Code writes the wrapper into `rm-guard` in its config directory, where the policy granted read and write alone.
    The kernel refused to run the script, and the shell reported that as `/bin/sh: bad interpreter`.
    `/bin/sh` itself was always allowed.
  - The new grant `claude-rm-guard` gives read and execute on that directory.
  - Each confined start creates the directory first, since tenter gives a grant on a missing path no rule.
    It replaces a link or file a session left there, because tenter refuses a start whose grant passes through such a link.
  - `go.mod` moves tenter to v0.10.0, whose test data holds the same grant.
- **The refusal of `git revert` names a step the session can take**, `git restore --source=<commit>~ -- <paths>`.

## Design decisions

- `git revert --no-commit` stays refused.
  It writes merge results into the code store's objects, which no tent may write, so more than the policy's wording stops it.
- The trial that found the fault reported the `account` grant covering a token file of the `anthropic` route.
  That cause was gone once the real login moved out of the session's config directory.
  The start was still refused, at the read of the real login described above.
- The same policy file serves the nested start, with only a placeholder value changed, so no second policy needs an approval.
- Code started from outside every tent keeps the account's directory and variables as before.
- The execute grant opens no new ability: a session already writes and runs files in its worktree and its temp directory.

## Tests

- `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` nests a real tenter start in another.
  The nested code writes the worktree and is denied the account's directory.
- `TestAgentPolicy_ATaskSessionRunsTheRmWrapperClaudeCodeWrites` runs a wrapper from `rm-guard` in a real start.
  The same script elsewhere in the account's directory is denied.
- New rows in `TestTentAccountReader`, `TestTentAccount` and the git shim's table cover the account resolution,
  the replaced link and the refusal's text.

## To do after the merge

Each hub that uses tenting must copy the new `internal/tenting/agentpolicy/grants.yaml` over its `_tenter/grants.yaml`
and approve it with `lym tenter approve` from a host shell.
Until then `rm` keeps failing in that hub's confined sessions; the nested start needs no new policy.

## To check by hand

Run `lym gate test` from a live confined session.
The tests cover the nested start and the account resolution each on its own, not the whole command inside a live session.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
