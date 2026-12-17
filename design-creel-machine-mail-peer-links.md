# Send creel machine mail over peer links when one reaches the machine, with the Slack relay as fallback

`creel-machine-mail-peer-links` · Task · enhancement, creel, farm

Depends on: [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`sandbox-verb-broker`](design-sandbox-verb-broker.md), [`lymnet-module-base`](design-lymnet-module-base.md), [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md)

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
