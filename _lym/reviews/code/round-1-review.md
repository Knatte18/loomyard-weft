---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: cmd/lym/configstrictness_test.go:67
    summary: internal/areaengine now calls configengine.LoadOrTemplate but is missing from configStrictnessDegradingSet and from PATTERN-config-layers' degrading-callers list, so TestConfigStrictness_PinnedCallSiteSets fails
    fix: "Add the entry `\"internal/areaengine\": true,` to `configStrictnessDegradingSet` in cmd/lym/configstrictness_test.go (beside `\"internal/slackengine\": true,`), and add `areaengine` to the `Degrading callers` set in pattern/PATTERN-config-layers.md:110. Then rerun `lym gate test ./cmd/lym -- -run TestConfigStrictness_PinnedCallSiteSets`, which fails at HEAD with `matching call found but not pinned: internal/areaengine`."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: pattern/PATTERN-config-layers.md:67
    summary: "PATTERN-config-layers' background says \"no hub layer holds an area setting\", but the diff adds the hub-wide area module holding area.enabled; no PATTERN change is declared or landed, and no Pattern-Departure trailer explains it"
    fix: "The run's parent rules on one of two choices. (a) Declare a change to the `Local files` bullet at pattern/PATTERN-config-layers.md:66-67 that admits the hub-wide `area.enabled` switch, which `internal/areaengine` reads with no symbolic link followed, and land that declared text in this diff. (b) Keep the rule and move the switch out of the hub layers, which departs from the board entry's `read area.enabled from the hub's config`. The fixer changes nothing here until the parent rules."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/areaengine/inside_test.go:188
    summary: "Two new t.Skip calls skip a test by design off Linux, which PATTERN-test-speed's 'No test skips by design' forbids: a row bound to one OS is not to be generated on another"
    fix: "In internal/areaengine/inside_test.go, in the `for _, tt := range areaHubTests` loop, replace the `t.Skip` inside `t.Run` with `if tt.switchOn && runtime.GOOS != \"linux\" { continue }` placed before `t.Run`. In internal/hubregistry/area_test.go:170-172, remove the `t.Skip` and wrap the whole `t.Run(\"AreaFileWithTheSwitchOnIsOn\", ...)` call in `if runtime.GOOS == \"linux\" { ... }`. Keep each reason as a comment above its guard."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/areaengine/file.go:210
    summary: "When the area file exists and area.enabled cannot be read, Proc.IsAreaHub returns the error before it consults the scope. An agent inside a running area can make the switch unreadable, which it can do because it writes the board config (a symbolic link, a FIFO or bad YAML at _bolt/_lym/config/area.yaml). That fails lym area stop, the guard, and hubregistry's Live and Record for every hub on the machine. Off Linux it also fails every hub that has an area file."
    fix: "In `Proc.IsAreaHub` (internal/areaengine/file.go:210), fail closed. When `AreaOn` returns an error, answer `true, nil`: the hub counts as an area hub. Update the doc comment to say a switch that cannot be read counts as on. The diagnostic still reaches the operator, since `areacli.HubRefusal` (internal/areacli/guard.go:115) calls `AreaOn` again and returns its error as the refusal. `lym area stop` then finds the hub, `hubregistry.areaOff` answers false (an area hub, read nothing under it), `hubgeom.areaStanding` answers outside, and off Linux a hub with an area file stays an area hub as it was before the change. Unverified: that no caller of `IsAreaHub` other than those read relies on the error, since `machinecli/hubs.go`, `creelcli/hubdirectory.go:196` and `claudeengine/machineusage.go:134` were read only at their call lines."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/hubgeom_test.go:38
    summary: "No test reaches the new boot refusal for a hub whose area.enabled is on while it has no area file (refuseBootWithoutAreaFile, areaboot.go:35-39). It guards a hub that asks for an area from starting its tmux server outside one."
    fix: "Add a row or step to `TestReedGeometry` (internal/hubgeom/hubgeom_test.go:38, tier0). Write `enabled: true` to `configengine.ConfigFile(fabriclayout.BoltDir(<the fixture hub>), areaengine.ConfigModule)`, call `ReedGeometry`, and assert that `BootArea` is non-nil and that calling it returns an error whose text holds `lym area init`. Pass over the row off Linux before `t.Run`. Unverified: that `TestReedGeometry`'s fixture builds a hub with a `_bolt/_lym` directory, and that no area file for that hub's key exists under the process's real user config directory. If either does not hold, add the row to `TestAreaHubRefusal` (cmd/lym/areahubrefusal_integration_test.go) as a second hub with the switch on and no area file. Unverified: that the test fails once the refusal is removed."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-tests
    location: internal/areacli/cli_test.go:248
    summary: "ASupervisedRelayOfNoSupervisorIsRefused used to assert that no run-process record exists; now it asserts only that the set is unchanged, with no Loosened-Check trailer. The new form also fails spuriously when the background push of the earlier switch write ends its record between the two reads."
    fix: "Before the relay in `ASupervisedRelayOfNoSupervisorIsRefused`, wait until `fabriclayout.RunProcDir(h.hub.Path)` holds no record. Poll with a short tick and a one-minute deadline, since the test has no signal from the background push. Then restore the original assertion that the directory holds no record after the refused relay, and drop `recordsBefore`, `recordsAfter` and `recordNames` if nothing else uses them. Unverified: that the background push always removes its record once it ends, and that the test still fails once the relay leaves a record."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/hubgeom/areaboot.go:30
    summary: "The board entry asks that lym beam start, with area.enabled on, boot the hub inside its area through the supervisor. From a host shell the diff instead keeps refusing beam start over an area hub, naming lym area start. The change description gives this as its own design decision, not as a parent correction."
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept the refusal naming `lym area start` and `lym reed attach` as meeting the entry, and record that. (b) Build it: `lym beam start` from a host shell over a hub whose switch is on starts the area as `lym area start` does, and boots through the supervisor. The fixer leaves the code as it is until the parent rules."
  - id: F8
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/areaengine/config.go:120
    summary: "A hub that already runs with an area file keeps its area only until it stops. With the switch off by default, its next start runs with no area, and no refusal, warning or migration tells the operator that the confinement they set up is gone."
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept it, under the entry's `off by default now`. (b) Make it visible: when `areaBoot` (internal/hubgeom/areaboot.go:22) finds an area file with the switch off, it logs a warning through `internal/logger` naming the area file and `lym config area --set enabled=true`. The fixer leaves the code as it is until the parent rules."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubregistry/doc.go:17
    summary: "The hubregistry package doc still says an entry stays while the hub's area file exists, and that outside an area nothing under an area hub is read. areaOff now also needs area.enabled on, and it reads the hub's _bolt/_lym/config/area.yaml."
    fix: "In internal/hubregistry/doc.go, rewrite line 17 to read `The entry stays while the hub's area file exists and its area.enabled is on, or a scope of its area holds a process;`. Rewrite line 19's claim to read `Outside an area nothing under an area hub is read but its area switch, opened with no symbolic link followed:`, keeping the rest of that sentence."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:54
    summary: "The Merge danger section calls the door two-way, though the diff changes what a setting means: an area file alone no longer turns a hub's area on. The blast radius `area` names less than the diff can break: every Linux hub's reed boot now reads _bolt/_lym/config/area.yaml (areaboot.go:35), and the guard and the hub registry read it too."
    fix: "In _lym/landing/summary.md, set the `## Merge danger` lines to `**Door:** one-way` and `**Blast radius:** hub`."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:24
    summary: "The summary says the switch is read only when the area file exists, but areaBoot reads it through areaengine.Enabled on every Linux boot of a hub whose area is not running, with or without an area file (areaboot.go:35)"
    fix: "In _lym/landing/summary.md:24, replace the sentence with: `The guard, the area verbs and the registry read it only when the area file exists, so a walk up the working directory's ancestors reads nothing for a directory with no area file; a server boot outside a running area reads it on every hub.`"
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areaengine/config.go:112
    summary: "Enabled's read error names no way forward. Because the boot reads the switch on every Linux hub, a malformed or linked area.yaml stops the tmux server of a hub with no area, and the error gives no hint how to recover."
    fix: "In `Enabled` (internal/areaengine/config.go:112), add a way forward to the wrapped error. Have it name the file: `area: read %s of the hub %s: %w; way forward: fix or remove %s from a host shell`, with `configengine.ConfigFile(fabriclayout.BoltDir(hubPath), ConfigModule)` as the last argument."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/areaboot.go:46
    summary: "With area.enabled on and no area file, the server boot refuses, but RefuseSpawnOutsideArea does not refuse a dobby or creel daemon spawn, because areaStanding answers outside=false. That falls short of the summary's claim that the hub never starts outside an area it asks for."
    fix: "In `RefuseSpawnOutsideArea` (internal/hubgeom/areaboot.go:46), after `areaStanding` answers not inside and not outside on Linux, read `areaengine.Enabled(hubPath)`. When it is on, return a refusal naming `lym area init`, as `refuseBootWithoutAreaFile` does."
  - id: F14
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/areacli/guard.go:60
    summary: "On a stopped area hub with the switch on, the guard refuses lym config area from a host shell. Turning the area off then takes lym area start, a write from a pane and lym area stop, or removing the area file by hand. That works against the entry's 'choosing between them is to be easy'."
    fix: "Defer to the run's parent, who rules on one of two choices. (a) Accept the cost the change description records. (b) Exempt `lym config area` from the guard over an area hub from a host shell, in `IsExemptCommand` (internal/areacli/guard.go:32). The fixer leaves the code as it is until the parent rules."
  - id: F15
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/cli_test.go:560
    summary: "The comment says the registry lists an area hub only while its area file exists, but the step now also turns the switch on"
    fix: "In internal/creelcli/cli_test.go:560, change the comment to `// The registry lists an area hub only while its area file exists and its switch is on; the verb looks for the file under XDG_CONFIG_HOME.`"
