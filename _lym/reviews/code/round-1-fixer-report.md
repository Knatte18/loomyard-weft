---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The guard and the doc note are as proposed, but the unresumable run is logged once at Warn, not Debug: its session keeps running against the switch, which the operator needs to see (self-check, fix-proposal lens)."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Took the fix key's own fallback and narrowed docs/overview.md, template.yaml and the summary to the runners that send notices, instead of wiring SetNotifier into the ten NewRunner sites. Runner.SetNotifier (internal/shuttleengine/run.go:99-106) also carries the held-turn-end notices and the dialog notices (dialog.go:49), so a notifier at those sites would turn those notices on for the orch's own runner, lym shuttle run and the rest, which is a change of behaviour beyond the missing-layer notice."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: deferred
    reason: "Building the detection means a change-of-_tenter report out of fabricengine's Bolt Pull and PullThenCommitWritten, plus mail to the orch from every caller (battencli/catchup.go, beamcli/dobbybolt.go, machinecli/cli.go, adoptcli/caller.go, fabricengine/hubpull.go). Fabric learns nothing of tenter under PATTERN-fabric-boundary, so the report would have to be a generic changed-paths result read above fabric, at each caller. That redesigns the pull paths and is not a fix-round change. The parent decides: accept that the next launch's or restart's check start is the stop, which now leaves running sessions alone and is noted in the summary's Limits; or build the detection as its own work."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (`internal/shuttleengine/tenter.go`, `tentingrestart.go`): the resolve-and-check half of `launchWithTenter` moved into `Runner.checkTenterStart`, and `launchWithTenter` calls it.
  `Run.restartOnTentingChange` runs it through `tenterAcceptsRestart` after the idle probe and before `relaunchUnderAccount`.
  A refusal leaves the session running, is logged once per episode (`tentingWatch.refusals`), and is noticed once per episode through the runner's notifier.
  The comparison runs again after `tentingCheckEvery`.
  `Runner.TentingChanged` returns the refusal as its error when the session would move into tenter, so the orch watcher logs it through `w.tenting.failures` and never calls `Resume`.
  `tentingWanted` became `tentingTenter`, which returns the tenter path.
  Tests: a row `ATentingSwitchTurnedOnOverARefusingTenterKeepsTheSessionRunningAndNoticesItOnce` in `TestWait_UsageLimitSwitchRelaunchesInTheRun`, and a row `ASwitchTurnedOnOverARefusingTenterIsTheRefusal` in `TestRunner_TentingChanged`.
- **F2** (`tentingrestart.go`, `shuttleengine/doc.go`): `Run.resumable` returns early when the record holds no `SessionID` or the engine is no `SessionResumer`, logging once per run.
  This happens before the idle probe.
  The doc.go paragraph notes it beside the opened-session sentence.
  Fixed differently: logged at Warn, not Debug (see the frontmatter).
- **F3** (`internal/tenting/tenting.go`): adds `PlaceholderBoltGitCommonDir = "bolt_git_common_dir"`, filled from `dotgit.Read(boltDir).CommonDir` when declared, and failing as the `git_common_dir` branch does.
  Test row: `TestForAgent/SetsTheBoltsGitCommonDir`, whose Bolt checkout holds a `.git` file pointing into a separate common dir.
  The placeholder is named in `shuttleengine/doc.go`, `docs/overview.md` and `template.yaml`.
  The summary's Bolt-git bullet now names `${bolt_git_common_dir}/hooks` and `${bolt_git_common_dir}/config`.
- **F4** (`internal/reedengine/hold.go`, `accountrelaunch.go`): `RelaunchSpec.Warning`, which `RelaunchStrand` stores on the strand before the launch, so `setStrandPaneOptionsLocked` sets or unsets `@lym_warn`.
  `relaunchUnderAccount` passes `launched.Warning`.
  The row `ATentingSwitchTurnedOnResumesTheIdleSessionInsideTenter` now reports a missing layer and asserts `Spec.Warning == "tenter lacks namespaces"`.
