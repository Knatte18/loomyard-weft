```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked every pair of the record's decisions that share state, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D3 `drift defer` row × D7 caller strand name in the child: **broken**
- D3 `loom resume` row × D7 caller strand name in the child: **broken**
- D2 caller text in argv × D3 flag table "refused before anything runs": **broken**
- D1 local admission × D2 placement by kernel credentials and pane: **broken** (LOW)
- D2 placement × D7 strand name set to the placed name: held
- D4 Confinement ranking × D5 one-write exception (`tenting=true`): held, since raising is allowed
- D4 × D5 in state n/a (exception admitted, every other write refused): held
- D3 `--layer default` only × D4 key rules: held
- D5 prime tenting state × D3 task-worktree rows (`loom resume`): held, because `ValidateWorktree` refuses Confinement keys in a worktree layer
- D6 path × D2 caller text: held
- D6 × D7 output cap: held
- D6 × D5 (reads pass whatever the state): held
- D7 keep-warm failure × each write row's named read (`tender status`, `drift status`, `loom status`, `config --print`, `board get`): held
- D7 daemon stop ends its children × `loom resume`'s detached driver: held, since the double-forked driver is meant to outlive the child
- Constraint `runsettings.go` × D3 `board upsert`: held
- Constraint `hubwide.go` × D4 `creel` refusal: held
- Acceptance criteria × D1, D3, D4, D5 (tier 0 table rows match the rules): held
- Acceptance criteria × D3 `drift defer` and `loom resume`: **broken**, because no criterion drives either row, so the two breaks above go uncaught

**Findings**

1. **BLOCKING · design** — `decision-record.md` D3 (Writes, `drift defer` row) × D7
   - D3 admits `drift defer <slug>` and says the verbs' own guards still run in the child. D7 sets the child's strand name to the placed caller, which is a task strand of the owning hub.
   - `drift defer` runs `checkParentCaller`. That check passes only an empty name or an orch on the run's chain or its parent, so every brokered `drift defer` is refused.
   - Nothing in D3 or D7 lifts that check for a sandbox-owner run, as commit `e1fe472e8` did for tender. The row the entry asks for is dead.
   - Fix: either D3 extends drift's caller check with the `sandboxhub.RunMayWrite` permit, or the row is dropped. Add a smoke or table case for it.
   - Evidence: `internal/driftcli/amend.go:112-150` (`callerBy` and `checkParentCaller`), `internal/driftcli/doc.go:45-50`.

2. **MEDIUM · design** — `decision-record.md` D3 (`loom resume` row) × D7
   - D7 puts the caller's `LYM_STRAND_NAME` in the child's environment.
   - `loom resume` on a halted run starts `lym loom drive` through `spawnDetachedDrive`. That `exec.Command` sets no `Env`, so the sandbox run's long-lived driver inherits a strand name that names a task strand of another hub.
   - Every strand-name-keyed decision the driver makes then reads the foreign caller: run-agent board guards, `KeepWarm`, code-run account resolution in `CodeRunConfinement`, and hub events.
   - D3 says the relaunch runs "through the sandbox's own reed, under the sandbox's own tent policy". It is in fact a detached exec that carries D7's environment, and neither Decision bounds it.
   - Fix: D7 or D3 states that the runner clears the strand name for verbs that spawn long-lived processes, or that `spawnDetachedDrive` scrubs it. Correct D3's "through the sandbox's own reed".
   - Evidence: `internal/loomcli/drivewiring.go:505-530`, `internal/shuttleengine/tenter.go:52-53` (account from `StrandNameEnv`), `internal/boardengine/taskguard.go:17,59`.

3. **MEDIUM · design** — `decision-record.md` D2 Bound × D3 flag table
   - D3 says a flag the row does not declare is refused before anything runs.
   - D2 puts the caller's positional payload into the child's argv after the fixed verb path and leaves parsing to the verb. A payload or slug that opens with `-` is then parsed by cobra as a flag and passes the flag table unchecked.
   - Example: `board` has a hidden persistent `--board-path` that redirects which board the verb writes.
   - Fix: D2 states that the host puts `--` before the positionals, or refuses a payload that opens with `-`. Add a tier 0 row for it.
   - Evidence: `internal/boardcli/cli.go:147-148`.

4. **LOW · consistency** — `decision-record.md` D1 × D2
   - D1 says that outside a tent `lym sandbox` "judges the request with the same admission as the host".
   - D2's admission places the caller by kernel credentials and pane identity in the daemon. Outside a tent the CLI has only its environment strand name, so the two admissions differ.
   - Fix: D1 states that outside a tent the admission reads the environment strand name, as today's guards do, and is no boundary there.
   - Evidence: `internal/strandbroker/place.go:15-39`, `internal/sandboxhub/sandboxhub.go:10-11`.

**Tool calls**
- One grep of `boardcli` and `cmd/lym/main.go` for `board-path` and the flag parsing mode, to ground finding 3; the manifest did not hold the board command's flags.

I created no throwaway repository.
