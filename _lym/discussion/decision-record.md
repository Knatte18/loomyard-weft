## Goal

```markdown
## Seen

Creel mail between machines goes through a Slack relay.
The `lymnet` network module, planned by the Sketch `farm-own-boundary`, is to hold the direct peer links between machines,
and creel is one of its intended consumers.
The Sketch kept creel machine mail on the Slack relay to bound its scope.

## Idea

Send creel mail to another machine over a `lymnet` peer link when one reaches that machine,
and over the Slack relay when none does.
The Slack relay stays as the route that reaches every machine,
such as one outside the tailnet or one whose peer link is down.

Operator decision (2026-12-17): the Slack relay is never retired for creel machine mail; it stays the fallback.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class consistency, severity BLOCKING, open in rounds 2)
  - F2 (class design, severity BLOCKING, open in rounds 2)
  - F3 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-4d76c2 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run creel-machine-mail-peer-links: Keep peerservice.MachineMail, which the goal needs; the fixer rewords "its two interfaces" in the Rule line of pattern/PATTERN-network-module.md and "two interfaces" in its PATTERN.md line to "its interfaces".
<!-- /lym:ruling arbiter-r1-4d76c2 -->

<!-- lym:ruling arbiter-r1-2b2ddd -->
- Ruled by arbiter on 2026-12-18, on finding F6, at round 1 at Code-Bouncer of run creel-machine-mail-peer-links: Accept the narrowing that peer-link mail still needs the orch's slack button and the daemon's Slack bridge, so the trust gate on cross-machine posts stays as it is.
  Follow-up work outside the run, filed as the board note creel-machine-ma-followup-2b2ddd (Creel machine mail over a peer link without Slack).
<!-- /lym:ruling arbiter-r1-2b2ddd -->

<!-- lym:ruling arbiter-r2-e44246 -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 2 at Code-Bouncer of run creel-machine-mail-peer-links: Accept the narrowing as ruling arbiter-r1-2b2ddd already rules it; peer-link mail still needs the orch's slack button and the daemon's Slack bridge, the trust gate on cross-machine posts stays as it is, and the Slack-less case is the existing board note creel-machine-ma-followup-2b2ddd.
<!-- /lym:ruling arbiter-r2-e44246 -->
