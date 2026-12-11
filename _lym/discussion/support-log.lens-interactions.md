```yaml
lens: interactions
outcome: reported
```

Interactions lens: checking pairs of the record's decisions that act on the same state, and the acceptance criteria and constraints against them.

**Pairs checked**
- D1 × D6 (the daemon is down while a tented verb needs it): held. The verb fails with the way forward creel's client already gives, and the tent starts no daemon.
- D2 × D5 (who becomes the started strand's parent): broken. See F2.
- D2 × D6 (gate fixer start from the detached gate runner inside the tent): held. The runner sits in the agent's pane tree, so creel places it as that agent.
- D2 × D4 (orch caller placed by name): held.
- D3 `list` × D4 scope × Scope's "creel's client liveness reads": broken. See F1.
- D3 `relaunch` × D5 (where the work is held across a daemon restart): broken. See F3.
- D3 `relaunch` × D7: held. `RevivalWrap` runs the check start that D7 extends.
- D3 `end` × D5 (stopping a strand whose loop a detached host runner holds): held as far as stated. The record does not say whether `end` also ends the runner or lets it finish on the stop. Low risk.
- D4 × D5 (worktree of the start: own pair, or a parented run for the orch): held.
- D5 × D7 (the host runner's launch goes through the check start): held.
- D5 × D6 (the tented client waits on run files and `list` under its keep-warm cap): partly broken. See F4.
- D6 bound × D7 (the mark chooses the path, D7's grant check blocks a direct reach): only partly held. See F5.
- D7 × `CodeRunConfinement` × Open risks: broken in coverage. See F6.
- D1 × the `PATTERN-reed-panes` constraint (seam filled in creelcli): held.
- D5 × the `PATTERN-closed-area` constraint (runner started by the daemon, outside the tent): held.
- D5 × the `PATTERN-child-processes` constraint: held.
- Acceptance criterion 1 × D2, D3, D4, D5: held.
- Acceptance criterion 2 × D1, D2, D5, D6: held, but nothing tests the listing case behind F1.
- Acceptance criterion 3 × D7: held. The record leaves the code-run side of D7 with no criterion.
- Acceptance criterion 4 × D8: held, though weak.

**Findings**

F1 — BLOCKING — D3 × D4 × Scope (creel's client liveness reads)
- Summary: D3 sends every reed read a tented verb makes through `list`, and D4 limits a task strand's `list` to its own slug. Creel's client reads the whole hub's strand set, so a tented creel post to a strand outside that slug would lose its recipient.
- Evidence: `creelcli.HubStrands` "lists the strands of the hub at hubPath, live or not". It follows the daemon's listing over `reedengine.Outside{}`, which covers every slug and the prime orch. A tented task agent's `lym creel post --parent` names the orch, which D4 never lists for a task strand.
- Fix: creel's own reads stay inside creel's daemon or get a hub-wide strand-name listing, or D4 states that the parent orch is in a task strand's list scope.

F2 — MEDIUM — D5 × D4/D2
- Summary: D5 builds the runner's argv "from those fields alone". The fields it lists are role, model choice, prompt file, output files, prompt engine and run flags. That list leaves out the parent and the target worktree, which D4 and D2 require.
- Evidence: D4 says "recorded with itself as parent", and the orch can start a loom driver "in the worktree of a run it parents". Neither the caller-derived parent nor the target worktree is among D5's fields.
- Fix: name both as broker-set values in the argv.

F3 — MEDIUM — D3 `relaunch` × D5
- Summary: `relaunch` replays a line through `RevivalWrap` in the daemon. D5's rationale is that a daemon restart drops any work the daemon holds, and the record does not say whether a relaunch's follow-up holds or sends survive one.
- Evidence: per `PATTERN-reed-panes`, tender's resume claims the session and tender's revive makes a conditioned send. The send is barred by D3 ("No request pastes or types text"), and the record does not say where it happens.
- Fix: run `relaunch` through the same detached host runner as `start`, or state that a relaunch makes no send and what the tented tender resume gives up.

F4 — LOW — D5 × D6 wait
- Summary: the tented client waits "under its keep-warm cap", but the record does not say how a verb rejoins a run still going when the cap passes.
- Evidence: `PATTERN-daemon-wakeups` says "a long gate run goes on in a detached runner the same command joins", and D5 states no join.

F5 — LOW — D6 bound × D7
- Summary: D7 checks only at launch and revival, so sessions started before D7 lands, under a policy that grants the socket, keep their direct reach until they are relaunched. The D6 bound "fails on D7's grant" therefore holds only for launches made after the check.
- Evidence: D7 says "check start that runs before every tented launch and revival". Running sessions are restarted only on a switch change (`tentingrestart`).

F6 — LOW — D7 × Open risks
- Summary: D7 applies the check to `CodeRunConfinement` too, so a hub policy that grants `/tmp` also stops the driver's gate tier runs. The open risk names only "every tented launch".
- Evidence: D7's last line covers code-run confinement, and the open risk's text covers launches only.

**Tool calls**
- Read `internal/creelcli/goclient.go` lines 170–215, to confirm whether creel's client reads strands hub-wide. My context held only the subagent's summary ("Lists strands and reads liveness via LoadState and StrandLiveness").
