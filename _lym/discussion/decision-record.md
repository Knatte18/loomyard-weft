## Goal

```markdown
## Seen

The KDE placement task places a lym window only when the window opens, and lym moves no window by itself afterwards.
A window the operator drags out of its zone, or one KWin moves on its own (seen with two screens, 2026-11-27), stays out of place until it is opened again.
The operator asked (2026-11-28) how windows that have come out of sync get tiled again.

## Idea

A verb, run by hand, that re-applies the stored placement to the hub's open lym windows:
each goes back to its home desktop and zone, tiled, through the same KWin script path and lock the opening placement uses.
It moves only lym windows of the hub, and reports what it moved and what it could not place.

## Open

- Name and home of the verb (for example under `lym window`), and whether it covers one worktree or the whole hub.
- Whether a desktop-bar button runs it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class consistency, severity BLOCKING, open in rounds 1)
  - F5 (class decision, severity MEDIUM, open in rounds 1)
  - apply-report-ignored-success-assumed (class design, severity MEDIUM, open in rounds 1)
  - failed-apply-strands-window-left-out-of-other-grid (class design, severity MEDIUM, open in rounds 1)
  - full-home-trimmed-window-pulled-from-zone (class design, severity MEDIUM, open in rounds 1)
  - home-grid-rezones-non-hub-windows (class decision, severity MEDIUM, open in rounds 1)
  - reed-retile-verb-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
