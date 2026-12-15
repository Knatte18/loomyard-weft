---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmthrottle.go#FarmBarLine
    summary: reed's status bar still reads a hub whose farm listener is not running as farm down, while the hub view's header and farm panel now call that state idle
    fix: "In internal/gatecli/farmthrottle.go, give the bar's farm field the hub view's three states. Change farmBarText to take a state word in place of the connected bool, and in FarmBarLine pick it as readFarmState in internal/hubview/farm.go does: on a read error, down; when the listener is not live and record.BindCause is empty, idle; when record.DownReason(live) is non-empty, down; otherwise up. Render it as `farm <state>`. gatecli cannot import hubview, so declare the three words as constants in gatecli. Update the rows of the farmBarText table test in internal/gatecli/farmthrottle_test.go (around line 212) to the new parameter, and add an idle row."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubview/gateruns_test.go#TestGateRows_ShowTheHubsRunsInFlightAndItsLatestEnded
    summary: the test no longer asserts an ended row's tier, host and outcome state, which the old landed row pinned, and no commit carries a Loosened-Check trailer
    fix: "In TestGateRows_ShowTheHubsRunsInFlightAndItsLatestEnded, keep the ended rows by name as well as their order, for example in a second map built in the same loop over gateRows. Assert that the row named broken has Tier \"tier0\", Host \"here\", State gateFailed and InFlight false. The expected tier string is unverified: it assumes RunRecord.TierKey gives tier0 for Tier 0 with no GateKey, as the in-flight rows' tier1 suggests. Also unverified: that the test fails once gateRows sets a wrong tier, host or state on an ended row."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/header.go#serveHeader
    summary: the header joins readFarmState's error with readHubGate's, but both run farmlisten.Held and readFarmQueue, so one failed listener read shows its cause more than once in the gate cause
    fix: "In serveHeader, keep `farmState = farmDown` on a farmErr, but join farmErr into GateCause only when gateErr is nil. readHubGate already reports a Held error and any queue error through readFarmQueue (internal/hubview/gateruns.go readFarmQueue). readFarmState's ReadState error on a listener that is not live is the one cause gateErr lacks, and it then shows alone."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: internal/hubview/farm_test.go#TestFarmPanel
    summary: the MachineWithNoFarmMachine row duplicates TestServer's FarmPanelOfAnUnpairedHub, which already asserts the same no-farm-machine message
    fix: "Drop the MachineWithNoFarmMachine row from TestFarmPanel in internal/hubview/farm_test.go. internal/hubview/server_test.go's FarmPanelOfAnUnpairedHub subtest keeps the message. To keep the row's one extra check, also assert there that the body does not contain \"farm switch\"."
  - id: F5
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/hubview/actions.go#checkAction
    summary: an open-pane on a prime session that no longer asks is refused with a message naming an empty run, as in "no asking item of the run  waits now"
    fix: "In checkAction, when len(items) == 0 and spec.kind is KindAsking, name the session in the refusal: `no asking item of the session <strand> waits now; refresh the page for the items that do`, with form.Get(\"strand\") as the strand. Keep the current message for every other kind."
---

### [MEDIUM] Reed's status bar still says farm down for an idle listener

**Location:** `internal/gatecli/farmthrottle.go:351-382` (`FarmBarLine`, `farmBarText`)

**Issue:** The Goal's farm-state change is to say "farm down" only for a listener that runs and cannot reach the farm.
The diff makes that split in the hub view's farm panel and header.
`FarmBarLine` still passes `record.DownReason(live) == ""` to `farmBarText`.
`DownReason(false)` is non-empty for any listener that is not live (`internal/farmlisten/state.go:137-138`), so the bar of every hub with no recent gate call says `farm down`.
The header of the same hub now says `farm idle`.

### [MEDIUM] The gate rows test stopped checking an ended row's fields

**Location:** `internal/hubview/gateruns_test.go`, `TestGateRows_ShowTheHubsRunsInFlightAndItsLatestEnded`

**Issue:** At the review base, the test asserted the `landed` ended row's tier, host, state and in-flight flag.
The rewrite collects only the names of the ended rows and checks their order.
Its `Render` check matches only `<td>broken</td>`.
No assertion now pins the tier, host or outcome an ended row carries, and no commit in the range has a `Loosened-Check:` trailer.

### [LOW] The header reports one farm read failure more than once

**Location:** `internal/hubview/header.go:165-172`

**Issue:** `readHubGate` calls `readFarmQueue`, which runs `farmlisten.Held` and, while a listener runs, `ReadState`.
`readFarmState` runs `Held` and `ReadState` and then `readFarmQueue` again.
`errors.Join(gateErr, configErr, farmErr)` therefore shows a failed lock probe or queue read two or three times in the gate cause.

### [LOW] TestFarmPanel repeats the unpaired-machine case of TestServer

**Location:** `internal/hubview/farm_test.go`, row `MachineWithNoFarmMachine`

**Issue:** The row renders the farm panel with zero `FarmFacts` and asserts "No farm machine is paired with this machine".
`TestServer`'s `FarmPanelOfAnUnpairedHub` subtest (`internal/hubview/server_test.go:162-169`) asserts the same message through the server.
The repository keeps no test that another already covers.

### [NIT] The open-pane refusal names an empty run for a prime session

**Location:** `internal/hubview/actions.go:368-370`

**Issue:** A prime session's item has no slug.
When its session stops asking before the post, the refusal is built from the empty slug and reads "no asking item of the run  waits now".

## Rejected

- code-scope's LOW: a failed bind reads as down, not idle. The Goal's idle state is a listener that the next gate call starts. A listener whose bind failed carries a cause with its own way forward, and it is a farm that cannot take runs. Calling it idle would hide that cause, and `docs/hub-view.md` states the rule.
- code-correctness's LOW: the pair command for an IPv6 farm machine shows the directory's replaced host. The farm machine record (`internal/gatecli/farmmachine.go:30-35`) holds no SSH destination, so the fix needs a record format change the Goal does not ask for. The change description names the limit, and the panel still names the machine.
