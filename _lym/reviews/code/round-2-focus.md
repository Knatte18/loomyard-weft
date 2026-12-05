---
round: 2
focus:
  - "internal/areaengine/file.go `Proc.IsAreaHub`: when the area file exists and `AreaOn` cannot read area.enabled, does the hub still count as an area hub, so `lym area stop`, the guard and hubregistry's `Live` and `Record` do not fail for every hub on the machine?"
  - "internal/hubgeom/areaboot.go `areaBoot`, `refuseBootWithoutAreaFile` and `RefuseSpawnOutsideArea`: with area.enabled on and no area file, is a server boot and a dobby or creel daemon spawn refused with a message naming `lym area init`, and does a test reach that refusal?"
  - "cmd/lym/configstrictness_test.go `configStrictnessDegradingSet` and pattern/PATTERN-config-layers.md: does every package that calls `configengine.LoadOrTemplate`, internal/areaengine included, appear in both?"
---

The focus entries name where to look; they cap no severity and settle no verdict.
