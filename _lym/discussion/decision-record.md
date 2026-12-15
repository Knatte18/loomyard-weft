## Goal

```markdown
## Seen

The operator (2026-12-15): pairing a farm should hold per machine, not for each hub.
The ssh key a hub offers the farm is its machine's, the same for every hub, yet `lym gate farm pair` records a key and packages per hub path (`Keys[hubPath]`, `Packages[hubPath]` in `internal/gatecli/farmmachine.go`),
so a hub on a paired machine counts as unpaired until it runs the pair command itself.

## Idea

Pair once per machine; every hub on it uses the pairing.
A hub only adds the packages its gate needs, on its first gate or through a verb of its own, and the setup script carries the union.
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
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - background-join-lacking-package-notice-unseen (class decision, severity MEDIUM, open in rounds 1)
  - gate-farm-doc-still-per-hub (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-3ff309 -->
- Ruled by arbiter on 2026-12-15, on finding F3, at round 1 at Code-Bouncer of run farm-pair-per-machine: Accept the gap. A background pairing's lacking-package notice stays in the farm directory's join log, which farmdoc.go and docs/gate-farm.md already name as the detached pairing's output; no change in this run.
  Follow-up work outside the run, filed as the board note farm-pair-per-ma-followup-3ff309 (Surface a background pairing's lacking-package notice).
<!-- /lym:ruling arbiter-r1-3ff309 -->
