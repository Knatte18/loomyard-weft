## Goal

```markdown
## Seen

tenter's git-check-watch leaves route B1 open: a tented program can time a plant in a worktree to a host git call lym makes there (ten:orch, 2026-12-11).
`internal/gitexec` already sets lym's own hooks, `core.fsmonitor=false` and overrides every program-running key a repository scope sets,
but it does not set `safe.bareRepository`, `submodule.recurse` or `diff.ignoreSubmodules`.
tenter's README, section on the safe host invocation, tested on git 2.53, lists all three.

## Idea

Add `-c safe.bareRepository=explicit`, `-c submodule.recurse=false` and `-c diff.ignoreSubmodules=all`
to the fixed overrides every confined git child starts with (`fixedOverrides` in `internal/gitexec/confine.go`),
and state them in the package doc's Repository config section.

This narrows B1 and does not close it:
`git add` and the diff plumbing still enter a gitlink whatever those keys say, a nested repository's filter driver picked through `.gitattributes` still runs,
and a planted `.git` file's `gitdir:` line still sends git anywhere.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - confine-test-misses-submodule-recurse (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
