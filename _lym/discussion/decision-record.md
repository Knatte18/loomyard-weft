## Goal

```markdown
## Seen

A review round is thrown away and its run halts when the audit of a review fork's git commands cannot place one.
It happened twice within 15 minutes on 2026-12-23, both times at `Code-Burler-Review` round 1:

- `retro-reads-every-account`: a commit in a throwaway repository named through `$d`,
  counted as run in "a path holding a $ the audit did not expand".
- `secret-files-in-code-commits`: a push between two throwaway repositories, "counted as a push after ln".
  The error itself says that no target change was found.

Each halt loses the review and starts a tackler agent.
Both forks did what the self-check allows, a test of how git behaves in a repository of their own under `.scratch/`.

The audit, `mutatingGitCommands` in `internal/burlerengine/cluster.go`, reads the shell text of each command and follows variables, links, remotes and git config by itself.
`contracts/stencils/burler/burler-fix-self-check.md` then spends most of its lines telling a fork which shell forms the audit can follow.

## Idea

Judge what a fork did to the target, not how its commands are written:

- Before the forks start, record the target worktree's HEAD, local refs, stash, index and status, and the task branch's head on origin.
  Compare them once the forks are done.
- A difference fails the round as today, and its error names what changed.
- With no difference the round stands, whatever the commands look like.
- Then cut the shell reading in `cluster.go` and the shell rules in the self-check text down to what the comparison cannot see:
  a push to a remote, which stays forbidden outside a throwaway repository.
  A command there that the audit cannot place gives a warning in the round's record, never a halt.

A change that something else than a fork makes during the round, such as lym's own fetch or push, must not count.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - any-scratch-path-counts-as-throwaway-repo (class design, severity MEDIUM, open in rounds 1)
  - first-violation-hides-push-or-ref-change (class design, severity MEDIUM, open in rounds 1)
  - heredoc-text-push-halts-round (class design, severity MEDIUM, open in rounds 1)
  - one-failed-read-discards-whole-mark (class design, severity MEDIUM, open in rounds 1)
  - push-behind-wrapper-or-shell-silent (class design, severity MEDIUM, open in rounds 1)
  - ref-written-through-variable-or-mirror-only-warns (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
