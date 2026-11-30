---
verdict: APPROVED
findings:
  - id: F1
    carries: F10
    severity: LOW
    class: scope
    location: internal/boardengine/beammodes.go#settingsSection
    summary: The board entry asks the README's Settings table to show the hub cap beside each beam's, and the parent ruled that in scope; the diff still shows it only on the hub line under the table (hubSettingsLine), with no cell in any table row
    fix: "In internal/boardengine/beammodes.go, give the Settings table a Hub max runs column beside Max runs. In settingsSection, build the header as columnBeam, then settingLabels, then hubMaxRunsLabel, and append to each row's cells (after b.settingCells(project)) one cell holding codeSpan(b.modes.Hub.MaxRuns.Value), or unreadText when b.modes.Hub.MaxRuns.Unread; the value is the prime's, so every row, a beam not read on this machine included, shows the same hub value. Remove the hubMaxRunsLabel entry and its maxRuns local from hubSettingsLine and change that function's doc back to naming the gate slots, the default recipe and each recipe's default run profile. Update the Settings paragraph of internal/boardengine/doc.go (a row shows autonomy, the pull-request setting, the window mode in force, max runs and the hub's max runs; the line under it names the gate slots, the default recipe and the default run profiles) and the matching sentence in docs/overview.md under the README's Settings section. Update the Board README bullet of _lym/landing/summary.md and drop its design decision that argues for the hub line."
  - id: F2
    carries: F11
    severity: LOW
    class: decision
    location: internal/dobbyengine/starts.go#startReady
    summary: An open front task starts past beam.hub_max_runs; the board entry asks every dobby to check the hub cap before a start and grants no front-task exemption, and no added entry settles it
    fix: "Two choices for the parent: accept the exemption, which extends the existing beam.max_runs one, or drop the !pastMaxRuns condition on the hub check in startReady and the matching isFront skip in BuildView (internal/dobbyengine/view.go), and change the AnOpenFrontTaskStartsPastAFullHub row of TestStartReady_HubMaxRuns to want no start. The fixer leaves the code in place and defers this finding to the run's parent."
prior:
  - id: F1
    status: resolved
    answer: ConfigSpec classifies HubMaxRunsKey as configengine.CategoryMachine, and TestModules_EveryTemplateKeyClassified now wants it in beam's LocalDenied and machine keys.
  - id: F2
    status: resolved
    answer: HubSlots skips a done run unless lockHeld reads its driver lock held, and TestHubSlots has rows for both cases.
  - id: F3
    status: resolved
    answer: doc.go and the change description now state the bound as up to the free slots each dobby's own hub read saw, with the two-dobby example.
  - id: F4
    status: resolved
    answer: The Merge danger section reads one-way and hub.
  - id: F5
    status: resolved
    answer: TestStartReady_HubMaxRuns counts hub reads (0 with no ready task, 1 for a tick that starts two), holds starts on a failed read with no tick error, and asserts the resume line.
  - id: F6
    status: resolved
    answer: Rows added for the pawl run, Ready() under AtHubMaxRuns and HubUnread, the refused hub cap in BeamModes, and the board refresh on a machine-layer write of hub_max_runs.
  - id: F7
    status: resolved
    answer: DobbyViewReader.Read builds the view with Hub nil and HubUnread set, with one Warn, and its doc says so.
  - id: F8
    status: resolved
    answer: startReady breaks on a failed hub read through the hubRead episode and returns nil, so the rest of the tick runs.
  - id: F9
    status: resolved
    answer: An owner read failure leaves the run out with one Warn; an invalid anchor still fails the read, as battenRunsWhere documents.
  - id: F10
    status: open
    answer: Ruled in scope by the parent, and the code still puts the hub cap on the hub line only; carried as F1 with class scope.
  - id: F11
    status: open
    answer: Held by the parent, and no added entry settles it; carried as F2.
  - id: F12
    status: resolved
    answer: The battencli package doc names beam.hub_max_runs in the header and the waits-on list.
  - id: F13
    status: resolved
    answer: The View doc names beam.hub_max_runs.
  - id: F14
    status: resolved
    answer: docs/overview.md says max runs across the prime and every beam on that machine.
---

### [LOW] The hub cap is not shown in the Settings table beside each beam's max runs

**Location:** `internal/boardengine/beammodes.go#settingsSection`

**Issue:** The entry's Idea asks that "the README's Settings table shows the hub cap beside each beam's", and the parent ruled the earlier finding in scope.
`settingsSection` still builds its header from `settingLabels` alone, and `settingCells` returns one cell per BeamMode setting, so no table row carries the hub cap.
The value appears only in `hubSettingsLine`, the line under the table.

### [LOW] An open front task starts past beam.hub_max_runs

**Location:** `internal/dobbyengine/starts.go#startReady`

**Issue:** The hub check runs only when `!pastMaxRuns`, so an open front task starts whatever the hub count.
The board entry asks every dobby to check the hub cap before a start and names no exemption.
The parent holds this ruling, and the decision record carries no added entry that settles it.

## Focus notes

- **Category of beam.hub_max_runs.** `CategoryMachine` matches PATTERN-config-layers' Machine category (a bound on a resource every worktree of the hub on that machine shares) and mirrors `gate.slots`.
  The prime's stack resolves the key over the hub file, the prime's worktree file and the machine file; the local layer refuses it.
  The key's doc, the template comment and the change description agree with that; `ConfigSpec`'s doc is right that every other beam key is `CategoryNone`.
- **One slot rule.** `HubSlots` and the dobby's own count both drop runs whose entry ended, pawl runs without their hold, and runs whose seed, parent or status does not read.
  Done runs: the dobby drops a done run unless its own pass is in flight, while `HubSlots` and `BuildView` use the held driver lock, the closest an outside reader gets.
  Ownership: the dobby's `slotsTaken` reads its record's `OwnedElsewhere`, which a pass exit sets; `HubSlots` reads the board's owner through the registry.
  The two can disagree for a tick around a hand-over. Not BLOCKING, so this incremental round raises nothing for it.
- **Overshoot bound.** With each dobby limited to its own free slots and its own first passes counted through its flights, total starts are bounded by the sum of the free slots each dobby saw, as doc.go states.
  A run whose pair's parent does not yet read is also left out of `HubSlots`, so the invisible window can last past the status file. That loosens the wording only, not the bound.
- **Failed hub read.** `startReady` breaks and returns nil, so `countLandings` and `clearDoneRuns` still run. The view marks each task awaiting a turn `HubUnread` instead of failing.
  Both match their docs and doc.go.
- **Coverage.** Every behaviour the focus lists has a row that fails when it breaks.
  The battencli rendering of the "an unread beam.hub_max_runs" reason has no row; incremental rules allow only BLOCKING new findings, and this is not BLOCKING.
- **Merge danger.** One-way and hub cover it: an older binary refuses a hub file that sets `hub_max_runs`, and the default of 8 starts capping every existing hub on upgrade.
  An older binary never stacks `beam.machine.yaml`, since its beam spec has no machine key.
