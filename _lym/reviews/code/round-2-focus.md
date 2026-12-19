---
round: 2
focus:
  - "In `listenerLeaser.Farm` (internal/gatecli/farmroute.go) and the writers of `Down` and `BuildDown` in lymnet/farmlisten (update.go, deploy.go, accept.go): from what moment is a connected farm's refusal dated, and does a farm-first run wait through a deploy or update marked on a connection older than `farmlisten.RedialGrace`, including one that redials over SSH?"
  - "In `decideRoute` and `placeTier`'s ticker and failed-grant branches (internal/gatecli/farmchoice.go): does a farm-first run already waiting on a peer's lease keep waiting when that peer's listener starts draining, or does it move to local slots?"
  - "In `awaitPeers`, `placeTier` (internal/gatecli/farmchoice.go) and `placeRun`'s handover (internal/gatecli/farmroute.go): is the `FarmFirstWait` bound counted once per run or restarted per call, including under a peer that flaps, and does its doc comment match?"
  - "With farm-first and a peer machine that is down, does `awaitedDial` (internal/gatecli/farmroute.go) make the run wait on a server start over SSH, and do the setting comment, internal/gatecli/farmdoc.go and _lym/landing/summary.md agree with what the code does?"
  - "In `runFarm` (internal/gatecli/farmroute.go): where does a farm-first run rerun when it ends with no verdict because the farm's server is redeployed, and does that meet the goal or a recorded ruling?"
  - "Does the text describing farm-first match the code: the `beam.gate_host` comment in internal/dobbyengine/template.yaml, the `PeerStanding.Expected` and `RouteWait` comments in lymnet/farmcore/route.go, the use of \"asks for the farm\" in internal/gatecli/farmdoc.go, and the Tests and Merge danger sections of _lym/landing/summary.md?"
---

Round 1 found the listener-restart start case covered. The open questions are in the redeploy and build-mismatch path, the two other listener-restart paths, and the text that describes the setting.