---

### [BLOCKING] areaengine missing from the pinned degrading set
**Location:** cmd/lym/configstrictness_test.go:67
**Issue:** I ran `lym gate test ./cmd/lym -- -run TestConfigStrictness_PinnedCallSiteSets`, and it fails with "matching call found but not pinned: internal/areaengine". The guard is `//lym:only parent-align finalize`, so no task gate ran it, and it would fail the landing. The Strictness list in PATTERN-config-layers lacks `areaengine` too.

### [BLOCKING] A hub layer now holds an area setting, against PATTERN-config-layers
**Location:** pattern/PATTERN-config-layers.md:67
**Issue:** The background says "no hub layer holds an area setting". The diff adds the `area` hub-wide module (internal/configreg/configreg.go, internal/areaengine/config.go). This directive declares no PATTERN change, and no commit carries a `Pattern-Departure:` trailer. Here the constraint conflicts with the board entry, which asks for `area.enabled` in the hub's config. The constraint wins, so the finding is BLOCKING. Settling it needs the parent to declare the change.

### [BLOCKING] Tests skip by design off Linux
**Location:** internal/areaengine/inside_test.go:188
**Issue:** `inside_test.go:188` and `internal/hubregistry/area_test.go:172` call `t.Skip` off Linux. PATTERN-test-speed's "No test skips by design" says such a row or subtest is not generated on another OS.

