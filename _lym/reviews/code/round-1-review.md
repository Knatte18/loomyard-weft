---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go#writeFarmMachineSetup
    summary: A hub that re-pairs with another farm machine stays listed under the old one, so throttleOf can apply the old machine's throttle and slot lock to runs sent to the new one, the bar shows the old machine's throttle, and a nameless on/off, which is what a bar click sends, is refused once several machines are paired.
    fix: "When `lym gate farm pair` records the hub under its farm machine, drop the hub from every other farm machine record under the state directory, so `hubFarmMachines` lists at most the hub's current machine. In `writeFarmMachineSetup` (or in `pair.go` beside its call at line 286), after the record of the target is updated, walk `listPairedFarmMachines(stateDir)` and, for each other machine whose record lists `hubPath`, delete it from `Packages` and `Keys` under that record's lock with `state.UpdateJSON` and rewrite that machine's setup script with `renderFarmSetupScript`, as `writeFarmMachineSetup` does for the target. Add a row to `TestHubThrottle_FollowsTheRecordOfTheHubsFarmMachine` or a pair test that re-pairs a hub and checks `hubFarmMachines` lists only the new machine. Unverified: that a hub is meant to pair with one farm machine at a time; the single `gate.farm.listen` suggests it, but I did not read the pair verb whole."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:248
    summary: The throttle is read once per placement before the wait starts, so a farm wait started before `throttle on` is granted after it and runs at full parallel with no slot lock, and a run whose throttle ends during the lock wait still runs at -p=2 and records throttled_until.
    fix: "Decide the parallel and the record from the throttle as it stands when the farm lease is granted, not before the wait. In `placeRun`, after `placeTier` returns a farm grant, set `throttled` from whether `placed.farm` is a `throttledLease` (a type assertion in the same package) or, when it is not, from a fresh `e.farmThrottle()`; pass that to `runFarm` and set `record.ThrottledUntil` only when it holds. In `placeTier`, read `e.farmThrottle()` again on each ticker pass and, when it turns on while `current` waits on the farm with no slot lock, end that wait with `e.endWait` and start it again through `startWait` with the new throttle, so the run takes the slot before its lease. Add a `TestPlaceTier_*` row with a throttle record written mid-wait. Unverified: that restarting a farm wait loses no queue position the farm values; read `endWait` and the listener's request cancel before choosing between restarting and only applying -p=2 at grant."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/gatecli/farmthrottle.go#holdThrottleSlot
    summary: Under a throttle the one-slot lock is taken in poll order before the farm request, so it ignores the farm queue's priority, and a run waiting on the lock is in no farm report, so other waiters' weighing and expected wait never count it.
    fix: "Choose one: (a) accept that while a throttle holds, this machine's runs reach the throttled farm in lock order, not by priority, and that the weighing does not see lock waiters; then say so in the `holdThrottleSlot` doc comment and in the throttle section of `docs/gate-farm.md`; or (b) order the lock waiters by priority, for example by having each waiter write a wait record with its priority in the farm machine's directory and take the lock only when no waiter of higher priority is recorded, and add those waiters to the farm queue `weighMachines` builds under a throttle."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/countersdoc.go:15
    summary: The package doc that spells out the tier summary line's host span still names only `host local` and `host farm:<machine>`, while the line now adds `farm-throttled` after the host for a run placed under a throttle.
    fix: "Extend the sentence at internal/gatecli/countersdoc.go:15 to say that a run placed while its farm machine is throttled adds `farm-throttled` after the host."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: internal/gatecli/farmthrottle.go#farmThrottleCmd
    summary: The status listing sits on a `status` leaf instead of the bare `lym gate farm throttle` the Goal names; PATTERN-cli-cobra requires that form, but no commit in the range carries a Pattern-Departure trailer naming it.
    fix: "Keep the code. Add a new commit (never an amend) whose message carries the trailer `Pattern-Departure: PATTERN-cli-cobra — a group's bare call prints help and refuses a mistyped leaf, so the throttle listing is the status leaf`."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmthrottle.go#throttleOf
    summary: One unreadable throttle.json fails the whole status listing with a way forward that cannot succeed and stops throttleOf before it reads the other machines, while requestFarmLease's holds reads the same file as on.
    fix: "In `throttleOf`, log an unreadable record with `logger.Warn` and continue to the next machine instead of returning. In `farmThrottles`, list an unreadable machine with an `error` field holding the cause instead of failing, and give `runFarmThrottleStatus` no error path for it; name `lym gate farm throttle off <machine>` as the way forward in that field, since `off` rewrites the record. Leave `holds` in `requestFarmLease` as it is."
  - id: F7
    severity: LOW
    class: design
    origin: handler
    location: internal/gatecli/farmthrottle.go#runFarmThrottleSet
    summary: Only a click asks for a bar refresh, and only the clicking hub's; a throttle set from the terminal, or one that covers other hubs paired with the same farm machine, shows on their bars only at the next push, which backs off to 30s, and a click on the stale field runs on again instead of off.
    fix: "In `runFarmThrottleSet`, on success call `reedengine.RequestBarRefresh` for every hub the set machine's record lists (read its `machine.json` through `state.ReadJSON[farmMachine]` and range over `Keys`), whether or not the call came from a click; keep the click's `ShowToggleOutcome` as it is."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/panebin.go#composeFarmClickCommand
    summary: The click line joins the cd into the session's run directory with `;`, so a failed cd runs the verb in the tmux server's cwd, where it may resolve another hub and throttle that hub's farm machine.
    fix: "Build the directory change as `composeAutonomyClickCommand` does: `changeDir := sh.OrElse(sh.DiscardOutput(sh.ChangeDirToWord(\"#{\"+buttonDirOption+\"}\")), sh.ExitSuccess())`, and chain `changeDir` in place of the bare cd; update the posix row `farm click/posix` in TestComposeSwitchCommand to the `|| exit 0` form the autonomy rows show."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go:294
    summary: notePlacement appends throttled_until to the trace only inside the branch for a placement with a choice, so a throttled placement that weighed nothing carries it in its record but not in the trace.
    fix: "Move the `if placement.ThrottledUntil != nil` append out of the `if choice := placement.Choice; choice != nil` block in `notePlacement`, so it runs for every placement."
