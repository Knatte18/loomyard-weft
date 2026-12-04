```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each branch the diff changes in `tmuxTierRefusal` and its test row with concrete inputs.

**Branches and cases run**

- **`tmuxTierRefusal`: refusal returned.** A go hub (tier2 = `go test {test_targets} {args}`), `runAgent`, `--tier 2 --all`, no `--host`. The guard fails at `namesPackage=false`, `HoldsTargets=true`, so the new string comes back. Correct as code. The message text is wrong (finding 1).
- **`tmuxTierRefusal`: same call with `host: farm`.** `host` is never read, so the refusal is identical. That matches the decision to keep refusing farm calls. The fallback reason given in `doc.go` and the comment holds: `placeRun` returns to local slots when `farmBar` bars the run or `runFarm` reports a fallback (`farmroute.go:181-202`). Correct.
- **`tmuxTierRefusal`: call made through a `--gate` key.** `runAgent`, `--gate finalize`, `request.tiers` empty, `uptoGiven=false`. `runsTmuxTier` returns false, so the function returns `""`. `gateKeyRefusal` passes, and on this hub (`_bolt/_lym/config/gate.yaml:66-67`) `finalize` = tiers [0,1,2,4] and `adopt` = tiers [0,1,2], both with scope all. The run therefore covers the whole tmux tier from an agent session. That contradicts the new message's claim that "no agent session starts that" (finding 1).
- **`tmuxTierRefusal`: tier2 command with no targets.** The command `make tmux-tests {args}` fails `HoldsTargets` and returns `""`, so an agent runs the whole tier. The message never appears on this path, so it is no contradiction there. Correct.
- **`tmuxTierRefusal`: `runAgent=false`.** This is any session with no strand name; it returns `""`. Correct as code. The message's "every agent session" leans on the assumption that every agent session carries a strand name; I did not verify that.
- **`Sprintf` arguments.** Two `%d`, both `gateslot.TmuxTier`. Correct.
- **`TestTmuxTierRefusal` row `all_scope_of_the_tier_on_the_farm`.** The expected value is a literal (`wantRefusal`) and the input exercises `host=farm`. Correct.
- **`cappedCall`** (`detachfront.go:258`). Unchanged, and it mirrors the refusal's condition, so a refused call reaches the in-process refusal. Correct.

**Findings**

1. **MEDIUM, design.** Location: `internal/gatecli/run.go:405`, the `tmuxTierRefusal` message.
   - Summary: the refusal says "no agent session starts that, on this machine or the farm", and the way forward says a whole run is the operator's alone. Yet an agent session's `lym gate test --gate finalize` or `--gate adopt` runs the whole tier2 on this hub: `gateKeyRefusal` passes it, and `runsTmuxTier` ignores a key's tiers. So the message misstates what the gate enforces, and it routes an agent to the operator when a call it is allowed to make exists.
   - Evidence: `internal/gatecli/run.go:94-99` (order: `gateKeyRefusal`, then `tmuxTierRefusal`); `run.go:409-411` (`runsTmuxTier` reads only `request.tiers` and `upto`); `run.go:331-361` (`--gate` forbids `--tier` and `--upto`, so `request.tiers` stays empty); `_bolt/_lym/config/gate.yaml:66-67`. The unchanged `internal/gatecli/doc.go` line "A `--gate` key that lists the tier is not refused, since `gate.yaml` sets its scope" sits right after the new doc lines, which state the opposite limit.
   - The same false claim appears in `internal/gatecli/doc.go:156` ("names the operator's own shell", as the one place, via the `run.go` comment at lines 393-395). That copy is the same defect.

No other correctness defect: the diff changes only a string and a comment, and adds one table row.

Tool calls:
1. `sed -n 80,105p internal/gatecli/run.go`: the call site ordering `gateKeyRefusal` and `tmuxTierRefusal` (run.go:94-99), which my context lacked. No throwaway repository was created.