### [MEDIUM] A switch that cannot be read fails area stop and the registry
**Location:** internal/areaengine/file.go:210
**Issue:** `if err != nil || on { return on, err }` returns before `ScopeHoldsProcess`. The switch file lies in the board config, which agents inside the area write. So an agent can make `lym area stop` and the guard fail for its running area, and can make `hubregistry.Live` fail for every hub on the machine (hubregistry.go:274-276). Off Linux, `OpenBeneath` returns `errors.ErrUnsupported`, so any hub with an area file now errors there too.

### [MEDIUM] The boot refusal with the switch on and no area file has no test
**Location:** internal/hubgeom/hubgeom_test.go:38
**Issue:** `refuseBootWithoutAreaFile` keeps a hub that asks for an area from starting outside one. The `SwitchOnAndNoFile` row checks only `IsAreaHub`, and nothing reaches the boot.

### [MEDIUM] The run-process record check was loosened, and it can now fail spuriously
**Location:** internal/areacli/cli_test.go:248
**Issue:** The old check asserted that the directory holds no record. The new one compares the records before and after the relay, and commit f36b9e16c carries no `Loosened-Check:` trailer. The record taken before belongs to an in-flight background push. If that push ends between the two reads, the sets differ.

### [MEDIUM] lym beam start does not boot through the supervisor as the entry asks
**Location:** internal/hubgeom/areaboot.go:30
**Issue:** The entry says that with the switch on, `lym beam start` boots the hub inside its area through the supervisor. From a host shell the diff keeps the guard's refusal naming `lym area start`. The change description defends this in its own design section (summary.md:32-34), so the parent has to rule.

