## Goal

```markdown
## Seen

The per-task beam keys (`autonomy`, `pull_request`, `land_notice`, `run_watch`, `window_placement`) resolve from the task's own worktree, then each worktree above it up to the prime (P0), then the hub default `_bolt/_lym/config/beam.yaml` (written with `--layer default` from the prime), then the template.
P0 is always the top beam, so the hub default only decides when P0 leaves a key unset, and it gives the operator two places that both look hub-wide.
The Bolt README's Settings table marks a P0 value "(hub-wide)".

## Operator decision (2026-11-30)

P0 is the hub value; there is no separate hub-wide beam value.

## Idea

- The beam keys' chain ends at P0, then the template; the hub default `beam.yaml` in Bolt no longer takes part for them.
- Reconcile moves any value the hub default holds into P0's `beam.yaml` once, where P0 leaves that key unset, and drops the hub default file or those keys from it.
- `lym config beam --layer default` refuses for these keys and names P0's worktree layer instead.
- The README's Settings table and docs drop "hub-wide" for beam keys; P0's row is the hub's value.
- Weigh `beam.max_runs`, whose stack also reads the hub default, in the same way.
- `beam.hub_max_runs` stays as it is: only the prime's config stack (hub, machine and prime layers) decides it, and this task does not change how it resolves.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - config-layers-rule-line-contradicts-carve-out (class consistency, severity MEDIUM, open in rounds 1)
  - default-denied-pass-branches-untested (class design, severity MEDIUM, open in rounds 1)
  - merge-danger-older-build-claim (class consistency, severity MEDIUM, open in rounds 1)
  - move-commit-takes-uncommitted-prime-edits (class design, severity MEDIUM, open in rounds 1)
  - move-skip-and-failure-paths-untested (class design, severity MEDIUM, open in rounds 1)
  - moved-value-reencoding-changes-meaning (class design, severity MEDIUM, open in rounds 1)
  - unordered-pushes-lose-value-on-other-machines (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
