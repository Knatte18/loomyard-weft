---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shuttleengine/tenter_test.go#paneLabel
    summary: The pane and code-run label tests take their expected hub from filepath.Base(filepath.Dir(bolt)), the code's own formula, on temp dirs with no -LYMHUB suffix, so no test pins the suffix strip the dobby's own-hub match rests on
    fix: "In internal/shuttleengine/tenter_test.go, stop deriving the expected label from the code's formula. Place each fixture's Bolt checkout under a hub directory with the suffix, such as filepath.Join(t.TempDir(), \"h-LYMHUB\", \"_bolt\"), wherever bolt and gitCheckBolt are built for TestRunner_StartsSessionsInTenter, TestRevivalLine and TestTentAccount. Then make paneLabel and the code-run label in TestTentAccount write the literal hub, as in `--label 'h/'\"${LYM_STRAND_NAME}\" ` and `--label 'h/<worktree base>' `. Unverified: that the helpers boltDeclaringRecords and boltWithPolicy, and each fixture that writes a policy under bolt, accept a Bolt checkout nested two levels below t.TempDir(); I did not read them. Unverified: that the tests fail once StartLabel stops trimming fabriclayout.HubSuffix."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger section calls the door two-way, but the diff changes the shape of the pane lines reed stores in its state as resumeCmd, and an older lym cannot unwrap a stored line that carries --label
    fix: "In _lym/landing/summary.md's ## Merge danger section, set the line to `**Door:** one-way`. Under it, state in prose that a strand launched by this lym stores a resume line carrying `--label` in reed's state (internal/reedengine/state.go, key resumeCmd). An older lym's tenting.Unwrap does not read past that flag. Its revival therefore wraps the whole stored line in a second tenter start, whose inner `lym tenter run --label` an older tenter refuses. So after a rollback, such a strand is not revived until it is relaunched. Keep the Blast radius line as one word."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/startlabel.go#labelWords
    summary: The pane form of the label, '<hub>/'"${LYM_STRAND_NAME}", is never cut, so a hub name plus strand name over tenter's 256-byte limit makes tenter refuse every session start and revival
    fix: "In labelWords, bound the pane form: when len(hub)+len(startLabelSeparator) plus the longest strand name the pane can hold would pass maxStartLabelBytes, write the plain Label (`--label <sh.Quote(c.Label)>`, as the non-PaneStrand branch does) in place of the shell-expanded form. Then state that bound in the PaneStrand doc comment in tenting.go. Unverified: whether internal/agentname sets a maximum strand-name length to use as that longest name; I did not find one. If it sets none, use the condition len(hub)+len(startLabelSeparator) > maxStartLabelBytes/2 and say so in the comment."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/startlabel.go#StartLabel
    summary: StartLabel drops control characters, and maps invalid UTF-8, in the hub name, while the dobby's HubName keeps the raw directory name, so for such a hub directory foreign drops the hub's own alerts
    fix: "Export from internal/tenting a function that answers the hub name a start label carries for a hub directory name: trim fabriclayout.HubSuffix, drop control characters and make it valid UTF-8, exactly as StartLabel does now. Have StartLabel use it for its hub part. In internal/dobbyengine/tenterbudget.go, have budgetSource.foreign compare the label's hub against that function applied to s.hub, so both sides form the name the same way."
  - id: F5
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/dobbyengine/tenterbudget.go#foreign
    summary: "Goal step 3 says a prime dobby alerts only on its own hub's starts, but an event with no label is still alerted on by every hub's prime with the old 'may be another hub's' wording, a choice that only the change description records"
    fix: "Leave the code in place and defer to the run's parent. The parent rules on one of two choices: accept that unlabelled starts, such as an older lym's, are still alerted on by every hub; or drop unlabelled budget events in foreign, which would hide a spent budget of any start that set no label."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1177
    summary: The overview still says the prime's dobby sends each budget event of tenter's proxy to the orch, while it now passes over events whose start's label names another hub
    fix: "In docs/overview.md at line 1177, reword the sentence so it says the prime's dobby sends each budget event of its own hub's starts, and of starts with no label, to the orch and, with the orch's slack button on, to Slack."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/seam_enforcement_test.go:52
    summary: "The Loosened-Check trailer on commit f532eec7 gives the test's own report of the import as its cause, which is no measurement or reason for widening the import allowlist"
    fix: "Make a new commit, without amending, whose message carries a Loosened-Check trailer naming TestToldGeometryInvariant_AllowlistOnly and internal/tenting, with the reason the repository shows: internal/shuttleengine, already on the allowlist, imports internal/tenting, so dobbyengine already linked the package, and tenterbudget.go uses only ParseStartLabel from it and derives no path."
---

### [MEDIUM] Label tests take the expected hub from the code's own formula

**Location:** `internal/shuttleengine/tenter_test.go#paneLabel`, and the code-run label in `TestTentAccount`.

