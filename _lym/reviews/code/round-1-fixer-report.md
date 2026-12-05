---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The review proposed a row in TestReedGeometry, which calls the unexported reedGeometry and never reaches the boot, and rested on an unverified fixture. The test is a new Linux-only file, internal/hubgeom/areaboot_linux_test.go, that redirects the user config directory and calls areaBoot, so no skip is needed off Linux."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed wait for an empty run-process directory cannot end: the _bolt owner directory stays on disk a full minute after the background push, which falsifies the review's unverified claim. The test now asserts no record of the Slack relay's role under any owner directory, read from the record files."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F15
    disposition: fixed
---

## Changes

Commits are one per finding or group, in this order.

- F1: `internal/areaengine` joins `configStrictnessDegradingSet` (`cmd/lym/configstrictness_test.go`) and the degrading list in `pattern/PATTERN-config-layers.md`.
  `TestConfigStrictness_PinnedCallSiteSets` passes.
- F3, F4:
  - The `t.Skip` calls are gone.
    `internal/areaengine/inside_test.go` skips a row off Linux with `continue` before `t.Run`, and `internal/hubregistry/area_test.go` wraps `AreaFileWithTheSwitchOnIsOn` in `if runtime.GOOS == "linux"`.
  - `Proc.IsAreaHub` answers `true, nil` when `AreaOn` fails, with the doc comment saying so.
  - A new row, `IsAreaHub_AreaFileAndUnreadableSwitchCountsAsOn`, covers it.
  - A later commit keys the off-Linux skip on `tt.withFile`, which a fork pointed out covers the `AreaFileAndSwitchOff` row too.
    Twin docs of the rule (`hubregistry.Records.IsAreaHub`, `areacli.FindAreaHub`, the `areacli` package doc) now say an unreadable switch counts as on.
- F12: `Enabled`'s error names the board config file and a way forward.
- F5, F13:
  - `RefuseSpawnOutsideArea` refuses a dobby or creel daemon spawn on Linux when the switch is on with no area file, naming `lym area init`.
  - `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` (`internal/hubgeom/areaboot_linux_test.go`) covers the boot refusal and the spawn refusal.
- F6: `ASupervisedRelayOfNoSupervisorIsRefused` asserts no run-process record of the Slack relay's role, read from the record files by the helper `slackRelayRecordFiles`.
  The helper skips a file that ends or is half written between the glob and the read.
  `recordNames` is gone.
  The commit carries a `Loosened-Check` trailer, since the old check compared the directory's entries before and after.
- F9: the `hubregistry` package doc names the switch in the entry rule and says an area hub's switch is read.
- F10, F11: `_lym/landing/summary.md` says one-way door, blast radius hub, and the switch's reads by the guard, the verbs, the registry and every server boot.
  After the self-check it also names the spawn refusal, the unreadable-switch rule and the new tests.
  `lym loom validate-description` passes.
  The `_lym` file is not part of a commit of this repository.
- F15: the `creelcli` test comment names the switch beside the area file.
  The gate's gofmt guard then failed on the comment's second line, which lacked its indent; a follow-up commit indents it, and `lym loom fmt` reports no change.

Red-checks, each run through `lym gate test`:

- `IsAreaHub_AreaFileAndUnreadableSwitchCountsAsOn` (tier 0): with `IsAreaHub` back to `return on, err`, it failed with `= false, area: read area.enabled ...; want true, nil`.
- `TestSwitchOnWithoutAreaFileRefusesBootAndSpawn` (tier 0): with the spawn refusal broken it failed at `RefuseSpawnOutsideArea(...) = <nil>`; with `areaBoot` answering `nil, nil` it failed at `areaBoot(...) = false, <nil>; want a refusing boot`.
- `TestAreaCLI/ASupervisedRelayOfNoSupervisorIsRefused` (tier 1): with the refusal branch of `slackcli`'s relay registering a Slack relay record, it failed with `the refused relay left the run-process records [...json]; want none`.

Every break was restored, and the tests passed again.
The record helper's later change (skip a record that ends between glob and read) was not red-checked again, since it only widens what the helper skips.
The `withFile` skip condition runs only on Linux here, so its off-Linux effect is unchecked.

## Self-check

- fix-code-correctness, MEDIUM: `slackRelayRecordFiles` fails on a record that ends or is half written between glob and read — fixed, the helper skips such a file.
- fix-consistency, LOW: the area-hub rule's twin docs omit the fail-closed rule — fixed, three docs updated.
- fix-consistency, LOW: the summary omits the spawn refusal, the unreadable-switch rule and the new tests — fixed.
- fix-proposal, LOW: F3's skip condition is too narrow off Linux — fixed, keyed on `tt.withFile`.
- fix-proposal, LOW: F12's way forward misleads off Linux — disputed, premise false: off Linux the error never reaches an operator, since `areacli.GuardPath` returns nil first (`internal/areacli/guard.go:93`) and `areaBoot` returns before reading the switch (`internal/hubgeom/areaboot.go:32`).
- fix-proposal, LOW: F11's summary sentence is stale after F13 — fixed, the summary names the spawn refusal.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

- Self-check finding from fix-proposal, F12's way forward off Linux: ground `premise false`.
  The wrapped `ErrUnsupported` text is built only on a path that never runs off Linux, since `GuardPath` returns nil first (`internal/areacli/guard.go:93`) and `areaBoot` returns before `Enabled` (`internal/hubgeom/areaboot.go:32`).
  The review's own F12 stays fixed.

## Deferred

None.

## Rulings

None reached this round.
The `decision`-class findings F2, F7, F8 and F14 stay with the parent.
