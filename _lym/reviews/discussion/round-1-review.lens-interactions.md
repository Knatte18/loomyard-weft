```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I checked pairs of decisions in the discussion record against each other and against the acceptance criteria and constraints.

**Pairs checked**
- D1 × D3 (the daemon is kept up only while tenting is on; start and relaunch are refused while it is off): held.
- D1 × D5 (a daemon restart against detached host runners): held.
- D1 × D6 (no daemon answering means the tented verb fails, naming the dobby): held.
- D2 × D3/D4 (placement uses the identity record only; end and relaunch act on reed state): broken, F1.
- D2 × Scope/Constraints (D2 depends on the per-user state directory being unwritable, a check Scope rules out): broken, F2.
- D4 × D5 (no start in the orch role; the run flags of the typed spec): broken, F3.
- D3 × D4 (a run-wide end removes the run's tmux session; a task strand may end only strands it started): broken, F4.
- D3 relaunch `replay` and D5 runner × D7 (the canary check and tenter's absence): broken, F5.
- D7 code-run confinement × D6 (tented verbs keep everything but reed in-process): broken, F6.
- D4 orch scope via the origin record × D2's rule against placing by records a tent can write: broken, F7.
- D5 starter × D4 (an orch starting a loom driver in a run it parents): held.
- D3 `end` × D5 (the host runner is ended through runproc): held.
- D6 × D8 (outside a tent the in-process path is unchanged): held.
- D2 Bound × D7 Bound (strands started before the change): held, consistent.
- D7 × Open risks (a policy granting `/tmp` refuses replays and gate runs): held, the risk is stated.
- D9 × D2: held.
- Constraint SO_PEERCRED and PID namespace × D2: held.
- Constraint "tenter goes on without Landlock" × D7: held as stated.
- AC1 (broad broker table) × D4/D5: broken for NameOverride, see F3.
- AC2 (tmux-tier test) × D2/D3: broken, the forged-`reed.json` case covers placement only, see F1.
- AC4 (D7 test) × D6: broken, the code-run case runs outside a tent, see F6.

**Findings**

F1 — BLOCKING, design, decision-record.md D2/D3/D4
- D2 bans `reed.json` for placement, but D3's `end` and `relaunch` run through shuttle's stop and reed's removal and relaunch, which aim at each strand's `paneId` in `reed.json`.
- A tent can write that file. A task strand can point its own child's `paneId` at an orch's pane, then `end` or `relaunch` the child. It passes D4's starter check while the host acts on the orch's pane.
- AC2 forges `reed.json` only for placement, so this path is untested.
- Evidence: `internal/reedengine/state.go:30` (`PaneID` json `paneId`); `internal/reedengine/strand.go:493-494` and around line 890, `killStrandPanes(st, paneIDs, …)` reads the panes from the loaded state.

F2 — BLOCKING, design, D2 Rationale × Scope Out
- D2's bound cites `tenter-placeholders-state-probe` for the per-user state directory being unwritable from a tent. Scope rules that task out, and this entry's `depends_on` is empty.
- On the tree this run lands on, `guardedPaths` holds no per-user state directory. So a tent with a grant there can forge identity records, which undoes D2, and with it D4.
- Evidence: `internal/shuttleengine/tenter.go:279-315`; board entry T10 has no status yet; T2 `depends_on: []`.

F3 — BLOCKING, design, D4 × D5
- D4 says no caller starts a strand in the orch role, and D5 refuses only the `role` field. D5 still lets the caller set "the run flags of `shuttleengine.Spec`".
- Those include `NameOverride`, "an explicit role segment or full name", from which reed names the strand. D2's identity record would then carry an orch name, with an orch's broker scope and mail authority.
- They also include `Parent` (where the run's parent mail goes) and `ResumeRunDir`, a path the host runner reads. That contradicts D5's Bound that the runner reads no file the request names.
- AC1 has no row for these.
- Evidence: `internal/shuttleengine/spec.go:142-149` (`Parent`, `NameOverride`) and `:99-102` (`ResumeRunDir`).

F4 — MEDIUM, consistency, D3 `end` × D4
- D3's `end` takes "every strand of one run … removing the strands and the run's tmux session as teardown does".
- D4 lets a task strand end only strands it started. The run's session also holds the loom driver and other strands it did not start, itself included.
- The record does not say whether a run-wide end is for the orch only.
- Evidence: decision-record D3 `end` bullet and D4's first bullet.

F5 — BLOCKING, design, D3 Bound × D5/D7
- D3 refuses `start` and `relaunch` only while the switch is off.
- With the switch on and no tenter on the host runner's PATH (the runner inherits the daemon's environment from the dobby), `RevivalWrap` replays the line unwrapped. That line is one the tent could edit. `launchWithTenter` likewise starts a fresh session without tenter. In both cases D7's canary check never runs.
- So D3's Bound that every step of a replayed line runs inside tenter, and the Goal, fail open.
- Evidence: `internal/shuttleengine/tenter.go:173-177` (revival with no tenter returns `unwrapped`) and `:230-233` (launch with no tenter returns the launch unchanged).

F6 — BLOCKING, design, D7 × D6 (and AC4)
- D7 makes the canary "from outside the tent" before every code-run confinement.
- `lym gate test` calls `CodeRunConfinement` in-process, and D6 leaves that inside the tent for a tented session. A correct policy denies writes and socket creation under the tmux socket directories, so the canary cannot be made there.
- The check then fails or refuses every gate run of a tented session. It cannot be both "outside the tent" and in-process.
- AC4 tests the code-run case from a host process only.
- Evidence: `internal/gatecli/tenting.go:38-40`; `internal/shuttleengine/tenter.go:45-51` and `:90`.

F7 — LOW, design, D4 × D2
- D4 decides an orch's reach over a run by "fabric's origin record". That record is `_lym/fabric/origin.json` in the run's own worktree, which the task's tent can write and commit.
- A task can redirect which orch may list, end or relaunch its strands, or leave none able to. This runs against D2's principle that no tent-writable record decides scope, and the record states no bound for it.
- Evidence: `internal/fabriclayout/hubpaths.go:233-245`.

Tool calls: none. No throwaway repository was created.
