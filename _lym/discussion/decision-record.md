## Goal

```markdown
## Seen

Found in the third tenter trial (`docs/research/area-trial-sandboxes-round-3.md`).
The `drift.capture` and `drift.compare` commands of the C# hub still held `--skip-file {skip_file}`,
which drift no longer renders, so Preflight halted.
The repair is a hub-wide config write, which only the hub's prime or a sandbox writer can make.

## What to build

A hub whose drift commands hold the retired `{skip_file}` placeholder is repaired by lym's own reconcile
after the binary change, as a registered reinterpretation (`internal/hubreconcile/reinterpret.go`),
and the hub's orch is told what was rewritten.
A command whose use of the placeholder cannot be removed safely is flagged to the orch and left as it is.
The refusal of `internal/driftengine` stays for a command that still holds the placeholder.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - flagged-way-forward-replaces-whole-step (class design, severity MEDIUM, open in rounds 1)
  - long-option-removal-swallows-valueless-switch (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
