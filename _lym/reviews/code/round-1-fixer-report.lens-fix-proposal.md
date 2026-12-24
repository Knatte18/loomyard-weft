```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens).

**LOW: F2, `isTaskSession` in `internal/shuttlecli/run.go`, with its Long help, the `PATTERN-fabric-boundary` sentence and the `spec.go` comment.**
The proposal keeps the push for every caller whose strand name has no slug, so a prime session that is refused `git push` can still start one that may push.
- Case: the operator's agent, a triage agent or an intake agent in the prime has a two-segment name such as `ly:agent`. Its own launch gets the push row, since its spec sets no `AllowPush`; the review's Rejected section says the row reaches intake and triage.
- Its `lym shuttle run` child gets `AllowPush: true`, because `name.Slug == ""`.
- The board entry, as the review reads it, exempts only the orch and the operator's own shell.
- Exempting only an empty strand name or the orch role would close this. The review's fix explicitly allowed "carries no slug", so this faults the proposal, not how it was carried out.
- I did not check whether any of those prime roles calls `shuttle run` in practice.

**LOW: F4, the new sentence "a commit made outside a run is left unpushed" in `steerPushDeny` and both `edit-directive.md` files.**
This overstates the behaviour for a task worktree.
- A code-branch push carries every commit origin lacks, "whoever made the commit" (`pattern/PATTERN-fabric-boundary.md:63`).
- So a commit made there outside a run goes to origin with the next run push or `lym fabric push`.
- It stays local for certain only on the prime's code branch, which the pair push leaves unpushed (`internal/fabriccore/failedpush.go:146`).

F1 and F3: no case found. `contracts/specs/rewrite-coordinator-spec.md` asks no lead to push, so F2 refusing the push to coordinator-started leads breaks nothing I found there.

No throwaway repositories created.

Tool calls:
- Grep of `rewrite-coordinator-spec.md`, `contracts`, `plugins` and `docs/overview.md` for `push` and `shuttle run`: my context did not show whether any `shuttle run` child needs a push.
- The lines around the lead launch in that spec, and a grep for `edit_directive` in the orch stencils and roles: my context showed neither.
