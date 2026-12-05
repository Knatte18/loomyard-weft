```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points and the added entry that ask for it.

**Decisions**
- **G1 (Goal, Idea ¶1):** check at run start that the hub declares the tiers the gate needs, and fail early naming the config key.
- **G2 (Goal, Idea ¶2):** a run that still meets the refusal is told the key to add and the way forward for an agent that cannot edit hub config.
- **A1 (Added after Discussion, parent, 2026-12-05):**
  - Preflight refuses only a hub that declares tiers but no `gate.tiers.tier0`, naming the `lym config gate --set` command.
  - A zero-tier hub keeps starting runs, and its fixtures stay unchanged.
  - The `lym gate test` refusal is reworded: it names `gate.tiers.tier0` and the set command, and tells a non-prime agent to report status FAILED naming the key to its parent and never run tests another way.

**Per change**
1. **gateslot `RequireTier0`, `Tier0SetCommand`, `Gate` delegating to `RequireTier0`, `doc.go` lines** (`internal/gateslot/tiers.go:435-448`, `:471-472`): traces to A1 and G1, the narrow check and its set command. The changed `Gate` refusal text is forced by the reuse.
2. **loomcli `preflightgate.go` and `PreflightGate:` in `wiring.go:969`**: traces to G1 and A1. It runs for every loom recipe, an absent `gate.yaml` passes, and a zero-tier hub passes.
3. **`wiring.go:880` drift closure folded to one line**: forced by change 2. `cmd/lym/filelength_test.go:48` pins `wiring.go` at 1706, and the file is 1706 lines at both base and HEAD, so the added `PreflightGate` line needed a line removed. The one behaviour difference is that `ConfigDirs` now runs when the check runs, not at wire time, and that check runs once per Preflight. This is a forced edit, not unrequested scope.
4. **preflightshed `Checks.Gate`, `gateReasonPrefix`, `gateFailure`, check order, `doc.go`**: traces to G1 and A1.
5. **shedrecipe `Env.PreflightGate` and the `entries_simple.go` wiring and comment**: forced by changes 2 and 4.
6. **envkit `nilLegal` `PreflightGate`**: forced by change 5.
7. **gatecli `noTier0Refusal` and the `doc.go` lines** (`internal/gatecli/tiers.go:364-374`): traces to G2 and A1, the reworded refusal. It names `gate.tiers.tier0` and the set command, and gives the non-prime route: "reports status: FAILED naming gate.tiers.tier0 to its parent and runs no test any other way".
8. **Tests**: forced by changes 1, 2, 4 and 7. These are `config_test.go` (TierUse rows and the `RequireTier0` table), `wiring_test.go` (new subtest), `preflight_test.go` (two rows), `tiers_test.go` (exact row) and the `test_integration_test.go` row.
   - The integration row "a hub with no tier" changes only its expected strings; its fixture is unchanged (`test_integration_test.go:2229-2238`).
   - No zero-tier fixture is changed anywhere in the diff.

**Per decision**
- **G1**: built by changes 1, 2 and 4, narrowed by A1. The refusal names the key through `tierKeyName` (`tiers.go:441`).
- **G2**: built by change 7.
- **A1**: the narrow Preflight refusal comes from changes 1, 2 and 4, and its set command from `Tier0SetCommand`. Zero-tier hubs are left alone: `RequireTier0` passes when `len(c.Tiers) == 0` (`tiers.go:439`), and no fixture changed. The reworded `lym gate test` refusal is change 7.

**Findings**: none. Every change traces to a decision or is forced by a traced change, and every decision is built.

Tool calls: none. No throwaway repositories created.
