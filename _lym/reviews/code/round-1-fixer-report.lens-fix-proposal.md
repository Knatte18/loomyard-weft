```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens. I challenged each proposal the fixer carried out as written (F1, F2, F3, F4, F6, F9, F10, F11), looking for a concrete case where it is wrong.

1. **MEDIUM — F6, `internal/claudecli/machine.go` `operatorLaunchInTenter`, the new `ForAgent` error return.**
   The error names no way forward for two of its three causes, so the operator is left with no step to take.
   - Case: `_tenter/grants.yaml` exists but cannot be read (a permission error), or a declared `git_common_dir` / `bolt_git_common_dir` cannot be found. `lym claude run` and `lym claude login` now refuse to start.
   - Only the parse error in `DeclaredPlaceholders` carries a way forward ("fix the file, then approve it with …").
   - The other two causes return just `"%s is on but the policy the session starts under cannot be resolved, so the session does not start: %w"`. That gives no approval line and no hint to fix the file or turn `shuttle.tenting` off.
   - F6's `fix` key asked for an error that "names the cause and confinement.ApproveLine()'s way forward". The new refusal blocks the operator's own login session, which was a warn-and-start path before.

2. **LOW — F1, `internal/shuttleengine/tentingrestart.go`, `tentingWatch.refusals` and `refusalNoticed`.**
   The refusal episode ends only when a later check start succeeds, so a second refusal goes unannounced.
   - Case: the switch turns on and tenter refuses. That logs a Warn and sends one notice, setting `refusalNoticed = true`.
   - The operator turns the switch off. Now `want == tented`, so the function returns before `tenterAcceptsRestart`, and the episode is neither recovered nor reset.
   - Later the switch turns on again over a newly pulled, unapproved `_tenter/`. `refusals.Fail` logs only at Debug, since `failedTicks` is above 1, and no notice is sent because `refusalNoticed` is still true.
   - The doc claims "logged once per episode and noticed … once per episode", but the episode spans two separate switch changes.

3. **LOW — F2, `tentingrestart.go` `resumable`, which logs at Debug.**
   A codex run, or any run whose record holds no session, silently stays unconfined after the switch turns on. Nothing at Warn and no notice tells the operator that this running session ignored the change.
   - The proposal asked for Debug, but the switch exists to turn confinement on. A session that silently keeps running outside tenter is the case the operator most needs to hear about.
   - The summary's Limits line documents the gap, but the runtime tells no one.

4. **LOW — F9, `internal/tenting/tenting.go` `Check`, which strips `TENTER_CONFIG_DIR` from `cmd.Env`.**
   With an empty `ConfigDir`, which happens outside a hub, the check now ignores an inherited `TENTER_CONFIG_DIR`, but the pane's start does not.
   - The pane line sets no `TENTER_CONFIG_DIR`, and reed's pane env scrub removes only engine variables: `shuttleengines.EnvScrub` and `claudeengine/scrub.go` list `CLAUDECODE`, `CLAUDE_CONFIG_DIR` and the `CLAUDE_CODE_` prefix.
   - So a pane whose environment carries `TENTER_CONFIG_DIR` still reads that directory, while the check no longer does. The prediction can now diverge the other way.
   - Unverified: whether a pane's environment can carry `TENTER_CONFIG_DIR` (it would come from the tmux server's environment).

No issues found with F3, F4, F10 or F11. F4: `RelaunchStrand` has no other callers, and `Warning` is cleared correctly on a relaunch out of tenter. F3: hooks and config live in the common directory that `dotgit.Read` resolves.

No throwaway repositories created.

Tool calls:
- grep for `TENTER`/`ConfigDirEnv` outside `internal/tenting`, plus `EnvScrub`'s body, to learn whether a pane's environment keeps `TENTER_CONFIG_DIR`. My context did not show reed's pane env scrub.
