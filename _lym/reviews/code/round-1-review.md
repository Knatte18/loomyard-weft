---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/machinesetup/items.go#kernelItems
    summary: On a kernel tenter refuses, machine setup reads both kernel items n/a and exits zero, which reverses the record's text that it reads the Landlock check as refused and exits non-zero
    fix: "Leave the code in place and defer this finding to the run's parent. The record's machine-setup paragraph says the command reads the Landlock check as refused and exits non-zero where the kernel fails it, and that the report takes state n/a into account too. The diff instead makes kernelItems return StateNotApplicable for both items and makes Result.Complete count n/a as complete, so the command exits zero. The change description names this as the writer's own reading, and no ruling settles it. The parent rules on one of two choices: n/a replaces the refusal, as built; or the Landlock item stays refused with a non-zero exit and the report shows the n/a state beside it."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-tent-git-writes.md:127
    summary: The start-check background still exempts starts where tenter reports landlock not enforced, a leniency the diff removed from checkStart
    fix: "In pattern/PATTERN-tent-git-writes.md, section `## The start check`, replace the bullet `- Where tenter reports its landlock layer not enforced, neither refusal applies.` with a bullet saying that in tenting state n/a, on a kernel that cannot enforce tenter's file grants, no start makes a check start, so neither refusal applies. TestTentReach's n/a rows hold that."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-agent-addressing.md:25
    summary: The rule text still says a sender is tented when its hub has shuttle.tenting on, but creel now counts a hub's senders tented only in tenting state on
    fix: "In pattern/PATTERN-agent-addressing.md line 25, change `a sender is tented when its hub has `shuttle.tenting` on` to say a sender is tented when its hub's tenting is on, meaning `shuttle.tenting` on and a kernel that enforces tenter. That matches creelcli/tenting.go's HubTenting, which returns cfg.TentingState() == shuttleengine.TentingOn. Leave the rest of the line as it is."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: internal/hubview/actions.go#tentingArgs
    summary: The hub view refuses a write in state n/a only in its template, so a POST from a page drawn before the state turned n/a still writes the hub-wide switch
    fix: "Refuse the tenting action on the server while the hub's tenting state is n/a, as the farm action checks hub.ReadFarm() before its write (actions.go, the farm machine check above tentingArgs). The refusal names the state and that nothing was written. Unverified: whether the hub interface the actions table holds already exposes a read of the header facts, which viewcli/header.go's readHeader fills, including TentingNotApplicable. If it does not, add a read of the prime's shuttle config state to that interface and wire it in viewcli. Also drop the change description's claim that a hand-crafted post is harmless: the default layer lives in the Bolt checkout, which every machine of the hub reads."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/hub-view.md:154
    summary: The hub view doc says the tenting switch shows only on or off, but the diff adds an n/a display with no buttons
    fix: "In docs/hub-view.md, after the sentence `The tenting switch shows `shuttle.tenting`, `on` or `off`, ...`, add that on a machine whose kernel cannot enforce tenter it shows a plain `n/a` and offers no write."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-strand-broker.md:77
    summary: The background says the dobby starts creel's daemon while shuttle.tenting is on, but it now starts it only in tenting state on
    fix: "In pattern/PATTERN-strand-broker.md line 77, change `the dobby starts it while `shuttle.tenting` is on` to `the dobby starts it while tenting is on: `shuttle.tenting` on, on a kernel that enforces tenter`."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:201
    summary: The package doc still names off Linux as a switch-on case that finds no tenter and errors, but off Linux is now state n/a and code runs untented with no error
    fix: "In internal/shuttleengine/doc.go line 201, drop `, as off Linux,` from `With the switch on and no lym binary to run tenter, as off Linux, or a check start tenter refuses, it is an error.`, as the diff already did at line 120."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/doc.go:326
    summary: The package doc still says the dobby starts creel, watches the policy and renews logins while the tenting switch is on; each now gates on tenting state on
    fix: "In internal/beamcli/doc.go lines 326, 329 and 332, replace `while the tenting switch is on` with `while tenting is on`, matching the dobbyprime.go comments the diff updated."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelengine/doc.go:75
    summary: The package doc still says a strand is tented while its hub's switch is on, but HubTenting now reports tenting on, the switch on and a kernel that enforces tenter
    fix: "In internal/creelengine/doc.go, change line 75 `A strand is also tented while its hub's switch is on.` to `A strand is also tented while its hub's tenting is on: the switch on, on a kernel that enforces tenter.` Change line 83 `while the hub's switch is on or cannot be read` to `while the hub's tenting is on or cannot be read`. Change `the hub's tenting switch` on line 73 to `whether the hub's tenting is on`."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/strandbroker/refusal.go:39
    summary: The RuleTenting comment still says it refuses while the hub's tenting switch is off, but it now also refuses in tenting state n/a
    fix: "In internal/strandbroker/refusal.go line 39, change the comment to `RuleTenting refuses a start or relaunch while the hub's tenting is off or n/a.` Leave the rule's value `tenting-off` as it is, since callers and records may read it."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The blast radius says shuttle, but the diff also changes the dobby's upkeep, creel's placement, the strand broker, reed's bar and machine setup
    fix: "In _lym/landing/summary.md, section `## Merge danger`, change `**Blast radius:** shuttle` to `**Blast radius:** tenting`, the one word that covers every module the diff gates on the new state."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttlecli/tentingset.go#setTentingFromClick
    summary: A click in state n/a, the documented no-op, comes back as an error logged at Warn as a failed click, and its text carries no way forward although the doc comment says it does
    fix: "In setTentingFromClick, return the n/a case as a message with a nil error, like the `already` case: `lym: tenting is n/a on this machine, whose kernel cannot enforce tenter, so <key> was not changed`. Then RunE neither logs it at Warn nor prefixes it as a failure. Update the doc comment's sentence `So is a click in tenting state n/a, which writes nothing.` to say such a click writes nothing and shows that message."
