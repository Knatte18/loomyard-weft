```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked pairs of decisions that act on the same state, and checked the criteria against them. Four pairs or criteria break.

**Pairs checked**
- D3 start host-process check × D6/D13 deploy by rename (`installBinary`): **broken** (F-I1).
- D3 `lym area stop` ordering (tmux server "last") × D3 stop's later scope stop over the bus: **broken** (F-I2).
- D7 cwd refusal under an area root × D6 `TMPDIR` inside the area root × D9 gate runs inside: **broken** (F-I3).
- D3 inside-test self-detection ("D8 to D12") × D7, D13 and D14's inside-area branches: **broken** (F-I4).
- D3 supervisor and launcher (old binary) × D13 `lym area deploy` (new binary inside): weak, LOW (F-I5).
- D2 area hub while a scope lives × D3 start refusal × D8 registry drop × D7 refusal: held.
- D3 start "no supervisor, live scope" refusal × D3 start host-process refusal: held. The order is consistent.
- D3 start removes stale sockets × D8 socket move × D5 creel root grant: held.
- D3 server environment (bus and `XDG_RUNTIME_DIR` removed) × D9 `RunScopedVia` and `cap-memory` routing: held.
- D3 server environment `GIT_CONFIG_*` × D11 credential helper × D6 attach allow-list environment: held.
- D4 filter × D3 inside test × D8 cross-hub refusal × D6 attach client and its filter: held.
- D5 creel root grant and daily refresh × D3 creating the root and directory × D8 per-hub directory: held.
- D6 install-directory grant × D8 in-area daemon restart after the binary-replaced poll: held.
- D6 `machine.json` and `~/.gitconfig` file grants × D8 in-area machine-record readers (hub directory grant): held.
- D9 `cap-memory` and `kill-scope` bounds × D6 attach scopes × D12 relay (no filter): held.
- D9 `kill-scope` × D3 stop's scope stop: held.
- D10 marketplace read grant × D2 refusal of a hub holding a marketplace path: held.
- D12 relay with no record × D3 start host check: held. A leftover relay sits in the supervisor scope, which the scope refusal covers.
- D13 `window` and placement child records in the area state directory × D3 stop: held. They sit in the supervisor's scope and end with it.
- D13 pending deploy × D14 Stage 1 Land-row skip × `--since`: held.
- D7 exemptions × D13 `window`-started attach `fchdir`: held.
- Criteria D3 (stop leaves no host dobby), D3 (dead supervisor), D6, D9, D2, D5: checked. Only the D3 stop criterion breaks, through F-I1.

**Findings**

- **F-I1 — BLOCKING, design, `_lym/discussion/decision-record.md:95` (D3 start check) and `:147` (D3 stop).**
  - **Summary:** The start refusal and `lym area stop` count a record-named host process only when `/proc/<pid>/exe` is the installed `lym`. A host dobby that has run since before a deploy has an exe that reads `<path> (deleted)`. `tools/deploy` replaces the binary by rename (`tools/deploy/main.go:172-183`), so the old inode is a different, unlinked file.
  - **Effect:** That dobby passes the start check and survives `lym area stop`. It then runs outside the area and reads agent-written hub config and git. This breaks the D3 criterion "after `lym area stop` no host … dobby … of the hub lives" (`decision-record.md:633`).
  - **Evidence:** Dobby registers through `runproc.SelfRecord(runproc.RoleDobby)` (`internal/beamcli/dobbydeps.go:216`). The binary-replaced exit exists only in creel, the reed watchdog, the Slack relay and boardserve; grep finds no dobby exit on binary replacement.
  - **Fix:** In D3, have the exe test also accept the installed `lym`'s path followed by ` (deleted)`, which is still a kernel fact no record forges. Add a `tier2` row: a host dobby running a binary replaced by rename blocks the start and ends at `lym area stop`.
  - **Unverified:** I did not confirm that dobby exits on a binary change by some other route.

- **F-I2 — LOW, consistency, `_lym/discussion/decision-record.md:149-152`.**
  - **Summary:** D3's stop kills the host tmux server "last", "so a stop run from a pane of that server ends the rest first". The next sentence then has the stop list and stop the area's scopes over the bus.
  - **Effect:** A stop run from a pane of the host server dies at `kill-server` (SIGHUP) before it stops the scopes. The scopes and a host server coexist only in an edge case: a host server started outside lym, or one racing the start check.
  - **Fix:** Order D3's stop so the scope stop over the bus precedes `kill-server`, and make `kill-server` the final step.

- **F-I3 — MEDIUM, consistency, `_lym/discussion/decision-record.md:286-287` (D7).**
  - **Summary:** The root pre-run refuses "a canonical cwd under any area root `lyma-<uid>-*` … every verb included, the exempt ones too", and the rule is not limited to processes outside the area. Inside the area, D6 points `TMPDIR` into the area root (`decision-record.md:238`).
  - **Effect:** Every in-area `lym` run with a cwd in a temp directory refuses. That covers tier1 and tier2 tests that run the built `lym` in `t.TempDir()` and hubforge hubs, which D9's criterion `decision-record.md:681` requires to keep working.
  - **Fix:** In D7, scope the area-root cwd refusal, like the rest of D7, to a process outside every area by D3's inside test. Add to the D7 criterion that a `lym` verb run inside an area with a cwd under its own area root runs.

- **F-I4 — LOW, consistency, `_lym/discussion/decision-record.md:135-136` (D3).**
  - **Summary:** D3 says every "inside an area" branch "of D8 to D12" takes its signal from the inside test on the process's own pid.
  - **Effect:** D7 (outside-the-area refusal), D13 (`lym ide` refusal, `lym reed window` routing, the Land row's pending deploy, hibernate) and D14 (the Stage 1 Land-row skip) also branch on being inside. Their signal is left unstated, so an implementer could key them on the environment, which agents set.
  - **Fix:** Change "D8 to D12" to "D7 to D14".

- **F-I5 — LOW, design, `_lym/discussion/decision-record.md:461-472` (D13 deploy) × D3 supervisor.**
  - **Summary:** After `lym area deploy` installs a new `lym`, in-area processes run the new binary while the supervisor and launcher keep running the old one.
  - **Effect:** A deploy that changes a supervisor verb's protocol breaks the area's verbs until `lym area stop` and `lym area start`, and the record says nothing about it.
  - **Fix:** In D13's `deploy` bullet, state that a deploy reaches the supervisor and launcher only at the next `lym area stop` and `lym area start`, and have `lym area deploy` print that as a notice. Alternatively, have the supervisor refuse a verb from a peer binary of another build, naming that way forward.

**Tool calls**
1. A grep for binary-replaced exits, runproc registrations in reed, dobby and slack, and the creel daemon lock path. My context did not show whether dobby exits on a binary change or where `daemon.lock` lives.
