# Say who can run the raw git push that a way forward names

Agent sessions that carry the push guard are refused a raw `git push`,
but several refusals and ways forward still told them to run one.
The guard is unchanged, since a raw push passes no check for secret files.
The texts change instead.

- Where a raw push has no `lym` verb that does the same step, the command is now followed by `fabriclayout.RawPushOwner`.
  The clause says that the step is the orch's or the operator's, and that any other agent session asks the orch to run it.
- After a failed or pending teardown, the way forward names the re-run first.
  The hand push of the archive tag follows as a fallback for when origin still lacks the tag.
- When a leftover task branch on origin blocks an add, the refusal now names `lym fabric cleanup --apply --remote` first.
  It warns that the sweep covers all of the hub's leftover branches and names the dry run,
  and it keeps the raw delete for a landed branch that the sweep keeps.
- The orch role now excepts a `git push` that a `lym` refusal or notice names as the orch's step
  from its ban on pushing from the prime worktree.
- `PATTERN-refusal-way-forward` and the refusal spec record the raw push exception.
  It is enforced by review only, since the scan does not reach every module that passes such a text on.

`contracts/orchrole/role-beams.md` still tells the orch to push a code tag by hand from the prime,
and the new exception in the orch role does not cover that push, as no refusal or notice names it.

To check by hand:

- The archive tag way forward in `internal/fabriccore/teardownjob.go` should not send a reader to a raw push
  before the re-run that pushes the same tag.
  The fallback is kept for every job kind, because it is not established that every re-run reaches the tag,
  such as a cleanup whose branch is already gone from origin.
- The leftover task branch refusal in `internal/fabricengine/remoteleftover.go` should name the cleanup verb
  and not only a raw delete.
- The push exception in `contracts/orchrole/orch-role.md` should leave no conflict with the orch's ban
  on pushing code from the prime worktree.
- No test asserts the changed texts in `internal/fabricengine` or `internal/runpusher`, so read them in the diff.
- The teardown step in `tools/sandbox/SANDBOX-FABRIC-SUITE.md` was edited for the new order and is worth running.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
