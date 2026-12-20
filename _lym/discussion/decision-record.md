## Goal

```markdown
## Seen

On 2026-12-20, `lym machine start` failed for hub ten: `lym beam start --all in /home/knatte/Code/tenter-LYMHUB/loomyard-frozen` ... `path does not exist or is not a directory: .../loomyard-frozen-weft`.
The ten hub holds `loomyard-frozen`, a standalone clone of the loomyard repository, beside its prime `tenter`.

## Cause

`hubgeom.PrimeOfHub` (`internal/hubgeom/primeofhub.go`) reads the hub directory in name order and returns the main worktree of the first child that resolves as a worktree.
`loomyard-frozen` sorts before `tenter` and is its own main worktree, so lym takes it for the prime.

## Wanted

- `PrimeOfHub` takes only a child of the hub's own repository, as the hub registry records it, or one that has a weft sibling, and skips any other git checkout in the hub directory.
- When two children both claim to be the prime, the error names both rather than picking one by name order.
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
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - hub-registry-route-not-built (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-71d0b8 -->
- Ruled by arbiter on 2026-12-20, on finding F2, at round 1 at Code-Bouncer of run prime-of-hub-picks-foreign-clone: Option (b). The records-sibling test, with a main worktree inside the hub, meets the first Wanted bullet, and the registry route is not built. A route matching the hub's registry repository would admit a frozen clone of that same repository, which the bullet asks to skip. The accepted gap: a prime with no records sibling now gets the zero-prime refusal, and that refusal names the restore.
<!-- /lym:ruling arbiter-r1-71d0b8 -->