---

### [MEDIUM] A re-paired hub stays listed under its old farm machine

**Location:** internal/gatecli/farmmachine.go#writeFarmMachineSetup

**Issue:** `writeFarmMachineSetup` drops a hub from a record only when its path no longer exists, so after a hub pairs with machine B it stays in machine A's `machine.json`.
`hubFarmMachines` then lists both, and `throttleOf` takes the first that is throttled: a throttle on A slows runs sent to B and puts them behind A's slot lock, and `FarmBarLine` shows A's throttle.
The run itself goes to the farm the listener names (`view.machine`), and nothing ties the two together.
With more than one farm machine paired, `pickFarmMachine` with no name sees two hub machines and refuses, so the bar click cannot toggle in that hub, though the summary says the hub default exists for exactly that click.

### [MEDIUM] The throttle is read once, before the wait

**Location:** internal/gatecli/farmroute.go:248

**Issue:** `placeRun` reads `e.farmThrottle()` once and passes the snapshot through `placeTier`, `startWait`, `requestFarmLease` and `runFarm`.
A tier whose farm wait began before `lym gate farm throttle on` is granted later with no slot lock and runs at the farm's full parallel, which breaks the Goal's "for every tier sent to it".
The docs say only a run already on the farm keeps its settings.
The reverse also holds: a throttle that ends during the lock wait still runs the tier at `-p=2` and records `throttled_until`.

### [MEDIUM] The one-slot lock ignores priority and is invisible to the weighing

