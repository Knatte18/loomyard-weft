```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff. I ran each changed function and branch on concrete inputs.

**Per function or branch, the case run, and the result**
- `gateslot.Config.RequireTier0` (`internal/gateslot/tiers.go:438`):
  - `Tiers` nil or empty → nil. Correct.
  - `{tier0}` → nil. Correct.
  - `{tier1}` → `useRefusal(...)`, which renders "gate config: the hub declares tiers but no tier0, …; declare gate.tiers.tier0 with \"lym config gate --set 'tiers.tier0={…}'\"; fix it with \"lym config gate\" from the prime" plus the role clause. `%q` leaves the single quotes as they are, and the command holds no double quote. Correct; the exact-text row in `config_test.go` matches it.
- `gateslot.Tier0SetCommand`: `tiersKey` "tiers" + "." + `tierKey(0)` "tier0" gives `lym config gate --set 'tiers.tier0={command: ..., all_targets: ..., timeout_min: ..., counter: ...}'`. It is the same form as the existing `--set 'tiers.%s={...}'` in `gateslot/runlog.go:384`. Correct.
- `gateslot.Config.Gate`:
  - Zero tiers → returns before `RequireTier0` with the lints-only key, as before.
  - Tiers present without tier0 → `RequireTier0`'s error.
  - A listed tier that is not declared → the old loop, unchanged.
  - Correct; behavior matches the base apart from the refusal text.
- `gatecli.planTierRuns` / `noTier0Refusal` (`internal/gatecli/tiers.go:117`, `:368`):
  - No tier0, zero tiers included → `noTier0Refusal()`. The condition is the same as at the base, and `tierName(0)` = "tier0" = gateslot's `tierKey(0)`.
  - The message names `gate.tiers.tier0` twice, the set command once, and the parent route.
  - Correct.
- `loomcli.preflightGate` (`internal/loomcli/preflightgate.go:18`):
  - Absent hub gate.yaml → `LoadConfig` returns `fmt.Errorf("%w; …", ErrConfigAbsent)` (`gateslot/config.go:316-320`), `errors.Is` matches, and the check returns nil. Correct.
  - Malformed gate.yaml → error returned. Correct.
  - Newer-build error → returned unchanged. Correct.
  - Tiers without tier0 → `RequireTier0` refusal. Correct.
  - Zero tiers → nil. Correct.
- `preflightshed` `gateFailure` / `prefixedFailure` (`preflight.go:195-208`):
  - `Checks.Gate` nil → "", nil, so it stays inert. Correct.
  - Check fails and the context is live → `gateReasonPrefix` + text. Correct.
  - Check fails and the context is cancelled → cancellation error. Correct.
  - Order is batcher, stencils, drift, gate, harden, and the first stuck reason wins. Correct.
- `shedrecipe.preflightEntry`: `env.PreflightGate` is passed into `Checks.Gate`; nil passes through as inert. Correct.
- `loomcli.wire` drift closure: `ConfigDirs(location)` now runs at check time instead of wire time. It runs once per Preflight and gives the same dirs unless the hub layout changes in between. Correct.
- `loomcli.wire` `PreflightGate: preflightGate(fabricengine.ConfigDirs(location))`: the dirs are evaluated at wire time and gate.yaml is read at check time. One edge case, in the finding below.

**Findings**
1. LOW, design, `internal/loomcli/wiring.go:969` (`PreflightGate: preflightGate(fabricengine.ConfigDirs(location))`): the gate check fixes its `configengine.Dirs` at wire time.
   - The same diff moves the drift closure to evaluate `ConfigDirs` at check time (`wiring.go:880`). `hardenPreflight` also evaluates it at each call (`hardenwiring.go:329`).
   - The edge case: the Bolt checkout is not statable at wire time, so `Dirs.Board` is "". `LoadConfig` then looks for the worktree's own gate.yaml, which is absent, returns `ErrConfigAbsent`, and the check passes silently. That is a narrow way for a hub without tier0 to escape the check.
   - Evidence: `fabricengine/junctionnames.go:57-66`, `gateslot/config.go:314-320`, `preflightgate.go:20-23`.

No other correctness findings.

Tool calls:
1. `grep` of `prefixedFailure` in `preflightshed/preflight.go` and of `tierName` in `gatecli/tiers.go`. I needed `prefixedFailure`'s nil and cancel handling and gatecli's tier-name helper; the diff showed only their call sites.

No throwaway repositories were created.
