---
verdict: APPROVED
findings:
  - id: F1
    carries: F7
    severity: MEDIUM
    class: scope
    location: internal/shuttleengine/tenter.go#launchWithTenter
    summary: The record's rule that a Bolt pull bringing in a change to _tenter/ is detected and lym stops cleanly with the approval as the way forward is still not built; a pulled change surfaces only at the next launch's or restart's check start, and running sessions keep the old config
    fix: "Defer to the run's parent, who picks one of two choices. First, accept that the next launch's or restart's check start in Runner.checkTenterStart (internal/shuttleengine/tenter.go) is the stop for a pulled change, as _lym/landing/summary.md's Limits section already states; then the record needs a ruling that says so and the code stays as it is. Second, build the detection as its own work: a generic changed-paths result from fabricengine's Bolt pull paths (Pull and PullThenCommitWritten), read above fabric by each caller (battencli/catchup.go, beamcli/dobbybolt.go, machinecli/cli.go, adoptcli/caller.go, fabricengine/hubpull.go), which mails the orch the approve line from tenting.Confinement.ApproveLine when lymdirs.TenterConfigDirName changed. Unverified: the exact caller list, taken from the round-1 fixer report and not re-read this round."
  - id: F2
    carries: F8
    severity: MEDIUM
    class: decision
    location: internal/areaengine/grantsfile.go
    summary: The record's line that what is the same for the hub moves from the local grants file into _tenter/ has no change, since the area still builds its rules from the machine-local area-<hub key>.grants.yaml; the record's ruling arbiter-r1-9cd3e7 accepts this, but no added entry records it
    fix: "Defer to the run's parent, who picks one of two choices. First, accept that the move is the operator's hand edit of _tenter/ and that the closed area keeps its own grants file, as the record's ruling arbiter-r1-9cd3e7 already states; then the parent records that as an added entry and internal/areaengine stays unchanged. Second, build the closed area reading the hub-wide part of its grants from _tenter/ in Bolt, which widens this run into internal/areaengine."
prior:
  - id: F1
    status: resolved
    answer: Run.restartOnTentingChange now calls tenterAcceptsRestart, which runs Runner.checkTenterStart before relaunchUnderAccount stops anything; a refusal leaves the session running, is logged and noticed once per episode with the approve line, and the row ATentingSwitchTurnedOnOverARefusingTenterKeepsTheSessionRunningAndNoticesItOnce pins it. Runner.TentingChanged runs the same check and returns the refusal, so orchengine's restartOnTentingChange logs it and never calls Resume, which is what removes the orch's strand in orchcli relaunchStrand.
  - id: F2
    status: resolved
    answer: Run.resumable returns false for an empty SessionID or an engine without SessionResumer, before the idle probe and any stop, and logs it once; the Warn level the fixer chose is a sound reason.
  - id: F3
    status: resolved
    answer: PlaceholderBoltGitCommonDir is set from dotgit.Read(boltDir).CommonDir when declared, TestForAgent's SetsTheBoltsGitCommonDir row covers a .git file pointing at a separate common dir, and doc.go, overview.md, template.yaml and the summary name the route.
  - id: F4
    status: resolved
    answer: RelaunchSpec carries Warning, RelaunchStrand stores it before launchStrandLocked, which calls setStrandPaneOptionsLocked to set or unset @lym_warn, and relaunchUnderAccount passes launched.Warning.
  - id: F5
    status: resolved
    answer: The fix key's own fallback was taken; overview.md, template.yaml and the summary now say the parent is told where the launching program sends it notices, which matches the runners that call SetNotifier.
  - id: F6
    status: resolved
    answer: operatorLaunchInTenter returns an error on a tenting.ForAgent failure and its caller returns it; only an unreadable switch and a missing tenter still start unconfined, and claudecli/doc.go says so.
  - id: F7
    status: open
    answer: Deferred by the fixer to the parent; no added entry or ruling settles it, so it is carried as F1.
  - id: F8
    status: open
    answer: The record's ruling arbiter-r1-9cd3e7 accepts the gap, but no added entry quotes a title that settles this held finding, so it is carried as F2.
  - id: F9
    status: resolved
    answer: Confinement.Check drops any inherited TENTER_CONFIG_DIR from the child environment and its doc comment states that it runs in the caller's namespaces and environment.
  - id: F10
    status: resolved
    answer: relaunchUnderAccount's doc comment names the tenting restart, and its log line and endFailedRelaunch's no longer name the switched account.
  - id: F11
    status: resolved
    answer: relaunchUnderAccount passes prepareLaunch's error to endFailedRelaunch unwrapped.
