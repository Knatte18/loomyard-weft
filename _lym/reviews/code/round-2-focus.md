---
round: 2
focus:
  - "internal/gatecli/farmmachine.go#writeFarmMachineSetup, its caller in the `lym gate farm pair` verb, and the readers `hubFarmMachines`, `throttleOf`, `pickFarmMachine` and `FarmBarLine`: when a hub paired with farm machine A pairs with farm machine B, which machine's throttle, slot lock, bar field and nameless on/off apply to that hub's runs, and do they match the machine the run is sent to?"
  - "internal/gatecli/farmroute.go (`placeRun`, `placeTier`, `startWait`, `requestFarmLease`, `runFarm`): when a throttle starts or ends while a run waits for a farm lease or for the throttle slot lock, do the slot lock, the -p value and the recorded throttled_until match the throttle in force when the lease is granted?"
  - "internal/gatecli/farmthrottle.go#holdThrottleSlot and the farm queue `weighMachines` builds: in what order do waiting runs of differing priority get the one throttled slot, do other runs' wait estimates count the waiters on the lock, and does the change state the chosen behaviour in the code comment and in docs/gate-farm.md?"
---

The questions cover where the throttle a run gets can differ from the one meant for it, and how waiting runs are ordered under it.
