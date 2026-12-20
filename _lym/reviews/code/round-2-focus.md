---
round: 2
focus:
  - "internal/gatecli/farmchoice.go decideRoute, with lymnet/farmlisten/update.go markUpdating, lymnet/farmlisten/deploy.go and internal/gatecli/farmroute.go listenerLeaser.Farm: trace a farm-host call with no local candidate from the deploy installing lym, through signing, to the farm finishing its update. Which bound applies at each stage, does the call wait and then run as the Goal asks, and does the farmcore.ReleaseWait doc in lymnet/farmcore/route.go match what the code does?"
  - "internal/gatecli/farmchoice.go waitsOutRelease and lymnet/farmlisten/update.go awaitsOwnRelease, with tools/deploy/main.go: what does a farm-hosted call do when no deploy is in flight (release gate failed and the deploy exited, lym installed by other means, listener restarted), and is that consistent with the Goal's refusal condition and with the first design bullet of _lym/landing/summary.md?"
  - "The wait contract as described in the doc comments of decideRoute and placeTier in internal/gatecli/farmchoice.go, internal/gatecli/farmdoc.go, lymnet/farmcore/route.go and docs/gate-farm.md: do they all agree with the code on which refusals wait and for how long?"
---