---

### [MEDIUM] A pulled change to _tenter/ is caught only at the next launch

**Location:** internal/shuttleengine/tenter.go#launchWithTenter

**Issue:** Carried from round 1's F7, which the fixer deferred to the parent.
The amended entry asks that a Bolt pull bringing in a change to `_tenter/` be detected and that lym stop cleanly with the approval as the way forward.
The diff detects the change only when a later launch or restart runs tenter's check start; nothing at the pull looks at `_tenter/`, and sessions already running keep the config they started with.
No ruling or added entry accepts this, so the parent's choice is still owed.

### [MEDIUM] The closed area still reads its machine-local grants file

**Location:** internal/areaengine/grantsfile.go

**Issue:** Carried from round 1's F8, which the parent holds.
The amended entry moves what is the same for the hub from the local grants file into `_tenter/`, and the area still builds its rules from `area-<hub key>.grants.yaml`.
The record's ruling arbiter-r1-9cd3e7 accepts this, but the held finding resolves only through an added entry, which the record does not hold.

## Focus directive verdicts

- Refusal before stop: settled, not a defect.
  `Run.restartOnTentingChange` probes idleness, then `tenterAcceptsRestart` runs `Runner.checkTenterStart` before `relaunchUnderAccount` calls `stopForRelaunch`.
  A refusal returns with nothing stopped; the refusal is logged once per episode and noticed once through the runner's notifier, with `Confinement.ApproveLine()` in the error text.
  On the orch side, `Runner.TentingChanged` runs the same check and returns the refusal as its error, so `orchengine`'s `restartOnTentingChange` logs it and never reaches `OrchRestart.Resume`, the path that calls `relaunchStrand` and `RemoveStrand`.
  A second check still runs inside the relaunch after the stop, so a policy that changes in the seconds between the two checks would end the run as died; that window is narrow and does not reach BLOCKING.
- Unresumable runs: settled, not a defect.
  `want == tented` short-circuits first, then `run.resumable` returns false for an empty `SessionID` or an engine without `SessionResumer`, before the idle probe and before any stop.
- Bolt's git common dir: settled.
  `ForAgent` fills `bolt_git_common_dir` from `dotgit.Read(boltDir).CommonDir` only when the policy declares it, so `${bolt_git_common_dir}/hooks` and `/config` can be named read-only in `_tenter/`.
  `docs/overview.md`, the shuttleengine `doc.go`, `template.yaml` and the summary describe this placeholder route, which matches the code.
- `@lym_warn` on relaunch: settled, not a defect.
  `RelaunchStrand` sets `strand.Warning` from the spec before `launchStrandLocked`, which calls `setStrandPaneOptionsLocked` to set or unset the option; `relaunchUnderAccount` passes `launched.Warning`.
- Operator launch: settled, not a defect.
  A `ForAgent` failure now refuses the start, naming the way forward; only an unreadable switch and a missing tenter start unconfined.
  `TENTER_CONFIG_DIR` reaches tenter through `launch.Env`, which `startOperatorSession` applies to the child's environment.

## Rejected

- The orch's refused restart into tenter reaches only the log, through `w.tenting.failures`, and nothing tells the operator or the orch session. This is below BLOCKING, so this incremental round does not raise it.
- Sessions from `Runner.Open` are never compared with the switch, as the summary's Limits section states. This is below BLOCKING, and the hunk is not one this round's fixes changed.
- None of the shipped docs tells the operator that the policy must mark `${bolt_git_common_dir}/hooks` and `/config` read-only; only the change description says so. This is below BLOCKING, so it is not raised.
- No build defect: `go build` of every changed package compiles cleanly.
