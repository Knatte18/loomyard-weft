## Goal

```markdown
## Seen

`severe-halt-slack-post` and `dobby-stall-chase` were merged into `dobby-pause-lift-resume` on 2026-11-28 (board `4b78a492fb`; the merged body is in Bolt history before `cb2ca43c0f`).
Its landing, `5297d4604`, built only the pause lift and the tender holds.
Not built: the Slack post of a `settle: operator` halt, the stall posts with `beam.halt_chase_min`, reminders of an open severe post, and the D12 warning when the Slack button is off.
The orch role therefore has the orch relay every severe halt itself (`46a868442`, `contracts/orchrole/role-autonomy.md`),
so a slow or stopped orch leaves a halt unreported.
`docs/research/orch-unattended-rules.md` lists what is missing.

## Idea

Build the unbuilt parts from the merged body: lym posts each `settle: operator` halt to the orch's Slack channel keyed by `halt:`, the dobby chases a run stalled past `beam.halt_chase_min` with a post, and lym warns when a severe halt arrives with the orch's Slack button off.
Then change the orch role texts as that research note's "Rules to change when they are built" says:

- the orch relays only the severe halts it classifies itself, never one whose notice reads `settle: operator`;
- while the orch's Slack button is off, it relays such a halt, and each severe stall post, in its pane;
- under `unattended` it leaves a halt with no settling action open to the stall post.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - severe-memory-wiped-without-end-event (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