- **F5**: fixed differently; `docs/overview.md`, `template.yaml` and the summary now say the parent is told where the launching program sends it notices.
- **F6** (`internal/claudecli/machine.go`, `doc.go`): `operatorLaunchInTenter` returns `(OperatorLaunch, error)` and fails on a `tenting.ForAgent` error, naming its cause and a way forward.
  The parse error carries the approval line itself.
  Its caller returns the error through `output.Err`.
  The warn-and-start path stays for an unreadable switch and for no tenter.
  The doc says a policy lym cannot read or resolve refuses the start.
- **F9** (`tenting.go`): `Check` drops an inherited `TENTER_CONFIG_DIR` from the environment before it sets `c.ConfigDir`.
  Its doc says it runs in the caller's namespaces and environment.
  The nesting behaviour is left as it is and recorded in the comment.
- **F10** (`accountrelaunch.go`): `relaunchUnderAccount`'s doc names the account switch, the refused resume and the tenting switch.
  The log lines read `relaunched the session in its strand` and `the relaunch of the session failed`.
- **F11** (`accountrelaunch.go`): `prepareLaunch`'s error goes to `endFailedRelaunch` unwrapped.
  `completionsignal_enforcement_test.go`'s audited count for `relaunchUnderAccount [Errorf]` drops from 4 to 3 to match the removed site, and its comment is updated to match.

Commits: `e408c9b20` (F1, F2, F3, F4, F5, F9, F10, F11, one group through shared files), `c2fe814ad` (F6), `0d24092da` and `43293ea4e` (self-check).
Gate: `lym gate test` over shuttleengine, tenting, reedengine, claudecli, orchengine and orchcli passes at tier0.
Comment lint and `lym loom validate-description` pass.

### Red-checks

Each was broken in the working tree and run through `lym gate test --tier 0`; every one failed, and each break was restored with `git diff` empty afterwards.
- The refusal row, with the pre-check disabled: Wait ended `died`, reed calls were `[EndStrandProcess RemoveStrand]`, and no tenter notice was sent.
- The Warning assertion, with `Warning: launched.Warning` removed: `RelaunchStrand Warning = ""`.
- The `TentingChanged` refusal row, with the check disabled: it returned `true, <nil>`.
- `TestForAgent/SetsTheBoltsGitCommonDir`, with the new branch disabled: `Values:map[]`.

## Self-check

- fix-code-correctness, LOW: a refusal episode outlived a switch turned back off, so a later refusal was neither logged at Warn nor noticed. Fixed: the episode ends whenever no restart into tenter is wanted.
- fix-code-consistency, LOW: the orch-side `TentingChanged` docs (`orchengine/watcher.go`, `orchcli/session.go`, `orchengine/doc.go`) did not mention the refusal error. Fixed.
- fix-code-consistency, LOW: the summary's opening still said the parent is always told. Fixed.
- fix-code-consistency, LOW: the reed docs (`reedengine/doc.go`, `state.go`) said only the spawner sets the warning. Fixed.
- fix-proposal, MEDIUM: the F6 error named no way forward for a read or git-common-dir failure. Fixed: it now names fixing the cause or turning the switch off.
- fix-proposal, LOW: the duplicate of the correctness lens's refusal-episode finding. Fixed by the same change.
- fix-proposal, LOW: the F2 Debug log hides a session that keeps running against the switch. Fixed: Warn, once per run.
- fix-proposal, LOW: F9's stripped variable can diverge from a pane that inherits one (unverified). Fixed differently: the doc now states the assumption that the pane inherits no `TENTER_CONFIG_DIR`. In a hub, `ConfigDir` is always set, so the check and the pane agree.

## Disputed

None.

## Deferred

- **F7**: see the frontmatter reason; it needs the parent's decision between accepting the check start as the stop and building pull-time detection across the pull callers.

## Rulings

None reached this round.
