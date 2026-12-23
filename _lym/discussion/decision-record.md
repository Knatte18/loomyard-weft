## Goal

```markdown
## Seen

Lym refuses a secret file, such as `.env` or `*.pem`, in its own fabric commits and in the commits of a planned batch.
A darn writer, a fixer and a sampler commit code with plain `git commit`, and nothing checks those commits.
Their task branch is pushed to origin during the run, so a secret in one is public before any review of a public repository.

## Idea

One check that covers every recipe: refuse the push of a task branch whose unpushed commits add a path
`internal/secretpath` matches, or one `fabric.yaml`'s `secret_paths` names, also when a later commit deletes the file.
The refusal names the commit and the file, and stops the run for its parent.

Reuse the matcher and the read of added paths that `remove-webster` keeps.
Where the push check covers a batch's commits too, the batch's own check goes.
One test through an existing push flow is enough.

## To check

Agents may also push their own worktree's commits with plain `git push`, which a check inside lym's push paths does not see.
Cover that way to origin too, or report to the parent that it stays open.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F11 (class decision, severity LOW, open in rounds 1)
  - F2 (class consistency, severity BLOCKING, open in rounds 1)
  - refusal-under-hub-pause-leaves-run-unpaused (class design, severity MEDIUM, open in rounds 1)
  - secret-file-stops-handover (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-da4555 -->
- Ruled by arbiter on 2026-12-23, on finding F11, at round 1 at Code-Bouncer of run secret-files-in-code-commits: Accept the gap: an agent's own plain \`git push\` stays unchecked in this task, as the change description reports; the task run-agents-push-through-lym closes it, and nothing in the diff changes.
<!-- /lym:ruling arbiter-r1-da4555 -->
