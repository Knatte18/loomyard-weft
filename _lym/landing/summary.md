# Refuse raw git push by default in lym's agent sessions

lym's own push paths refuse a code commit that adds a secret file, but a raw `git push` passes no such check.
The edit directives of both engines allowed agents to run it, so in a public repository a secret could be out before any review.

The edit directives now tell agents to commit and never push, since lym pushes the commits of a run.
A new `push` shell guard row in `internal/shellguard` refuses the command on both the `claude` and `codex` engines,
in every session lym launches bar the exempt ones below.
No git hook is installed, and the operator's own shell is unaffected.

## Design decisions

- The guard is on by default, and a launch spec leaves it out with `Spec.AllowPush`.
  The orch sets it, and `lym shuttle run` sets it only when the operator's own shell or an orch starts the run, as decided by `callerMayPush`.
- The row covers every launch without `AllowPush`, including interactive sessions and ones outside a run.
  A commit made outside a run may stay unpushed, so agents are told to name it to the operator.
- The guard refuses a push to any destination, so review forks now use `git fetch` between throwaway repositories.
- The `push` row takes over the push refusal from the publish row, which now covers only `gh`.
- The driver guide no longer deletes a remote branch with raw git.
  It uses `lym fabric cleanup --remote`, and a hand delete on a remote goes to the operator.
- The closed list of denied forms now holds `git push` with any flags, `--force-with-lease` included.
- The push row is a guardrail, not a barrier: a script file, a git alias, `eval` or `git send-pack` passes it.

## To check by hand

- Not run in a live session: a commit with a heredoc message followed by `git push` on a later line is refused
  (`internal/shellguard/push.go`).
- Check that `callerMayPush` (`internal/shuttlecli/run.go`), which goes by the calling strand's name,
  exempts only the callers you want.
- Some refusals and ways forward still name a raw `git push`, which a session with the push row is refused.
  They are not changed here.
  Examples are in `internal/fabriccore/failedpush.go` (`PushStep` for a prime's code branch, `RewoundWayForward`)
  and `internal/battencli/readoptstop.go`; search `internal/` for the rest.

## Merge danger

**Door:** two-way
**Blast radius:** shellguard