### [MEDIUM] Existing area hubs silently lose their area at the next start
**Location:** internal/areaengine/config.go:120
**Issue:** Before this change the area file alone turned the area on. After it, the template's `enabled: false` turns every existing area hub into a hub with no area at its next start, and nothing tells the operator.

### [MEDIUM] hubregistry's package doc describes the old rule
**Location:** internal/hubregistry/doc.go:17
**Issue:** Line 17 ties the entry to the area file alone. Line 19 says nothing under an area hub is read outside an area, but `areaOff` now reads the switch under the hub.

### [MEDIUM] Merge danger understates the change
**Location:** _lym/landing/summary.md:54
**Issue:** The rubric makes a two-way call a finding when the diff changes what a setting means, and the area file's meaning changes here. The blast radius `area` misses that every Linux hub's server boot now reads the board's `area.yaml`.

### [LOW] The summary says the switch is read only with an area file
**Location:** _lym/landing/summary.md:24
**Issue:** `areaBoot` calls `areaengine.Enabled` for every hub whose area is not running, whether or not it has an area file.

### [LOW] The switch read error names no way forward
**Location:** internal/areaengine/config.go:112
**Issue:** The error reaches every server boot on Linux and the guard, and does not say how to recover.

### [LOW] A daemon spawn is not refused when the switch is on and there is no area file
**Location:** internal/hubgeom/areaboot.go:46
**Issue:** `areaBoot` refuses that case, but `RefuseSpawnOutsideArea` does not.

### [LOW] Turning the switch off from a host shell is refused over a stopped area hub
**Location:** internal/areacli/guard.go:60
**Issue:** `lym config` is not exempt from the guard, so the "off" direction takes starting the area first.

### [NIT] A stale creelcli test comment
**Location:** internal/creelcli/cli_test.go:560
**Issue:** The comment names only the area file, while the code below it also turns the switch on.

## Rejected

- The code-affected-set lens said `lym config area --unset enabled` prints no notice because the unset skips `reportHubWrite`. False: `unsetKeys` (internal/configcli/configcli.go:241) is a `layerWrite` passed to `setModule`. A hub-wide module's write goes through `setHubWide` into `reportHubWrite`, which adds the notice.
- The code-tests lens's note on the non-Linux `t.Skip` calls is kept as F3, not rejected; it is listed here only because that lens flagged it as outside its scope.
- The code-correctness lens's separate findings on `hubregistry` propagation (its F2) and off-Linux failure (its F4) share one cause and one fix with its F1. They are merged into F4.
