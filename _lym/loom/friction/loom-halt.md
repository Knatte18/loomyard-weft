loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: chair wait: shuttle: gate: loomshed: verify gate: read the verify command: machine config file /home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/config/gate.machine.yaml: key "gate.farm.ssh" is not in the gate template; way forward: remove it from the machine override; this refusal is a build skew: lym build b7ca66ce88c9, newer than the running build ab4f5385a90d, last reconciled the hub's config and may have written a value only it reads, so the config needs no fix; way forward: run the step again on the current lym binary, updating that binary first when it is older than build b7ca66ce88c9
```

producer: Darn-Write
state: failed
anomaly: build-skew
history_entries: 5
trace_file: /home/knatte/Code/loomyard-LYMHUB/fabric-runners-rest/.lym/logs/trace-20261203T081848Z-6fc336702073c4b9-264612.log

history:
- Preflight / done / 2026-12-03T08:18:46Z
- Record-Write / done / 2026-12-03T08:18:47Z
- Drift-Baseline / skipped / 2026-12-03T08:18:49Z
- Drift-Await / skipped / 2026-12-03T08:18:49Z
- Drift-Expect / skipped / 2026-12-03T08:18:49Z
