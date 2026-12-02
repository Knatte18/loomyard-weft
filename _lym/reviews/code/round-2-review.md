---
verdict: APPROVED
findings:
  - id: F11
    carries: F4
    severity: MEDIUM
    class: decision
    location: internal/gateslot/config.go#FarmConfig
    summary: The board entry asks that a farm host carry its own per-tier settings beside its registration, but gate.farm.tier_parallel is one hub-side map keyed by tier alone, applied to whichever farm is held, with the override on the hub machine's layer.
    fix: "The run's parent chooses one of two, and the fixer leaves the code in place until it does. (a) Accept the hub-side map: the per-tier override lives in the hub's gate config and applies to whichever farm the hub holds, while the default comes from the farm's own Hello; the code stays as it is. (b) Key the per-tier counts to the farm: either the farm sends its per-tier counts in its Hello from a setting on the farm machine, or the hub's map gains the farm machine as a level (`gate.farm.tier_parallel.<farm machine>.<tier>`), and `farmTierRun` in internal/gatecli/farmattempt.go reads the entry of the farm `farmView.machine` names. No added entry in the decision record settles this yet."
prior:
  - id: F1
    status: resolved
    answer: "The gate branch now expects farm.listen, farm.tier_parallel, slots, tier_parallel, the sorted order configengine.MachineKeys returns through categoryPaths; tier0 over internal/configreg passes."
  - id: F2
    status: resolved
    answer: "TestFarmAfterRedial now drives farmAfterRedial through scriptedLeaser and writes no record of farmlisten or any other module. farmLeaser is filled in production by gatecli's own listenerLeaser. A farmAfterRedial that stops waiting on errFarmRedialing returns the redialing error and no farm, which fails the first row's view and error checks."
  - id: F3
    status: resolved
    answer: "serve.go dials with dialTimeout, 15 s, below the 30 s farmlisten.RedialGrace, and the farmserve doc states the bound per candidate."
  - id: F4
    status: open
  - id: F5
    status: resolved
    answer: "TestPlaceTier_FarmRequestLostWithTheFarm covers a request lost with its farm: retried after a redial and after a farm already back, and kept as the cause on the same connection. A placeTier without the retry makes one request and returns the failure as cause, which fails the first two rows."
  - id: F6
    status: resolved
    answer: "summary.md's Merge danger reads Door one-way and Blast radius gate."
  - id: F7
    status: resolved
    answer: "placeTier retries when farmAfterRedial waited or the farm's since is after the wait's started, taken before removeWait; the newer-connection row covers it."
  - id: F8
    status: resolved
    answer: "farmAfterRedial bounds its loop with a deadline from time.Now().Add(farmlisten.RedialGrace), compared on the monotonic clock."
  - id: F9
    status: resolved
    answer: "The ticker case keeps view and farmUp on errFarmRedialing only while current.machine is the farm; a local wait sets farmUp false and stays local."
  - id: F10
    status: resolved
    answer: "decodeFarmTierParallel drops an entry for an undeclared tier with the same Warn and way forward as applyTierParallel, through the key-parameterised undeclaredTierParallelWayForward; a TestLoadConfig row loads one."
---

### [MEDIUM] The per-tier farm counts live in the hub's config, not with the farm's registration

**Location:** `internal/gateslot/config.go#FarmConfig`

**Issue:** Carried from F4, which the run's parent holds.
The board entry's idea is that a farm host carries its own parallel settings for each tier beside its registration, defaulting to its thread count.
The default comes from the farm's Hello, as asked.
The per-tier override is `gate.farm.tier_parallel`, a hub-side map keyed by tier alone, set in the hub file or the calling machine's layer, and applied to whichever farm the listener holds.
The decision record holds no added entry that rules on this, so it stays open for the parent.

## Focus answers

- `internal/configreg/configreg_test.go`, gate branch: `wantMachineKeys` matches `configengine.MachineKeys`, which sorts the CategoryMachine paths; `farm.tier_parallel` sorts between `farm.listen` and `slots`. Not a defect.
- `TestFarmAfterRedial`: it writes no record of another module; both its leaser and its output are in-file. A `farmAfterRedial` that stops waiting returns the redialing error with an empty view, which fails the first row. Not a defect.
- `farmserve.Run`'s default dial: one candidate's dial is bounded at 15 s, under the 30 s grace. Several unreachable candidates ahead of the reachable one can still sum past the grace in one pass; the doc states the bound per candidate, so this is a known bound, not a defect.
- `placeTier` and `farmAfterRedial`: a request lost in the redial gap is retried after a redial and when the farm is already back on a newer connection. The wait is bounded by a monotonic deadline, and the retry runs only for a farm wait, so a local wait stays local. Not a defect.
- `decodeFarmTierParallel`: an undeclared tier's entry gets the same warning, way forward and drop as a `gate.tier_parallel` entry. Not a defect.

Tier0 over `internal/gatecli`, `internal/gateslot`, `internal/farmlisten`, `internal/farmwire`, `internal/farmserve` and `internal/configreg` passed: 1407 passed, 0 failed.
