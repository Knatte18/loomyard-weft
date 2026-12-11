```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I tried to break each claim and bound the decision record states.

**Claims attacked:**
- D1, tented session needs no grant beyond creel's mail socket: holds.
- D1 bound, the D7 launch check keeps an in-tent daemon off creel's socket: holds for write, socket and bind grants. A connect-only grant cannot bind.
- D1, an old-binary daemon answers unknown until its binary check exits it: holds.
- D2, a tent cannot forge placement because the identity directory is guarded: **broken**. Reed rebinds the record from GUIDs in `reed.json`, which the tent writes (finding 1).
- D2, a binding counts only on the named server, with a pid check against pane-id reuse and rebirth: holds.
- D2 constraint, `SO_PEERCRED` pid is reported in the reader's PID namespace: holds.
- D3 bound, no act trusts `reed.json`'s `paneId`: **broken**. The end path runs reed's reconcile over tent-edited bindings (finding 2).
- D3, relaunch targets a held or unbound strand: **broken**. Reed relaunches only strands whose `Held` flag in `reed.json`, which the tent writes, is set (finding 6).
- D3 bound, a replayed line runs wholly inside tenter: holds. Worktree and pane directory come from reed geometry, not `reed.json` (`reedcli/cli.go:137`). The prelude fields outside the wrap are passed through `sh.Quote`.
- D4 bound, a task redirects which orch acts only on its own run: holds.
- D4, an orch starts a loom driver in a run it parents: **broken**. No D5 request form carries it (finding 4).
- D5, the prompt file lies in a directory outside every tent's grants: **broken**. Nothing enforces it (finding 3).
- D5, the largest prompt is unverified: **broken**. Creel caps a request line at 1 MiB (finding 5).
- D5, Linux caps one argv string at 128 KiB: holds.
- D5 bound, the runner reads no file the request names: holds as stated. The write through a linked `.lym` is named in the bound with no limit on it.
- D6 bound, a process that clears the tent mark fails on D7's refusal: holds only as far as D7 holds (finding 7).
- D6, the attach entry points become the join by run id: **broken**. Attach callers find a run by its output-file set and hold no run id (finding 8).
- D7 bound, a grant on a socket file missing at the check grants nothing: holds.
- D7 bound, a grant on reed's existing socket file is caught: holds.
- D7 bound, a directory grant is caught whatever sockets it holds: holds for the two computed directories.
- D7 Goal, no tent reaches a socket in the user's tmux socket directories: **broken** (findings 7 and 9).
- D7 bound, a code-run confinement inside a tent reaches no more than the outer tent: holds. Clearing the mark makes the inner check fail closed.
- D8: holds.

**Findings:**

1. **BLOCKING, design.** `_lym/discussion/decision-record.md:63-64` (D2).
   - Summary: reed sets the identity record's binding at resume and replay for the strand GUID listed in the tent-writable `reed.json`. Nothing ties the record to the worktree whose `reed.json` names it.
   - Counterexample: a task edits its own `reed.json` and gives a strand entry the GUID of its orch's strand, or of another run's strand. At the next host resume in that worktree, reed launches a pane in the task's session and binds the other strand's identity record to it. A process in that pane then passes D2's socket, pane and pid check and is placed as the orch, with the orch's scope.
   - Evidence: `internal/reedengine/lifecycle.go:818-839`. Resume launches `st.Strands[i]` keyed by its `reed.json` GUID through `launchRevivedLocked`.
   - Fix: reed binds a record only when the record's worktree is the binding engine's own anchor, and never creates a record at resume.

2. **BLOCKING, design.** `_lym/discussion/decision-record.md:101,109-110` (D3 bound).
   - Summary: reed's end and launch paths reconcile over `reed.json`'s bindings, so a task can have host reed kill panes in its run's session that it did not start.
   - Counterexample: the task clears the loom driver's `paneId` in `reed.json`, or points its child's `paneId` at the driver's pane, listed first so the conflict repair clears the driver's binding. It then asks for a brokered end of its own child, or a brokered start. Host reed runs `reconcileApplyPersistLocked` or `reconcileLocked`, finds the driver's pane untracked and reaps it. That breaks D4's rule that a task ends only strands it started.
   - Evidence: `internal/reedengine/hold.go:61`, `spawn.go:90`, and `reconcile.go:166-176` with its untracked-pane reap comment.

3. **BLOCKING, design.** `_lym/discussion/decision-record.md:163` (D5).
   - Summary: the claim that the prompt directory lies outside every tent's grants is enforced nowhere. D7's guarded list leaves it out, and lym writes no policy.
   - Counterexample: a policy grants that directory, for example through `/tmp` or `lym_temp`. A task tent rewrites the prompt file of an orch's brokered start between the broker's write and the runner's read, and injects the prompt of a session that has the orch's scope.
   - Evidence: D7's guarded list at `decision-record.md:192-193`; `guardedPaths` at `internal/shuttleengine/tenter.go:279-315`.

4. **BLOCKING, design.** `_lym/discussion/decision-record.md:122` (D4) against `:145-153` (D5).
   - Summary: D4 lets an orch start a loom driver, but the driver's spec sets `NameOverride` and `Requires`, which D5 refuses in an ungated spec, and the driver start is not a named gated step (`webster`, `loom-step`). A tented orch's `lym loom start` therefore has no request form and is refused.
   - Evidence: `internal/loomcli/driverspec.go:60,63`; `loomcli/start.go:108`.

5. **MEDIUM, design.** `_lym/discussion/decision-record.md:172` (D5 bound).
   - Summary: "the largest prompt a brokered start carries is unverified" leaves open a fact the code already settles. The prompt travels inside one creel request line, which is capped at 1 MiB.
   - Evidence: `internal/creelengine/protocol.go:62-63` (`maxRequestBytes`); `server.go:268`.

6. **MEDIUM, design.** `_lym/discussion/decision-record.md:102` (D3).
   - Summary: reed relaunches only a strand whose `reed.json` record reads `Held`, so an unbound strand that is not held is refused. `Held` is tent-writable, so a task can clear it and block its orch's relaunch, the same blocking the fixer cited when it declined to refuse on a `paneId` mismatch. D3's bound names only `paneId` and `cmd` as untrusted inputs.
   - Evidence: `internal/reedengine/hold.go:108-110`; `state.go:35-38`.

7. **BLOCKING, design.** `_lym/discussion/decision-record.md:210-212` (D7 bound).
   - Summary: a file-level grant on another server's existing socket passes every check. Examples are the user's default server at `/tmp/tmux-&lt;uid&gt;/default` and another hub's socket.
   - Counterexample: such a grant is no canary, not reed's socket and no write or socket grant, so neither the connect nor the bind probe catches it. The landlock trial shows a granted socket file connects. The tent then reaches that server and can send keys to its unconfined panes. This breaks the Goal and D6's bound.
   - Evidence: `docs/research/platform/landlock-trials-2026-12.md` section 2, row "the granted socket file | ok".

8. **MEDIUM, design.** `_lym/discussion/decision-record.md:182-183` (D6).
   - Summary: `Attach`, `AttachGated`, `AttachIfLive`, `AttachIfLiveGated` and `ProbeGated` find a run by its output-file set, and their callers hold no run id, so a join "by run id" cannot serve them. D6 does not say how the broker matches by output files.
   - Evidence: `internal/shuttleengine/attach.go:97-110` and `collectAttachCandidates`.

9. **BLOCKING, design.** `_lym/discussion/decision-record.md:198` (D7).
   - Summary: the canary directories come from `$TMUX_TMPDIR` as the host runner sees it, an environment inherited from the dobby. The bound names only an arbitrary `-S` path as uncovered.
   - Counterexample: the user's own tmux server runs under the operator shell's `TMUX_TMPDIR`, for example `/run/user/&lt;uid&gt;/tmux-&lt;uid&gt;`, which lym's process does not see. A policy that grants that directory passes D7.
   - Evidence: `internal/reedengine/socketfile.go:15-25`. The directory is resolved from the checking process's own environment.

**Tool calls:**
1. `reedengine/lifecycle.go` `Resume` body and the `LoadState` repair calls: to check whether resume rebinds strands by their `reed.json` GUID. The manifest held only the function's signature.
2. `reedengine/panebin.go` `composePaneLaunchLine` and `paneEnvExports`: to check whether the `reed.json` name and GUID are quoted in the prelude outside the tenter wrap. The manifest lacked these functions.

I made two tool calls and created no throwaway repository.
