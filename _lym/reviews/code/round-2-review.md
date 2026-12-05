---
verdict: BLOCKING
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: consistency
    location: pattern/PATTERN-config-layers.md:67
    summary: PATTERN-config-layers' Local files bullet still says no hub layer holds an area setting, while the diff adds the hub-wide area module whose area.enabled internal/areaengine reads from the hub's board config
    fix: "In pattern/PATTERN-config-layers.md, rewrite the bullet at lines 66-67 to admit the switch. Keep its first sentence and its claim that only `internal/areaengine` reads the area file from outside the area, and replace `and no hub layer holds an area setting.` with text such as: `The one area setting a hub layer holds is the hub-wide area module's switch, area.enabled, which internal/areaengine reads with no symbolic link followed; the area is on only while the area file exists and the switch is on.` Keep the bullet's semantic line breaks: one sentence per line, under 120 characters each. The parent ruled this finding in scope, so no Pattern-Departure trailer is needed."
  - id: F2
    carries: F7
    severity: MEDIUM
    class: decision
    location: internal/hubgeom/areaboot.go#areaBoot
    summary: The board entry asks that lym beam start, with area.enabled on, boot the hub inside its area through the supervisor; from a host shell the diff keeps refusing beam start over an area hub and names lym area start, as the change description's own design decision rather than a parent correction
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept the refusal naming `lym area start` and `lym reed attach` as meeting the entry. (b) Build it: `lym beam start` from a host shell over a hub whose switch is on starts the area as `lym area start` does, then boots through the supervisor. The fixer leaves the code as it is until the parent rules."
  - id: F3
    carries: F8
    severity: MEDIUM
    class: decision
    location: internal/areaengine/config.go#AreaOn
    summary: A hub that already runs with an area file keeps its area only until it stops; with the switch off by default its next start runs with no area, and no refusal, warning or migration tells the operator the confinement is gone
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept it, under the entry's `off by default now`. (b) Make it visible: when `areaBoot` (internal/hubgeom/areaboot.go) finds an area file with the switch off, it logs a warning through `internal/logger` naming the area file and `lym config area --set enabled=true`. The fixer leaves the code as it is until the parent rules."
  - id: F4
    carries: F14
    severity: LOW
    class: decision
    location: internal/areacli/guard.go#IsExemptCommand
    summary: "On a stopped area hub with the switch on, the guard refuses lym config area from a host shell, so turning the area off takes lym area start, a write from a pane and lym area stop, or removing the area file by hand; that works against the entry's ease of choosing"
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept the cost the change description records. (b) Exempt `lym config area` from the guard over an area hub from a host shell, in `IsExemptCommand` (internal/areacli/guard.go). The fixer leaves the code as it is until the parent rules."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
    answer: The fixer gave no disposition and pattern/PATTERN-config-layers.md:66-67 still reads that no hub layer holds an area setting; the diff's only change to that file is the degrading-callers line.
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: The fixer's areaboot_linux_test.go calls areaBoot and RefuseSpawnOutsideArea with the switch on and no area file and asserts both refusals name lym area init; it passes at tier0.
  - id: F6
    status: resolved
    answer: The test now asserts no record of the Slack relay's role under any owner directory, which still catches a record the refused relay leaves; commit a110e5581 carries a Loosened-Check trailer with a measured cause.
  - id: F7
    status: open
    answer: Held by the parent, and no added entry settles it.
  - id: F8
    status: open
    answer: Held by the parent, and no added entry settles it.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: open
    answer: Held by the parent, and no added entry settles it.
  - id: F15
    status: resolved
---

### [BLOCKING] PATTERN-config-layers still forbids a hub layer area setting

**Location:** `pattern/PATTERN-config-layers.md:67`

**Issue:** The `Local files` bullet ends with "no hub layer holds an area setting".
The diff adds the hub-wide `area` module, whose `area.enabled` lives in the hub's board config and decides whether the area is on.
The parent ruled the prior finding in scope, but the fixer made no change, so the repository's rule and the code still disagree.

### [MEDIUM] A host-shell beam start still refuses instead of booting through the supervisor

**Location:** `internal/hubgeom/areaboot.go#areaBoot`

**Issue:** Carried from round 1, held by the parent.
`areaBoot` returns `refuseBootOutsideArea` for an area hub booted from outside its area, so `lym beam start` from a host shell refuses and names `lym area start`.
The entry's Idea says the hub boots inside its area through the supervisor.

### [MEDIUM] An existing area hub loses its area silently at its next start

**Location:** `internal/areaengine/config.go#AreaOn`

**Issue:** Carried from round 1, held by the parent.
`AreaOn` answers false for a hub with an area file and no switch, and the template sets the switch off.
No warning or migration tells the operator of a hub that ran in an area before this change.

### [LOW] The guard refuses lym config area over a stopped area hub from a host shell

**Location:** `internal/areacli/guard.go#IsExemptCommand`

**Issue:** Carried from round 1, held by the parent.
Turning the switch off for a stopped area hub cannot be done with `lym config area` from a host shell.

## Focus verdicts

- `Proc.IsAreaHub` with an area file and an unreadable switch answers `true, nil` (`if err != nil || on`), so it never fails.
  `findAreaHub` finds the hub for `lym area stop`.
  `hubregistry.areaOff` answers false, so `Live` and `Record` keep the hub and fail on no other hub.
  `HubRefusal` calls `AreaOn` again and returns the read error, which names a way forward.
  The row `IsAreaHub_AreaFileAndUnreadableSwitchCountsAsOn` pins it.
  Not a defect.
- With the switch on and no area file on Linux, `areaBoot` returns `refuseBootWithoutAreaFile` and `RefuseSpawnOutsideArea` returns its own refusal.
  Both name `lym area init`.
  `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` reaches both.
  `lym gate test ./internal/areaengine ./internal/hubgeom` passed at tier0, with 251 passed, 0 failed and 13 skipped.
  Not a defect.
- `internal/areaengine` appears in both `configStrictnessDegradingSet` and the pattern's degrading-callers list.
  `sheddriver` and `codexengine` call `LoadOrTemplate` and sit in the test set but not in the pattern's list.
  That gap predates the review range, so this incremental round raises no finding on it.
