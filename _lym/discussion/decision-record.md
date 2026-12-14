## Goal

```markdown
## What was seen

Since 38da69d6a a tented launch or revival in the prime is refused, so a hub's orch runs unconfined while `shuttle.tenting` is on
(operator, 2026-12-14: the orch and every other prime session run outside tenter).
creel carries no mail from a tented sender to an untented strand (`internal/creelengine/doc.go`):
in one hub a post, reply, inject or forward is refused, and an orch counts as tented only by its orch state's run.
So with tenting on, a tented run agent cannot post a question to, or reply to, its own hub's orch.

## Idea

Let creel carry a tented sender's mail to an orch of its own hub, which runs unconfined in the prime by design,
while mail from a tented sender to any other untented strand of the hub, and to another hub's or machine's untented receiver, stays refused.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - addressing-rule-line-lacks-own-orch-exception (class consistency, severity MEDIUM, open in rounds 1)
  - inject-to-own-orch-excluded-without-ruling (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-e4f9a2 -->
- Ruled by arbiter on 2026-12-14, on finding F2, at round 1 at Code-Bouncer of run tent-mail-to-own-orch: Keep the narrowing: only a post, reply or forward from a tented sender passes to an orch of its own hub; an inject into it stays refused, since it types text or a command straight into the unconfined orch's turn, and a refused text inject points at a post.
<!-- /lym:ruling arbiter-r1-e4f9a2 -->