**Location:** internal/gatecli/farmthrottle.go#holdThrottleSlot

**Issue:** Each farm wait under a throttle polls `throttle-slot.lock` once a second before it sends its farm request.
The farm queue orders requests by priority, but the lock goes to whichever poller tries first after a release, so an upkeep or low-priority run can take the one slot ahead of a higher-priority run from another hub on this machine.
A lock waiter also sends no farm request, so it is in no farm report: other runs' `farmWait` estimates count neither it nor its expected time.
The design records no choice on either point, so the author must decide.

### [LOW] countersdoc.go's summary-line description misses farm-throttled

**Location:** internal/gatecli/countersdoc.go:15

**Issue:** The doc names the host span as `host local` or `host farm:<machine>` only.
`TierSummaryLine` and `docs/gate-farm.md` now add `farm-throttled` after the host.

### [LOW] The status-leaf departure carries no Pattern-Departure trailer

**Location:** internal/gatecli/farmthrottle.go#farmThrottleCmd

**Issue:** The Goal asks the bare `lym gate farm throttle` to print the state.
`pattern/PATTERN-cli-cobra.md` says a non-invocable group prints help on a bare call and that behaviour meant for the group name belongs on a leaf, so the constraint wins and the `status` leaf is right.
Commit 44a96c1a gives the reason in prose, but no commit in the range carries the `Pattern-Departure:` trailer the rubric asks for.
Docs, help text and messages all use the `status` form consistently.

### [LOW] An unreadable throttle record is read three different ways

**Location:** internal/gatecli/farmthrottle.go#throttleOf

**Issue:** `farmThrottles` fails the whole listing on one unreadable `throttle.json` and tells the operator to re-run, which cannot help.
`throttleOf` returns at that record without reading the rest, so placement and the bar see no throttle even when another of the hub's machines holds one.
`requestFarmLease`'s `holds` treats the same file as throttled.

### [LOW] The bar refreshes only after a click, and only for the clicking hub

**Location:** internal/gatecli/farmthrottle.go#runFarmThrottleSet

**Issue:** `RequestBarRefresh` runs only when `--socket` is set.
A throttle set from the terminal, and every other hub paired with the same farm machine, waits for the push cadence, which backs off to `barPushCeiling` (30s).
Meanwhile the field shows the old state, and a click on it picks its leaf from that stale text, so it runs `on` again on a throttle the operator meant to end.

### [LOW] A failed cd in the farm click runs the verb elsewhere

**Location:** internal/reedengine/panebin.go#composeFarmClickCommand

**Issue:** The click line runs the verb even when the cd into `@lym_button_dir` fails, unlike the autonomy click, which ends there.
Since an empty machine name picks the farm machine of the hub the verb starts in, the click can then act on another hub's farm machine.

### [NIT] throttled_until is traced only for placements with a choice

**Location:** internal/gatecli/farmroute.go:294

**Issue:** The trace field sits inside the choice branch of `notePlacement`, so a throttled placement with no weighing leaves it out of the trace.

## Rejected

- No test of placement under a throttle (the `weighMachines` Slots override and `requestFarmLease` wiring): a missing test for a single case that guards no landing, data or record is no finding under the rubric's test economy.
- `TestFarmBarText` asserting the whole field text: the click's condition and the lit style read the `throttled` word from that text, so the test pins data other code reads.
- Under a throttle, `weighMachines` puts every farm holder, from other machines too, into one slot, so the expected farm wait is high when other machines use the farm: the throttle limits this machine to one run there, and treating the farm as busy while anyone holds it is a conservative choice that sends no run wrong.
- The edited reedengine call counts (`attach_test`, `windowsize_test`) and the daemon-wakeups entry: each goes up by exactly the one new pin or file the diff adds, and they still check what they claim.
- FarmBarLine's cost per tick: it reads files only (records, the listener state and the prime's config chain) and starts no process, at the bar push's 5s to 30s cadence.
