---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/gatecli/farmthrottle.go#holdThrottleSlot
    summary: The rulings on F3 chose option (a) and ask that the holdThrottleSlot doc comment and the throttle section of docs/gate-farm.md state it, but neither text says that under a throttle this machine's runs reach the farm in slot-lock order rather than by priority, or that the farm weighing does not count runs waiting on the lock.
    fix: "Keep the code. In internal/gatecli/farmthrottle.go, add two sentences to the doc comment above `func holdThrottleSlot`, after its first line: that waiting runs take the slot in the order their lock tries win it, not by the farm queue's priority, and that a run waiting on the lock is in no farm queue report, so the machine choice of other runs does not count it. In docs/gate-farm.md, in the section `## Throttling a farm machine for a while`, after the line that ends `so one runs there at a time.`, add one line saying the same: under a throttle, this machine's runs reach the farm machine in the order they take its slot, not by priority, and the machine choice does not see the runs that wait for that slot. Both state the arbiter and parent rulings on F3 (option a)."
prior:
  - id: F1
    status: resolved
    answer: writeFarmMachineSetup now drops the hub from every other farm machine record and rewrites that machine's script through updateFarmMachine, and the new rows in TestWriteFarmMachineSetup check that hubFarmMachines lists only the new machine and that the first script no longer authorizes the hub's key.
  - id: F2
    status: resolved
    answer: placeRun reads e.farmThrottle() after placeTier returns and sets the -p value and throttled_until from that reading. placeTier reads the throttle on each pass and restarts a farm wait that lacks the slot, and TestPlaceTier_AThrottleSetDuringAFarmWaitAsksAgainUnderIt checks that this second request holds the slot. I accept the fixer's reason for not using the type assertion.
  - id: F3
    status: open
    answer: Ruled in scope, and option (a) was ruled. The stated wording is not in the holdThrottleSlot doc comment or in docs/gate-farm.md, so F1 carries it with class design.
  - id: F4
    status: resolved
    answer: countersdoc.go now says a run placed while its farm machine is throttled adds farm-throttled after the host.
  - id: F5
    status: resolved
    answer: Commit b0b698db carries the trailer `Pattern-Departure` naming PATTERN-cli-cobra, with the reason given.
  - id: F6
    status: resolved
    answer: throttleOf passes over an unreadable record and returns its error next to the throttles it could read. farmThrottles lists the machine with an error field naming `off` as the way forward. farmThrottle warns once per call. The test covers the listing, the pass-over and the repair by `off`.
  - id: F7
    status: resolved
    answer: runFarmThrottleSet calls requestPairedBarRefreshes on every successful set, from a click or a terminal, and it refreshes every hub that the machine's record lists.
  - id: F8
    status: resolved
    answer: composeFarmClickCommand builds the directory change with sh.OrElse and ExitSuccess, and the posix row shows `|| exit 0`.
  - id: F9
    status: resolved
    answer: notePlacement now appends throttled_until outside the choice branch, so every placement traces it.
---

### [MEDIUM] The F3 ruling's ordering and weighing statement is not in the doc comment or the doc

**Location:** `internal/gatecli/farmthrottle.go#holdThrottleSlot`, and the throttle section of `docs/gate-farm.md`

**Issue:** Both the arbiter and the parent ruled option (a) on round 1's F3.
While a throttle holds, this machine's runs reach the throttled farm in slot-lock order, not by priority, and the farm weighing does not count lock waiters.
The rulings ask for this to be stated in the `holdThrottleSlot` doc comment and in the throttle section of `docs/gate-farm.md`.
The doc comment says only that the function takes the slot, polls it each `every`, and returns nothing once the throttle ends.
The doc section says only that this machine's runs wait for one another, so one runs at a time.
A grep for priority, order and waiter in both files finds nothing, and the fixer report gives F3 no disposition.

## Focus questions

- **Re-pairing (farmmachine.go, hubFarmMachines, throttleOf, pickFarmMachine, FarmBarLine):** after a hub paired with A pairs with B, `writeFarmMachineSetup` removes the hub from A's `machine.json` and rewrites A's script.
  `hubFarmMachines` then lists B alone.
  So `throttleOf`, the slot lock under B's directory, the bar's field and a nameless `on`/`off` inside the hub (the `NoNameTakesTheHubsMachine` path) all resolve to B.
  The run goes to the farm connected to the hub's listener, and that farm is the one the last pair started.
  The two match whenever the farm that dials is the paired one.
  I did not trace whether A's farm server can still dial the hub's listener with the old token after the re-pair.
  That is how the existing pair verb behaves, not something this diff changes, so I raise no finding.
- **A throttle that starts or ends during a wait (farmroute.go, farmchoice.go, farmthrottle.go):** the -p value and `throttled_until` come from a reading taken once the lease is granted.
  A throttle that ends during the lock wait makes `holdThrottleSlot` return no slot, and the request then goes ahead without one.
  A throttle that starts during a farm wait sets `lacksSlot` on the next tick, and the wait restarts under the slot.
  The new placeTier test pins this.
  One window is left: a grant that arrives after a throttle is written but before the next tick, at most one choice period, runs at -p=2 with `throttled_until` set but without the slot.
  That is a one-tick race at the start of a short, rare state, not a BLOCKING regression, so in this incremental round I raise no finding on it.
- **Order of waiters on the one slot:** the code takes the slot in lock-try order and adds no lock waiters to the farm queue that `weighMachines` builds, which is the behaviour the rulings chose.
  The code comment and `docs/gate-farm.md` do not state this; F1 above carries it.
