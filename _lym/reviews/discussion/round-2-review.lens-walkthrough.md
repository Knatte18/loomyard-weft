```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against its stated purpose.

**Decisions walked**

- **D1:** a binary replace ends creel's daemon, then a tented `lym shuttle open` runs. Held: the dobby tick restarts the daemon, and the client retries and then names the way forward.
- **D2 (placement):** a host loom driver adds a Plan-Write strand, and its tented session asks `list`. The purpose is met only if the daemon can get from the pane it finds to the strand's record. The record is kept per strand, and the pane carries only the strand's name (`@strand`), not its GUID. D2 names no lookup from pane to record. See finding 5.
- **D2 (resume rebind):** reed resumes after the task edited its `reed.json`. Broken: reed binds the record by the GUID it reads from `reed.json`. See finding 2.
- **D3 end:** a task asks for the brokered end of its child after pointing the child's `paneId` at the loom driver's pane in the same session. Broken: reed's load-time repair and reconcile act on `reed.json` within the same op. See finding 1.
- **D3 relaunch `replay`:** a held child whose stored `cmd` was edited. Held: `RevivalWrap` unwraps, filters and rewraps the whole line, so the replayed line opens with the tenter wrap.
- **D3 relaunch of an unbound strand that is not held:** broken. See finding 6.
- **D4:** a task lists strands of another slug. Held: scope is read from identity records, which the tent cannot write.
- **D5 ungated start:** a task's `shuttle open` with a prompt. Broken at the hand-off from broker to runner. See finding 4.
- **D5 and D6, gated `loom-step` through the join by run id:** broken. See finding 3.
- **D6:** a tented verb that clears its tent mark. Held: it falls through to the direct socket path, which D7's grant check refuses.
- **D7 launch in the host runner:** held. The runner calls `guardedPaths`, then the canary check runs.
- **D7 revival at the next reed start, and a code-run confinement outside a tent:** broken. See finding 7.
- **D8:** the switch is turned off while a session still carries its tent mark. Held: it asks the broker and `start`/`relaunch` are refused.
- **D9:** filing a note. Held.

**Findings**

1. **BLOCKING, design, `_lym/discussion/decision-record.md:98-101`** (D3 end, and the tmux-tier criterion at line 278). The broker handing reed the record's pane does not keep the other pane alive. Every host reed op loads `reed.json` and runs `clearConflictingPaneBindings`, where the first entry in table order wins.
   - The task puts its child's entry first, holding the driver's pane X. The load clears the driver strand's own binding.
   - The brokered end then removes the child's entry, the only one still naming X.
   - The reconcile that `EndStrandProcess` and removal run (`reconcileApplyPersistLocked`) then reaps X as an untracked pane.
   - So a task ends the loom driver, which D4 says it may not do, and the criterion's assertion that the other pane survives fails. Evidence: `internal/reedengine/reconcile.go:167-200` (repair, and its comment "the untracked-pane reap kills it"), `reconcile.go:260-268` (untracked reap), `hold.go:61`.
2. **BLOCKING, design, `_lym/discussion/decision-record.md:63-65`** (D2 bind points). At resume and replay, reed sets the identity record's binding for each strand it relaunches, keyed by the GUID it reads from `reed.json`, which the tent can write. Resume relaunches every non-live strand in that table.
   - A task that renames a held or unbound entry's GUID to its orch's strand GUID gets the orch's record bound to a pane in the task's session.
   - The broker then places that pane as the orch, with the orch's scope.
   - D2 never requires that the record being bound belongs to the worktree whose `reed.json` named it. Evidence: `internal/reedengine/lifecycle.go:185-200,766-865` (Resume plans relaunches from the strand table), `state.go:23` (GUID is a `reed.json` field).
3. **BLOCKING, design, `_lym/discussion/decision-record.md:166-167,182-183`** (D5's join, D6's attach entry points). A tented gated caller (`AttachGated` or `ProbeGated` from a `loom-step` or webster) is joined by waiting on "the run's files and `list`".
   - For a gated run, output files on disk do not mean the gate passed (`internal/shuttleengine/relaunch.go:70`, "A gated run's outputs existing does not mean the gate passed").
   - The gate verdict lives only in the host runner.
   - The tented step therefore takes a run whose gate failed, or is still re-prompting, as done. No step hands the gate outcome back to the caller.
4. **MEDIUM, consistency, `_lym/discussion/decision-record.md:159-163`** (D5 runner hand-off). The runner's argv is "built from those values alone", meaning the target worktree and the starter, and the prompt goes by file.
   - The checked spec fields (Role, ModelChoice, OutputFiles, Skills, Timeout and the rest) have no stated way to reach the runner.
   - So the runner, as described, cannot build the run the broker validated.
   - The record should name the channel, for example the spec written beside the prompt in the same directory outside every tent's grants.
5. **MEDIUM, design, `_lym/discussion/decision-record.md:69-74`** (D2 lookup). The daemon finds a pane from the peer's process tree and must then find "that pane's identity record".
   - The record is keyed by its strand, and reed's pane options carry only the strand's name (`@strand`), not its GUID (`internal/reedengine/paneoptions.go:44-49`).
   - D2 names no key or scan that leads from pane to record. Neither does it say how the record is filed under the per-user directory that every hub shares.
6. **MEDIUM, design, `_lym/discussion/decision-record.md:102`** (D3 relaunch target). D3 says a `relaunch` targets "the held or unbound strand reed relaunches".
   - `RelaunchStrand` refuses any strand that is not held (`internal/reedengine/hold.go:108-110`).
   - An unbound strand that is not held is relaunched only by Resume, which relaunches every non-live strand in the worktree, not one (`lifecycle.go:185-200`).
   - So the single-strand relaunch has no reed op for that case.
7. **BLOCKING, design, `_lym/discussion/decision-record.md:192-194`** (D7's guard list, and D2's rationale at line 81). Adding paths to `guardedPaths` covers launches only.
   - The revival check passes no guarded paths: `revivalLine` calls `checkStart(confinement, paneDir, nil, …)` at `internal/shuttleengine/tenter.go:182`.
   - The code-run check does the same at `tenter.go:90`.
   - So a replay at the next reed start, which brings back every resumed session, is never refused for a write grant over the identity directory or the socket directories. D2 rests on "the launch and revival check refuses a tent that can write or redirect it".
   - The criterion at line 284 tests a launch only.

**Tool calls**

- One grep of `internal/reedengine/paneoptions.go` and `lifecycle.go`: to learn which strand key a pane carries (for D2's lookup) and how Resume picks the strands it relaunches (for D2 and D3). The manifest held neither.

I created no throwaway repositories.