---

### [MEDIUM] Machine setup's kernel verdict reverses the record's wording

**Location:** internal/machinesetup/items.go#kernelItems

**Issue:** The record says `lym machine setup` reads the Landlock check as refused and exits non-zero where the kernel fails it, and that the report takes state `n/a` into account too.
The diff reads both kernel items `n/a`, and `Result.Complete` counts `n/a` as complete, so the command exits zero (`report.go` `Complete`; `TestReport` row `AKernelBelowTentersLandlockABIReadsNotApplicable`, `wantComplete: true`).
The change description admits this as its own reading under "Design decisions".
It is defensible given the record's "no refusal, warning or extra step", but the record's text says otherwise, so the parent decides.

### [MEDIUM] PATTERN-tent-git-writes still describes the removed landlock leniency

**Location:** pattern/PATTERN-tent-git-writes.md:127

**Issue:** The background says that where tenter reports its landlock layer not enforced, neither start-check refusal applies.
The diff removed that branch from `checkStart` (`enforced := !report.LandlockMissing()` and the git-write filter are gone), and `Check.LandlockMissing` is deleted.
The section's "Held by `TestTentReach`" no longer holds for this bullet, since those rows are replaced by n/a rows.

### [MEDIUM] PATTERN-agent-addressing's rule text still keys tentedness on the raw switch

**Location:** pattern/PATTERN-agent-addressing.md:25

**Issue:** The rule says a sender is tented when its hub has `shuttle.tenting` on.
`creelcli/tenting.go` `HubTenting` now returns `cfg.TentingState() == shuttleengine.TentingOn`, so in state n/a a hub with the switch on no longer makes its senders tented.

### [LOW] The hub view writes the switch from a stale page in state n/a

**Location:** internal/hubview/actions.go#tentingArgs

**Issue:** `tentingArgs` accepts `true` or `false` whatever the state, and only `header.html` hides the buttons in n/a.
A page drawn while the state was on or off, or a hand-made POST, still runs `lym config shuttle --layer default --set tenting=...`.
That writes the Bolt checkout's file, which every machine of the hub reads.
So the change is not harmless, as the change description claims: it flips tenting on a machine that does enforce it.
Reed's verb refuses that write in n/a (`setTentingFromClick`), so the two writers disagree.

### [LOW] docs/hub-view.md omits the n/a display

**Location:** docs/hub-view.md:154

**Issue:** The doc says the tenting switch shows `on` or `off`.
The diff adds a plain `n/a` with no form (`internal/hubview/templates/header.html`), and only `docs/overview.md` mentions it.

### [LOW] PATTERN-strand-broker says the dobby starts creel while the switch is on

**Location:** pattern/PATTERN-strand-broker.md:77

**Issue:** `ensureCreelWhileTenting` in `beamcli/dobbyprime.go` now starts creel's daemon only in tenting state on.

### [LOW] shuttleengine's doc still calls off Linux a switch-on error case

**Location:** internal/shuttleengine/doc.go:201

**Issue:** Off Linux, tenter's `LandlockABI` returns `ErrUnsupported`, so `KernelEnforces` is false and the state is n/a.
`CodeRunConfinement` then returns the zero confinement with no error.
The diff dropped the same phrase at line 120 but left this one.

