# Lym posts settle-operator halts to Slack and chases stalled runs

`severe-halt-post-stall-chase` · Note · feature, dobby, slack, orch

## Seen

`severe-halt-slack-post` and `dobby-stall-chase` were merged into `dobby-pause-lift-resume` on 2026-11-28 (board `4b78a492fb`; the merged body is in Bolt history before `cb2ca43c0f`).
Its landing, `5297d4604`, built only the pause lift and the tender holds.
Not built: the Slack post of a `settle: operator` halt, the stall posts with `beam.halt_chase_min`, and the D12 warning when the Slack button is off.
`orch-unattended-rules` therefore writes the orch rules true today: the orch relays every severe halt itself.

## Idea

Build the unbuilt parts from the merged body: lym posts each `settle: operator` halt to the orch's Slack channel keyed by `halt:`, the dobby chases a run stalled past `beam.halt_chase_min` with a post, and lym warns when a severe halt arrives with the orch's Slack button off.
Then restore in the orch role texts the rules `orch-unattended-rules` dropped: never relay a halt lym posts, and no in-pane relay while the button is off.
