# Move creel machine mail from the Slack relay onto peer links

`creel-machine-mail-peer-links` · Task · enhancement, creel, farm · draft

Depends on: [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`sandbox-verb-host`](design-sandbox-verb-host.md), [`sandbox-verb-broker`](design-sandbox-verb-broker.md), [`lymnet-module-base`](design-lymnet-module-base.md), [`lymnet-farm-layer`](design-lymnet-farm-layer.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md)

## Seen

Creel mail between machines goes through a Slack relay.
The `lymnet` network module, planned by the Sketch `farm-own-boundary`, is to hold the direct peer links between machines,
and creel is one of its intended consumers.
The Sketch kept creel machine mail on the Slack relay to bound its scope.

## Idea

Move creel machine mail onto the network module peer links, and retire the Slack relay for it.
