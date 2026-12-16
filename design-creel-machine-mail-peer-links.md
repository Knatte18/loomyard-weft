# Move creel machine mail from the Slack relay onto peer links

`creel-machine-mail-peer-links` · Note · enhancement, creel, farm

Depends on: [`peer-service-pairing`](design-peer-service-pairing.md)

## Seen

Creel mail between machines goes through a Slack relay.
The network module `farm-own-boundary` builds gives machines direct peer links, and creel is one of its intended consumers.
That task kept creel machine mail on the Slack relay to bound its scope.

## Idea

Move creel machine mail onto the network module peer links, and retire the Slack relay for it.