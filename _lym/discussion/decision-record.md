## Goal

```markdown
## Seen

The commit that landed burler-audit-shell-var-dir (9128f0e55) notes a gap it leaves open, found by reading the code and not run:
`namesPushRedirectKey` in `internal/burlerengine/cluster.go` matches literal key prefixes only.
A config key held in a variable the audit has not expanded, as in `git config $k /srv/target` followed by `git push`
where `$k` is `remote.o.url`, can pass the fork audit's push-redirect check.

## Idea

Expand the key through the same same-command variable resolution the audit now uses for `git -C` directories (`shellVariables.expand`),
and treat a `git config` whose key stays unresolved as naming a push-redirect key, so the check refuses rather than passes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - config-option-spelling-hides-unresolved-key (class design, severity MEDIUM, open in rounds 1)
  - split-config-option-value-carries-key (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
