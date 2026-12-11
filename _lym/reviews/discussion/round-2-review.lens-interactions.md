```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I check every pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D7 (creel's socket directory guarded and bind-probed, while D1 needs a connect to creel's socket): held. The open risk states that a connect grant passes.
- D1 × D8 (the dobby keeps the daemon up only while tenting is on; a tent-marked session still asks the broker after the switch goes off): broken (F-I5).
- D2 × D3 end (end acts on the pane the identity record's binding names; the binding is cleared at hold and the record removed with the strand): held.
- D2 × D3 relaunch (relaunch targets an unbound strand and reed binds the new pane, a bind point D2 lists): held.
- D2 × D7 (the identity directory is guarded by D7's guarded paths, as D2's Rationale cites): held.
- D2 × D4 (the starter scope reads the identity record's starter, set by the broker at add): held.
- D3 × D4 end scope (orch run-wide end against a task ending only strands it started): held. The two agree.
- D3 × D8 (switch off refuses start and relaunch, matching D8): held.
- D3 no-tenter refusal × D5 (the broker answers at once, yet the refusal depends on the host runner's PATH): held. The broker can look tenter up on the PATH it passes to the runner.
- D4 × D5 (D4 grants an orch a loom driver start in a run it parents; D5's request forms cannot carry it): broken (F-I1).
- D4 × D5 loom-step (driver-role strand of the run's slug, in its own pair): held.
- D5 × D7 (the broker's prompt directory "outside every tent's grants" against D7's guarded set): broken (F-I2).
- D5 × D7 (D7's connect check hangs on D5's host runner, while Scope covers every launch and revival): broken (F-I3).
- D6 × D7 (D6's bound says a process that clears the tent mark fails on a grant D7 refuses): broken (F-I4).
- D6 × D5 (attach entry points become the join by run id; attach's superseded-strand removal before a fresh start): broken (F-I6).
- D6 × D1 (old-binary daemon answers unknown and the tented verb retries): held.
- D3 list × D5 join (list carries the run directory and liveness the join waits on): held.
- Criterion 1 × D4: broken. Its NameOverride row refuses the spec D4's loom driver start needs (F-I1).
- Criterion 2 × D2, D3, D5 and D6: held.
- Criterion 3 × D1, criterion 4 × D7 and criterion 5 × D8: held.
- Constraints (Landlock ABI 9, tenter grants, PID namespace, PATTERN-lym-files) × D2 and D7: held.

**Findings**

F-I1 — BLOCKING, consistency, `_lym/discussion/decision-record.md:121-122` (D4) against `:145` and `:150-153` (D5) and `:266` (criterion)
- Summary: D4 lets an orch start "a loom driver start, in the worktree of a run it parents". No D5 request form carries that start:
  - The ungated spec refuses `NameOverride` and `Requires`.
  - Loom's driver spec sets both.
  - The named gate kinds are only `webster` and `loom-step`.
  - The broker-table criterion asserts that a `NameOverride` start is refused.
- So the start D4 grants is refused by D5, and Scope's list of what is served or refused never names it.
- Evidence: `internal/loomcli/driverspec.go:60` (`NameOverride: driverStrandDisplayName`), `:63` (`Requires: RequirementBackgroundWake`); `internal/loomcli/start.go:108`.
- Fix: in D5, add a named `loom-driver` start kind whose host runner runs loom's own start code for the target run, or drop the loom-driver clause from D4 and have D6 refuse it. Make the criterion match.

F-I2 — BLOCKING, design, `_lym/discussion/decision-record.md:163` (D5) against `:192-194` (D7)
- Summary: D5 says the broker writes each prompt "to a file in a directory outside every tent's grants". Only D7's guarded paths enforce that a tent cannot write a directory, and D7 does not list this one.
- A tent whose policy grants that directory can replace another caller's prompt file before that caller's host runner reads it. The other caller might be an orch starting in a run it parents. The tent would then inject a prompt into a run outside its scope, which breaks D4.
- Evidence: D7's own Rationale, "lym writes no policy, so only a check holds the goal"; `internal/shuttleengine/tenter.go:279-315` (`guardedPaths` is the only enforcement).
- Fix: in D5, name the prompt directory as a `lymdirs` directory, and add it to D7's guarded paths and its criterion row.

F-I3 — BLOCKING, consistency, `_lym/discussion/decision-record.md:196` (D7) against `:25` (Scope) and `:164` (D5)
- Summary: D7 places the connect check "at each tented launch and revival in the host runner". Most tented sessions are not launched or revived there:
  - Host verbs launch sessions directly: the loom driver from `lym loom start`, the orch's start, dobby agents.
  - Reed's resume revives every stored line through `RevivalWrap` in reedcli, battencli and areacli.
- Read as written, D7 leaves those launches and revivals unchecked. Scope refuses "a session launch, revival or code-run confinement" whose tent can reach a socket. D5 also scopes the check to the runner ("wraps in tenter with the check of D7").
- Evidence: `internal/reedcli/cli.go:137`, `internal/battencli/wire.go:1376` and `internal/areacli/inside.go:273` (`RevivalWrap` callers outside any runner); `internal/shuttleengine/tenter.go:221` (`launchWithTenter` is shared by every launch, and `open.go:148` and `relaunch.go:66` call it).
- Fix: in D7, put the check in `launchWithTenter`'s and `revivalLine`'s check start, for every caller outside a tent, the host runner included.

F-I4 — BLOCKING, design, `_lym/discussion/decision-record.md:187-188` (D6 bound) against `:210-212` (D7 bound)
- Summary: D6 bounds a cleared tent mark by saying the process "fails on the grant D7 refuses". D7 catches only three kinds of grant:
  - a grant on a whole directory, through the canaries;
  - a grant on reed's own socket file, through the connect to it;
  - a write or socket grant, through the bind.
- D7 does not catch a connect grant on a different socket file that exists at launch, such as the user's default server `/tmp/tmux-&lt;uid&gt;/default` or another hub's `-L` socket. Trial section 2 shows such a grant connects ("the granted socket file | ok").
- So a process that clears the mark reaches a tmux server whose panes run unconfined. D6's bound and the Goal ("reaches no socket in the user's tmux socket directories") fail together.
- Evidence: `docs/research/platform/landlock-trials-2026-12.md`, §2 table.
- Fix: in D7, also connect to every socket that exists in the checked directories at check time, or refuse any grant naming a path under them.

F-I5 — LOW, consistency, `_lym/discussion/decision-record.md:45-48` (D1) against `:224-225` (D8)
- Summary: after the switch goes off, the dobby no longer restarts creel's daemon (D1 does that only while tenting is on). A tent-marked session (D8) that meets a daemon gone after a binary replace then fails naming the dobby as the way forward, but the dobby will not start the daemon.
- Fix: in D8, name the host shell's creel start, or the session's restart, as the way forward in that case.

F-I6 — MEDIUM, design, `_lym/discussion/decision-record.md:182-183` (D6) against `:166-167` (D5)
- Summary: inside a tent, D6 turns `Attach` and `AttachGated` into the join by run id. Those entry points also remove the live strand of every respawn-eligible earlier run before they answer not-found. The join drops that step, so a tented re-step starts a fresh brokered run beside the session it supersedes. Neither decision names who does the removal, or that it is skipped.
- Evidence: `internal/shuttleengine/attach.go:200-205` and `:233-245` (`removeSupersededStrands`).
- Fix: in D5 or D6, have the host runner run the same superseded-strand removal before a brokered start of an output-file set it matches, or state the skip as a bound.

I made no tool calls and created no throwaway repositories.