### [LOW] beamcli's package doc still gates the dobby's tenter upkeep on the switch

**Location:** internal/beamcli/doc.go:326

**Issue:** Lines 326, 329 and 332 say "while the tenting switch is on".
The functions they describe (`hubLogins`, `hubTenterPolicy`, `ensureCreelWhileTenting`) now gate on `TentingState() != TentingOn`, and the diff updated their own comments.

### [LOW] creelengine's package doc still says the switch makes a strand tented

**Location:** internal/creelengine/doc.go:75

**Issue:** Lines 73, 75 and 83 speak of the hub's switch.
The diff redefined `Tenting.HubTenting` as tenting on: the switch on, on a kernel that enforces tenter.

### [LOW] RuleTenting's comment names only the switch off

**Location:** internal/strandbroker/refusal.go:39

**Issue:** `requireTenting` now refuses while tenting is off or n/a, and the diff reworded its message and comment in `decide.go`, but not this comment.

### [LOW] The change description's blast radius is too narrow

**Location:** _lym/landing/summary.md

**Issue:** If the state resolution is wrong, it breaks the dobby's upkeep, creel's tented-sender placement, the strand broker's start rule, reed's bar, the hub view and machine setup, not shuttle alone.
The door, `two-way`, holds: the new tmux options are display-only and pinned by the binary that reads them, and no record format or config meaning changes.

### [NIT] An n/a click is reported as a failed click

**Location:** internal/shuttlecli/tentingset.go#setTentingFromClick

**Issue:** The n/a branch returns an error, so `RunE` logs "a click on the tenting switch failed" at Warn for a designed no-op.
The doc comment says these errors carry the way forward, but the n/a text has none.
It is reachable only from a bar drawn before the state changed.

## Rejected

- lens:code-correctness F1 (the tenting switch draws in a session without `@lym_button_dir`, so a click lands in `$HOME`): the lens could not establish that any reed session lacks the option, which `buttonrow.go` sets per session. The farm field, also server-global, uses the same click shape, so the pattern is an existing one and not a defect this diff adds.
- Handler candidate, host-kernel-dependent tests (`TestOperatorLaunchInTenter`, `TestHubDobbyDeps_PrimeTickEnsuresRelay`, `TestViewHeader_SwitchesWriteTheirSettingsAndHoldTheReexec` branch on `tenting.KernelEnforces()`): rejected. The state gating these cover is pinned host-independently through the `kernel` seam in `TestTentReach`. On the CLI-level branches, a break would neither land wrong code nor lose data, so the rubric's test-economy bullet raises nothing. Each `Loosened-Check:` trailer of d69f5c7ea names the test, the change and the result observed on such a kernel. Each test still asserts the old behaviour where the kernel enforces.

## Focus verdicts

- Paths that start tenter: launch, revival, code run, Go cache pre-creation, restart, operator launch and the dobby's upkeep all gate on state on. `fabricengine.OpenHostGit` and `gatecli`'s `checkoutReachRefusal` still start tenter with no state check. The first runs only for broker git or a host reset, which only a tented caller's shim reaches. The second runs only under a non-zero confinement, which `CodeRunConfinement` returns only in state on. The broker refuses start and relaunch in n/a through `requireTenting`. No defect.
- Readers of the raw switch: `tentingNow`'s value is passed through `state()` at every use. `HubNeeds.Tenting` stays raw by design, since machine setup judges the kernel itself (F1). The doc wording left stale is F7 to F10.
- Writers: Reed's verb refuses in n/a, and the hub view does not (F4). A tented session cannot reach either: `_lym/config` under Bolt is `read_only` in the shipped agent policy, and the hub view is loopback-only. The two writers duplicate the `lym config shuttle --layer default --set` argv. That is acceptable, since one is a cobra verb and the other is the hub view's action table.
- Kernel probe: `sync.OnceValue` asks once per process. `tenter`'s own landlock layer is computed by the same `CheckKernel(LandlockABI())` (`internal/approval/report.go:106`), so they agree.
- Machine setup: see F1. `install.go` never treats n/a as installable.

## Focus departures

- "fit of the added content on status line 3": not checked. Judging the fit needs a drawn bar, which only a tmux-tier run gives, and this review ran none. The format string's width was not measured either.
- "whether tests cover the verb's refusal, no-op and write branches": no test drives `setTentingFromClick` or `hubgeom.SetTenting`. Under the rubric's test economy that is no finding, since a break there neither lands wrong code nor loses data. So nothing was raised.
