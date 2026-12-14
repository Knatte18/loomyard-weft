```yaml
lens: existing-paths
outcome: reported
```

Task: review the hub-view decision record through the existing-paths lens. For each state or setting the record introduces or changes, I traced the code that already writes, reads or resets it.

**Findings**

1. **MEDIUM, D10 (tenting switch).** The record says the switch writes "the prime's `shuttle.tenting` with `lym config shuttle --set`". That key cannot be set in a worktree's file.
   - Evidence: `shuttle.tenting` is classed `CategoryConfinement` (`internal/shuttleengine/config.go`).
   - `internal/configengine/doc.go` says `ValidateWorktree` refuses such a key in a worktree and that it "is therefore set only in the hub's default layer". `layers.go` also closes it to a hub worktree's tracked file.
   - Effect: a worktree-layer write is refused, so the switch fails. Or, if it writes the hub's default layer, the record names the wrong layer, and the D10 acceptance test checks the wrong thing.
   - Fix: name the layer the write reaches, which is the hub-wide default layer in Bolt. Check that `lym config shuttle --set` from the prime reaches it, and name who may write it.

2. **MEDIUM, D6 and D7 (farm runs in flight).** The record says farm runs come "from each hub's farm listener state record". The D6 test seeds that record "holding an active run".
   - Evidence: `farmlisten`'s `State.ActiveRuns` is "how many runs the listener relays" (`internal/farmlisten/state.go`). It is a count, not a list of runs.
   - The worktree, tier, since and `expected_seconds` of each run live only in the last queue report the record mirrors (`farmwire.QueueHolder`). That report also lists other hubs' holders on the same farm, without their names.
   - Fix: D6 must take its farm rows from the queue report's holders, matched to the hub's own worktrees, and leave out or anonymise other hubs' holders. D7's expected time comes from the same holder. Reword the D6 test's seeded state to match.

3. **MEDIUM, D10 and D9 (autonomy switch).** The view runs `lym config beam --set` directly. Reed's path, `setAutonomy` in `internal/beamcli/autonomytoggle.go`, does more than that:
   - It takes a write lock (`autonomySetLockName`) so concurrent clicks are serialised.
   - It skips the write when `hubgeom.AutonomyWithRefusal` already reads the clicked level.
   - It records the reason `autonomySetWhy` in the hub's event record.
   
   A click in the view and a click on the reed bar would race outside that lock, and the view's write would carry no `--why`. D9's "one writer per setting" claim does not survive this path.
   - Fix: D10 shares the toggle's locked set path, by moving `setAutonomy` to a package both can call or by running under the same lock. Each switch passes a `--why` naming the hub view, which also applies to D8's `beam.gate_host` write.

4. **LOW, D1 and D12 (process registration).** `boardserve` registers `runproc.RoleBoardServer` under `HubOwner` in the hub's `RunProcDir` (`internal/boardcli/serveopen.go`), so the hub's `runproc.End*` paths end it. D1 says nothing about `runproc`.
   - The machine-wide server has no hub owner, so no hub teardown or end path reaches it. The record should say it is not registered and why, or name where it registers.
   - D12 removes the role. Older binaries' run-proc records that carry it must still read under PATTERN-tolerant-records. The record is silent on this.

5. **LOW, D6 (stale slot holders).** A slot holder record (`slot-<n>.yaml`) is trusted only while its lock is held (`gateslot` doc). Reading the YAML alone would show a crashed run as in flight. The constraint "through its sole parser" does not say the read must check the lock.
   - Fix: state that in-flight local rows come from gateslot's held-lock read, the one `lym gate status` uses.

**Paths traced, per decision**

- **D1, process lifecycle:**
  - `lym board open` from the VS Code task and key binding survives, since the verb stays.
  - The binary-replace exit survives a deploy, including `farm-two-machine-builds` deploys.
  - Hub-owner `runproc` ending does not reach the new server: silent (finding 4).
- **D3, machine record of hubs:** it is written only at creel daemon start and checked against Bolt's shortname record. The record states the gap. Survives.
- **D4, `view` module:** a new key with no other writer. Survives.
- **D6, gate rows:**
  - Slot holder records survive only behind the held-lock check (finding 5).
  - Tier-run records are swept by `WriteRunRecord` at 14 days, against the panel's 24-hour window. Survives.
  - The listener state record is a count, not a list. Breaks (finding 2).
- **D7, expected times:** comes from the queue report holders. Survives once D6 is fixed.
- **D8, throttle and placement:**
  - The throttle state is machine-wide per farm machine. `FarmBarLine` reads it, and the verb is shared with reed. Survives.
  - The `beam.gate_host` write is read by reed's bar from the prime. Survives, but needs a `--why` (finding 3).
- **D10, header switches:**
  - Autonomy bypasses the toggle's lock and its no-op check. Breaks (finding 3).
  - Tenting writes a confinement key in the wrong layer. Breaks (finding 1).
- **D12, board server removal:**
  - `boardcli` serve and open use `boardserve`, and that changes with D12.
  - `render.go`'s `board.html` and `board-data.js` file mode survives.
  - `RoleBoardServer` is listed in the `runproc` doc and used by `serveopen.go`. Removing it touches older binaries' records (finding 4).

**Tool calls**

- Searched for `RoleBoardServer` and `boardserve.` users: my context lacked who registers and ends the board server.
- Searched for `CategoryConfinement` and the autonomy toggle's lock and `--why`: my context lacked the rules for writing a confinement key and the toggle's side effects.
- Searched `gateslot/pool.go` functions and `farmlisten` `ActiveRuns`: my context lacked how holders are read and what `ActiveRuns` holds.
