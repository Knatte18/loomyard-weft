# Creel machine mail over a peer link without Slack

`creel-machine-ma-followup-2b2ddd` · Task · enhancement, creel, farm · running · Discussion-Bouncer

Decision record: [Sketch](decision-creel-machine-ma-followup-2b2ddd.md)

Two machines that a mail-carrying peer link joins exchange no creel mail unless both have Slack set up:
a post still needs SendReady, meaning the orch's slack button and Slack readiness, and DeliverMachine needs the
daemon's Slack bridge. Letting a post to a machine that a mail-carrying link reaches pass without Slack
readiness, and letting a link's letter be delivered in a daemon without the Slack bridge, changes who may post
across machines, so it needs its own design of that gate. The run that added peer-link mail kept the narrower reading.

The arbiter of run creel-machine-mail-peer-links left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the narrowing that peer-link mail still needs the orch's slack button and the daemon's Slack bridge, so the trust gate on cross-machine posts stays as it is.
