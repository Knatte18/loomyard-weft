---
round: 2
focus:
  - "lymnet/farmserve/scheduler.go (leaseSlots, grantHeads, withinCapLocked, resize) and answerLease: when the farm's pool is 0 (no approved peer, or a missing or unreadable policy file read by any connection's admission or recheck), can a queued or new request be granted with no slot and let a run proceed outside the pool, and does a request that waits on an empty pool get granted correctly once the pool grows again?"
  - "lymnet/farmserve/scheduler.go (report, resize), queueReport in peers.go, and farmHasFreeSlots, farmWait and newSlotQueue in internal/gateslot: after a resize shrinks the pool below the slots other peers hold, what slot count reaches the hub's chooser, and does the chooser treat that farm as having no free slot?"
  - "farmStatusOf in internal/gatecli/farm.go and lymnet/farmlisten: after an approval resizes a connected farm's pool, does lym gate status show the current pool for that farm, including farms reached through another link and farms that report no pool?"
  - "_lym/landing/summary.md (Tests and Merge danger sections): do the list of new cases in lymnet/farmserve/scheduler_test.go and the stated blast radius match the diff, which also touches yamlengine MoveKeys and MoveBetween, configsync's cross-module move, configreg's run-settings mover and hub config files?"
---

The entries name the areas where this round's fixes would land.
The reviewer judges each from the diff as it stands.
