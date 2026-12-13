---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/autonomycells.go:153
    summary: "A leftover beam.autonomy_cells override for the removed deploy row, such as deploy@full, now names no cell, so CheckAutonomyCells refuses every beam config write in that layer and the load lists it as a refused override; no drop ships for it, unlike the removedModules drop for area run settings"
    fix: "In internal/dobbyengine/autonomycells.go add an unexported set of removed settlement-table rows, removedAutonomyRows = map[stopclass.Action]bool{\"deploy\": true}, with a doc comment saying a build dropped these rows and a leftover override of one is ignored. In the read loop that calls checkAutonomyCell (around line 110) and in CheckAutonomyCells' loop (around line 229), split each entry name with strings.Cut(name, stopclass.CellSeparator) and skip, with no refusal and no RefusedOverride, a name whose action part is in the set. Add one row to the existing beam.autonomy_cells test that stores deploy@full: operator and asserts that a write of another beam key succeeds and that no override or refusal is recorded for it. Unverified: the name of the test file that holds CheckAutonomyCells' rows; find it with grep for CheckAutonomyCells under internal/dobbyengine."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/shuttleengines/hostinstalls.go:12
    summary: "Code that existed only for the area survives with no production user, against the Goal's rule that such paths go: HostInstalls and the HostInstall type and functions, standalonestate.UserStateHome, runproc.EndListed and DecodeRecord, configengine.Dirs.OpenLayer with envsource.BuildThrough, lymcwd.NamedWorktreeThrough, and creelfake's Startable and SetUnstartable"
    fix: "Delete each of these, with its tests and doc lines: (1) internal/shuttleengines/hostinstalls.go, internal/shuttleengine/hostinstall.go, internal/shuttleengine/claudeengine/hostinstall.go and internal/shuttleengine/codexengine/hostinstall.go, whose only caller at the base was internal/areacli/geometry.go; (2) standalonestate.UserStateHome at internal/standalonestate/standalonestate.go:164 and its row in standalonestate_test.go, plus the doc.go line that names it; (3) runproc.EndListed (internal/runproc/end.go:89) and DecodeRecord (internal/runproc/record.go:158), their use in internal/runproc/end_test.go, the EndListed lines in internal/runproc/doc.go (33, 59, 65) and in pattern/PATTERN-child-processes.md (34, 37, 45, 52, 61); (4) configengine.Dirs.OpenLayer (internal/configengine/layers.go:32-46, the branches at layers.go:677 and config.go:409-412, the doc.go line 32) and the envkit nil-legal entry \"ConfigDirs.OpenLayer\" at internal/testkit/envkit/envkit.go:127, then inline envsource.BuildThrough into Build at internal/envsource/envsource.go:30-37; (5) lymcwd.NamedWorktreeThrough, inlined into NamedWorktree at internal/lymcwd/lymcwd.go:102-109 with os.ReadFile; (6) Hubs.Startable, Hubs.SetUnstartable and the unstartable field at internal/testkit/creelfake/hubs.go:34 and 179-190. Each had its only non-test caller in the deleted area code or the removed slackcli area reads. Unverified: whether a test outside these packages calls NamedWorktreeThrough or BuildThrough; a grep of *_test.go found none."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/creelengine/doc.go:42
    summary: "The rewritten Peers doc says a peer whose process cannot be read is served deliver and confirm alone, but that refusal came from the removed OtherArea check; now only the pidfd poll refuses, and the doc says that poll is skipped on a kernel with no pidfd"
    fix: "Reword internal/creelengine/doc.go:42 to the guarantee resolve keeps: a peer whose pidfd poll shows it gone, or that cannot be told alive, before the daemon read it is served deliver and confirm alone, and on a kernel that hands out no pidfd no such check is made. Keep the next line about holding the peer by its SO_PEERPIDFD as it is."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/orchcli/doc.go:82
    summary: "The doc of the relaunch prompt now names only the beam's stop button, while the stencil it describes also tells the operator that the stop button on the prime's status bar ends the whole hub"
    fix: "In internal/orchcli/doc.go:82 end the sentence with both halves the stencil contracts/stencils/orch/orch-template-exit-relaunch.md renders: that the beam's stop button, `lym beam stop <slug>`, ends a beam, and that the stop button on the prime's status bar ends the whole hub."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:53
    summary: "The change description's blast radius `cli` names less than the diff can break: it changes the creel daemon and its peer handling, the Slack relay start and geometry, reed's session boot, the memory caps in proc, the hub registry and config run-settings handling"
    fix: "In the `## Merge danger` section of _lym/landing/summary.md replace the `**Blast radius:** cli` line with `**Blast radius:** hub`, one word alone."
