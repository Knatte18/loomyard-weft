```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenged the reviewer's proposals for F1–F4, which the fixer applied as proposed.

**Finding 1 — LOW**
- Changed text: `internal/gatecli/detachfront.go`, `endStrayLine`, guard `facts.RequestRead && facts.Verb == verbCardVerify` (F2).
- Summary: the card-verify-only rule now lives in two places, the shell guard and `gatecore.EndsStrayLine`.
- Evidence:
  - `EndsStrayLine` still holds the `ATestRunHasNoLineToEnd` row.
  - If gatecore later lets another verb end a stray line, this guard keeps that verb's process and line files unread, and `EndsStrayLine` never sees them. No test catches that.
  - No wrong behavior today. A non-card-verify run left `RunnerLive` and `LineRecorded` false, so `EndsStrayLine` already returned false and the guard only drops reads. I found no case where the proposal is wrong now.

**Other findings: none**
- F1 (restored live steps):
  - The env-module step's cleanup removes `ConfigFile(board, "env")` and `MachineFile(board, "env")` at the end of the step. A grep of `internal/hubforge/*.go` for env files found no seed of one, so the cleanup deletes nothing a hub starts with.
  - The `cmd/lym` cleanup uses `os.Remove`, which only removes empty directories, so it cannot take a pre-existing non-empty `cmd`.
  - The steps passed green, and each failed under a break of its covered code.
- F3 and F4: both passed green and failed under a break. Their rows still carry the dropped assertions: the `PhaseText` rows `state+tier+line` and `all empty` now sit in `TestDecideGoing`, and `StatusWaits` defaults the host to the machine.

**Tool calls (1 of 6)**
- `grep` over `internal/hubforge/*.go` for env config files, to check whether a hub starts with an env module file that the new cleanup would delete; my context did not show hubforge.

No throwaway repositories created.
