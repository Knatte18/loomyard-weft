```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function or branch the diff adds or changes, I traced one concrete input, including the failure paths.

**Cases run**
- `tenting.checkOf`: status 0 with no output gives no layers (correct); status 0 with a `tenter: not enforced: …` line gives those layers (correct); 125 is `ErrRefused` (correct); 126 is `ErrRefused` with "shell exited 126" (correct); a signal kill gives ExitCode -1 and is not a refusal (correct).
- `tenting.Confinement.Check`: a context timeout gives `exitErr` with code -1 and returns a non-refusal error (correct). It runs in the runner process's environment and namespaces, not the pane's (finding 5).
- `tenting.LayerNames`: tenter's terminal reason holds `; once every process …, remove &lt;store&gt; …` inside the parentheses, so the comma there sits at depth 1 and the split is right (correct).
- `tenting.DeclaredPlaceholders`: a missing file gives no placeholders, and tenter then refuses with exit 125 (`configdir.Find`) (correct). `placeholders: null` gives none (correct). Unparsable YAML is an error naming the approve line (correct).
- `tenting.ForAgent`: empty boltDir gives no ConfigDir (correct). Only declared names are set (correct). A `.git` file in a worktree resolves to its CommonDir (correct).
- `Line` and `runArgs`: both sort by name and both use `--set name=value`. The shell form quotes the pair as one word and argv passes it raw (consistent, correct).
- `Config.tentingNow`: a config built in code returns `Tenting`; a layer read failure returns an error (correct).
- `launchWithTenter`: a failed reread keeps the loaded value and warns (correct). Switch on with no tenter leaves the launch unchanged (correct). A `ForAgent` error fails the launch (correct). A refusal returns an error naming approve (correct). Layers not enforced set `Warning` and notify (correct). `Tented` is set only on the wrapped path (correct).
- `prepareLaunch` in `launch()`: a refusal removes runDir and returns (correct).
- `relaunchForReprompt`: a refusal returns an error before the strand is added (correct).
- `Runner.TentingChanged`: `toldErr`, no run record, and a reread error each return an error. Switch on with no tenter means "want false" (consistent with launch).
- `restartOnTentingChange` (Wait): runs whose engine lacks `SessionResumer` and refused restarts are wrong (findings 1 and 2). The pane warning is not updated on a restart (finding 3).
- `orchengine.restartOnTentingChange`: compare error logs once per episode; busy waits; a Resume error ends the watcher. The "dropped" log on `next.Strand == st.Strand` follows `restartOnTurnEnd`'s idiom (correct). The refusal ordering problem is the same as in Wait (finding 2).
- `operatorLaunchInTenter`: a `ForAgent` error starts the session unconfined (finding 4). The ConfigDir env is set on tenter's own process (correct).
- `reedengine.setStrandPaneOptionsLocked`: empty warning unsets, otherwise sets (correct).
- `relaunchUnderAccount`: a refusal from `prepareLaunch` hits `endFailedRelaunch` (finding 2). The error is now double-prefixed (finding 6).

**Findings**

1. **BLOCKING, design.** `internal/shuttleengine/tentingrestart.go` `restartOnTentingChange` with `accountrelaunch.go` `relaunchUnderAccount`/`relaunchSpec`. A switch change kills every run whose engine cannot resume, and every run with no recorded SessionID, then ends it as died.
   - `relaunchUnderAccount` calls `stopForRelaunch` (ending the session) before `relaunchSpec`.
   - For `relaunchTenting`, `relaunchSpec` fails on an empty `SessionID` ("the run records no session to resume").
   - It then calls `checkResume`, which errors for an engine without `SessionResumer` (`crashresume.go` `checkResume`). Only `internal/shuttleengine/claudeengine/resume.go` implements `CheckResume`, so codex runs fall here.
   - Both paths reach `endFailedRelaunch`, which finalizes the run `OutcomeDied`.
   - Unlike the account switch, which only reaches engines that are `AccountSwitcher`s, `restartOnTentingChange` has no capability guard.

2. **BLOCKING, design.** Same functions, plus `internal/orchcli/start.go` `relaunchStrand`. The running session is stopped before tenter's check start runs.
   - `prepareLaunch` (where `Check` runs) comes after `stopForRelaunch`.
   - The normal first case is turning the switch on with a `_tenter/` not yet approved. Each idle run's session is then killed, `endFailedRelaunch` ends the run as died, and the Wait path returns a nil error.
   - The `tenter approve` way forward survives only in a Warn log line.
   - The orch's restart withdraws and relaunches its strand the same way, so a refusal ends the watcher.
   - The record asks that lym report a refusal "as a stop that waits for the operator". Here, running work is destroyed instead.
   - Fix: run the check (or `ForAgent` plus `Check`) before stopping the session, and leave the session running while it refuses.

3. **MEDIUM, design.** `internal/reedengine/hold.go:16-20` (`RelaunchSpec`) and `:108-113` (`RelaunchStrand`), with `accountrelaunch.go` building `reedSpec`. A relaunch never updates the strand's `Warning`.
   - `RelaunchSpec` carries only Cmd, ResumeCmd and SessionID.
   - `launchStrandLocked` reapplies the stored strand's options, so the old `@lym_warn` is reapplied.
   - A tenting restart into tenter on a machine missing layers shows no button warning, even though the notifier fired.
   - A restart out of tenter keeps a stale "⚠tenter lacks …".
   - The same applies to account-switch relaunches.

4. **MEDIUM, design.** `internal/claudecli/machine.go:341-345` `operatorLaunchInTenter`. A `ForAgent` error starts the operator's session unconfined, with only a warning.
   - Triggers: an unparsable `_tenter/grants.yaml`, or a declared `git_common_dir` that cannot be read.
   - The runner refuses the same case (`tenter.go` `launchWithTenter` returns an error).
   - The record allows starting unconfined only for "no tenter found". This fails open on a policy error.

5. **MEDIUM, design.** `internal/tenting/tenting.go` `Confinement.Check`. The check start does not reproduce the session start it predicts.
   - It runs from the runner's own process: `cmd.Env = os.Environ()`, plus the runner's namespaces and any confinement the runner itself sits in. The session runs from the tmux pane.
   - With an empty `ConfigDir`, a `TENTER_CONFIG_DIR` inherited in `os.Environ()` steers the check to a directory the pane does not use.
   - A runner started inside a confined agent's process tree makes a nested tenter start. Its layer report can differ from the pane's, and a missing layer then reads as a refusal ("layer enforced at the approval and missing now", tenter `cli/doc.go`).
   - Unverified: I did not confirm that the outer seccomp filter blocks nested `CLONE_NEWUSER`. tenter's probe uses that flag (`internal/approval/probe_linux.go:25`).

6. **NIT, consistency.** `internal/shuttleengine/accountrelaunch.go` relaunch error. `prepareLaunch` now adds "shuttle: prepare run:", and the caller still wraps with "prepare the relaunched session:", so the message carries both prefixes.

**Tool calls**
- Bash: `reedengine/hold.go` `RelaunchStrand`, `orchengine/restart.go` `restartOnTurnEnd`, and `orchcli` `relaunchOrch`. My context lacked the relaunch bodies, needed to check Warning propagation and the restart idiom.
- Bash: grep for `CheckResume` implementers and tenter's namespace and nesting code. Needed to know which engines can resume and how tenter behaves nested.

I created no throwaway repositories.