---

### [MEDIUM] A leftover deploy cell override blocks beam config writes

**Location:** internal/dobbyengine/autonomycells.go:153

**Issue:** At the base, the deploy row of the settlement table took overrides: the `stopclass_test` row was `openCells`, and the `full` cell was the orch's. A hub or beam may therefore hold `beam.autonomy_cells.deploy@<level>`.
The diff removes the row, so `stopclass.ParseCell` no longer parses `deploy@...` (`internal/stopclass/cells.go:28-40`). `checkAutonomyCell` then marks the entry invalid: it "names no cell".
On a load, the read loop (around line 110) records it as a refused override and goes on.
`CheckAutonomyCells`, the beam module's `CheckResult` in `configreg`, refuses every config write while such an entry stays in any layer.
The lens wrote that the config "fails to load". That overstates it: the load goes on, and it is the write check that refuses.
The decision record handled leftover `area` run settings through `removedModules`, but no drop ships for this leftover. Focus item 7 asks about exactly this kind of existing state.

### [MEDIUM] Code that existed only for the area survives without a user

**Location:** internal/shuttleengines/hostinstalls.go:12

**Issue:** The Goal's scope says that code paths existing only for a process inside an area go with it, and the Done-when line says no Go package names the area as something lym has.
Several helpers that the area commits added, or that only the area called, remain with no production caller.
- The base callers of `shuttleengines.HostInstalls`, `standalonestate.UserStateHome`, `runproc.EndListed` and `runproc.DecodeRecord` were only in the deleted `internal/areacli`.
- The only setters of `configengine.Dirs.OpenLayer` were the deleted `areaengine/config.go` and the removed `slackcli` area branch. `OpenLayer` drives `envsource.BuildThrough`.
- The only non-default reader of `lymcwd.NamedWorktreeThrough` was that removed `slackcli` branch.
- `creelfake.Hubs.Startable` and `SetUnstartable` serve an interface method the diff removed.

The `PATTERN-test-only-code` guard will also report the unreachable ones. The seams that stay reachable through their nil default, such as `OpenLayer`, are leftovers that no gate reports.

### [LOW] The creel Peers doc claims a refusal the code no longer makes

**Location:** internal/creelengine/doc.go:42

**Issue:** At the base, the production daemon always set `Options.OtherArea`. Its error on an unreadable `/proc` entry refused every verb but deliver and confirm, as the deleted test `APeerWhoseProcessCannotBeReadIsRefused` pinned.
With that check removed, only the pidfd poll in `resolve` refuses (`internal/creelengine/server.go:362-365`), and the doc says the poll is skipped on a kernel with no pidfd.
The doc line still claims the old guarantee.

### [LOW] The orchcli doc drops half of what the relaunch prompt says

**Location:** internal/orchcli/doc.go:82

**Issue:** The stencil now says the stop button on the prime's status bar ends the whole hub.
The doc that describes the prompt dropped the `lym area stop` clause without naming its replacement.

### [LOW] The blast radius understates what the diff can break

**Location:** _lym/landing/summary.md:53

**Issue:** The diff's behaviour changes go well past the CLI. They reach the creel daemon (peer refusal, geometry, spawn), the Slack relay's start and geometry, reed's session boot and shell pins, `proc`'s memory caps, `hubregistry` and `configreg`'s run-settings drop.
A wrong change there breaks a hub's daemons and sessions, not only a verb.

## Rejected

- The door is called `two-way` although the diff stops reading `area.enabled`. A revert restores every module, key and branch. The diff applies no reinterpretation, deletes no data and pushes nothing outward, so the call is right.
- I checked whether removing the area files and the area registry breaks existing state. A leftover `area.yaml` in Bolt and a per-machine `area-<key>.yaml` are read by no loader. A leftover `area-hubs.json` in the hub directory is read by no code. The leftover `area` run settings are dropped by `removedModules`, which `TestPrepareRunSettings` pins. None of these is a finding.
- I checked commits 92cefb2f4 and 2deba5a46 against focus item 6. They restore the reed pre-run skip to `"reed"`, the base value of `areacli.HostAttachCommand`. They drop the `Land.RecordAreaDeploy` seam entry and reformat one line. They loosen no check.
- I checked the research preambles from commit 84a4a936d against focus item 8. They match the record's ruling that research reports stay as dated records: only the preambles and index entries changed. `landlock-cost-2026-12` and `area-outside-needs-survey` are now `declined`. What the preambles now say about the removal is true.