**Issue:** `paneLabel` builds the expected hub as `filepath.Base(filepath.Dir(bolt))`, and the code-run row builds it the same way. That is the formula `tenting.StartLabel` applies, before it trims `fabriclayout.HubSuffix`. The fixtures' Bolt checkouts are `t.TempDir()` directories, whose parents carry no `-LYMHUB` suffix, so the trim never runs under test. The dobby tests write labels as literals, so they never reach `StartLabel` either. The test-economy rule forbids taking an expected value from the same formula. The trim is also the one step that makes a label's hub equal the dobby's `HubName` (`internal/hubgeom/dobbygeom.go:62`): if it broke, every prime would pass over all of its own hub's alerts, and no test would fail.

### [MEDIUM] Merge danger calls a two-way door over a changed stored line

**Location:** `_lym/landing/summary.md`, `## Merge danger`.

**Issue:** reed keeps each strand's resume line in its state (`internal/reedengine/state.go:28`, `resumeCmd`), and revival reads it back through `tenting.Unwrap` (`internal/shuttleengine/tenter.go:611`). The diff writes `--label` into that line. An older lym's `cutTenterStart` expects ` -- ` right after the `--set` words, so it returns the line unchanged and reports no wrap. Its `reviveLine` then wraps the whole tenter line in a new start, and the inner `lym tenter run --label`, under the older tenter, refuses the unknown flag. That changes a record format another binary reads, which the rubric does not allow behind a two-way call.

### [LOW] The pane label is not bounded by tenter's byte limit

**Location:** `internal/tenting/startlabel.go#labelWords`.

**Issue:** `StartLabel` cuts its label to 256 bytes, but the pane form swaps the run for `"${LYM_STRAND_NAME}"`, which the shell expands uncut. tenter v0.17.0's `checkStartLabel` refuses a label over 256 bytes, so a hub name long enough, plus the strand name, refuses every session start and revival of that hub. A plain code run under the same hub stays within the limit.

### [LOW] The label's hub and the dobby's hub name are formed differently

**Location:** `internal/tenting/startlabel.go#StartLabel`, against `internal/hubgeom/dobbygeom.go:62`.

**Issue:** `StartLabel` maps the whole label through a control-character filter and `strings.ToValidUTF8`. `HubName` only trims the suffix. For a hub directory whose name holds a control character or invalid UTF-8, `foreign` sees a label hub unequal to `s.hub` and drops the hub's own alerts. Every other directory name yields the same name on both sides, because both trim `fabriclayout.HubSuffix` from the base name of the same `HubPath` (`fabriclayout.BoltDir` joins `_bolt` to it, and `StartLabel` takes its parent).

### [LOW] Unlabelled starts are still alerted on by every hub

**Location:** `internal/dobbyengine/tenterbudget.go#foreign`.

**Issue:** `foreign` returns `labelled && hub != s.hub`, so an event with no label reaches every hub's orch. The goal's step 3 asks that a prime alert only on its own hub's starts. Dropping these events would hide spent budgets of starts that set no label. The change description's design decisions give that reason, but no ruling or added entry in the record settles the gap, so it is the parent's to rule.

### [LOW] docs/overview.md still describes every budget event as sent

**Location:** `docs/overview.md:1177`.

**Issue:** The line reads that the prime's dobby "also sends each budget event of tenter's proxy to the orch". After this diff it passes over events whose label names another hub, as `docs/tenter-network.md` and the `dobbyengine` package doc now say.

### [LOW] The allowlist trailer names no reason

**Location:** `internal/dobbyengine/seam_enforcement_test.go:52`, commit `f532eec7`.

**Issue:** The trailer reads that the test reported `tenterbudget.go` importing `internal/tenting`. That is how the widening was found, not why it is sound. The reason sits in the repository: the allowlist already holds `internal/shuttleengine`, which imports `internal/tenting`, so the new entry adds no path to geometry resolution.

## Rejected

- PowerShell splitting the pane label `'hub/'"$env:LYM_STRAND_NAME"` into two arguments: tenting runs only on Linux, where `shell.ForGOOS` answers the POSIX shell, so no tented pane line is rendered for pwsh.

## Notes on the focus

- Hub identity: both sides trim the suffix from the base name of the same `HubPath`, so they match in every layout but the control-character case in F4. Two hub directories with the same base name under different parents yield the same name and still alert each other. The diff does not cause this, and the goal's `<hub>` form allows it, so I raised no finding.
- Coverage: launch (`checkTenterStart`), revival (`reviveLine`), code runs (`CodeRunConfinement` and the gate, through `AgentConfinement`) and the operator's `lym claude run` are labelled. Host git children (`tenting.ForHostGit`) are not, which the goal does not ask for.
- An unset or empty strand name gives the label `<hub>/`. tenter accepts it, since it is not empty, and the alert then names the hub with no run.
- `Unwrap` reads both the plain and the pane forms, including quoted hub names. Its one caller is `reviveLine`. The tests outside the diff check the line only by prefix or substring.
- The remaining `v0.16.0` mentions are historical figures and research outcomes.
