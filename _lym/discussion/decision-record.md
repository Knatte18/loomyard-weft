## Goal

```markdown
Two gate-output faults in `internal/gatecli`, from issues #495 and #494.

## A farm skip hides a local failure (issue #495)

The farm-release-swap-back agent wrote: "An sshd test on the branch was already failing on this machine, and the farm run skips it, so it had passed unnoticed since the login became the forced command."
Farm gate output reports skips by host capability as one line among many, for example "tier1 skipped 13 tests for a missing program or host capability ... on the farm machine septim, so those tests did not run; way forward: re-run the same command with --host local".
A test that fails on the hub machine stays green through farm-routed gates for as long as the farm skips it.

Make a farm-skipped test count in the gate verdict where it matters:
the landing gate runs the farm-skipped set on the hub machine before it passes,
and every farm-routed call's summary names the skip count on a line of its own.

## Tier spelling and a carried pass (issue #494)

`lym gate test --tier tier2` is refused (it wants `--tier 2`), though gate output names tiers as `tier1` and `tier0`.
A repeat call carried the earlier pass until `--no-carry` was added, which hid the effect of debug logging the agent had just added.

- Accept the `tierN` spelling the gate prints, beside the bare number.
- A call whose tier is carried states that plainly in its output and names `--no-carry` there.

Provenance: farm-release-swap-back/burler-code-r1.md, tmuxkit-closure-cut/loom-halt-2.md, tmuxkit-closure-cut/loom-halt-3.md, costkit-kernel-counts/Darn-Write.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - landing-gate-passes-with-farm-skips-ran-nowhere (class scope, severity MEDIUM, open in rounds 1)
  - rerun-after-farm-drops-skip-count-on-early-exits (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
