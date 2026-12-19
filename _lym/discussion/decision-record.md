## Goal

```markdown
## What happened

On 2026-12-19, `lym claude account show` listed for account B: `five_hour: 0% used, resets 2026-12-10T22:20:00Z, read 8d23h ago, stale, forecast 1.3%`.
B plan no longer has a five-hour window, as A plan has none; A shows `five_hour: absent, the account plan has no such window`.
The usage reading stopped carrying the window, and the stored reading stood.

## Scope

When a fresh usage reading carries no five-hour window, drop the stored one and treat the window as absent, as for A, so the pick and the fallback cap never weigh a stale five-hour figure.

## Where to look

`mergeUsage` in `internal/shuttleengine/claudeengine/accountstore.go` keeps a window only one side holds.
`parseUsageAnswer` in `selfreading.go` also drops a window the answer holds as null, such as one not yet started, so a missing window has more than one cause.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - lacked-window-drop-waits-for-reset (class decision, severity MEDIUM, open in rounds 1)
  - summary-dropped-window-equals-reset-window (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-de53bc -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 1 at Code-Bouncer of run stale-five-hour-window-shown: Keep the change. mergeUsage drops a stored window the reading lacks once its reset is at or before the reading's latest ReadAt. A window whose reset is still ahead is at most five hours old, so it is no stale figure, and a missing window has more than one cause, as the board entry's Where to look says. This meets the Scope's aim that no stale five-hour figure is weighed.
<!-- /lym:ruling arbiter-r1-de53bc -->
