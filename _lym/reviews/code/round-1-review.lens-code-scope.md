```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point in the decision record's `## Goal` and checked for scope findings.

**Decisions.** The record has no `Added after Discussion` entries, so the goal points are the only decisions.

- **G1** (Change ¶1): `darn-write` and `code-burler-fix` run the changed packages alone, without their dependents, as `ownOnly` does for the card key.
  - Built by: C1, C2, C3, C4.
- **G2** (Change ¶1): the dependent packages and the whole tree are left to Finalize's key of scope `all`.
  - Built by: C3. The `finalize` key is unchanged at scope `all`, and its doc text names it.
- **G3** (Change ¶1): the guard step keeps running as it does now.
  - Built by: C1. The guard tests of dependents land in `Guards`.
  - Built by: C3. `computeScope` merges `targets.Guards` as before.
  - Pinned by: C7's new `scopes_integration_test` case.
- **G4** (Change ¶2): how the narrowing is chosen is the run's call.
  - Built by: C2, a new scope value `own`.
- **G5** (Change ¶2): the hub's `gate.yaml` and its documented defaults change with it.
  - Built by: C4, C5, C6.
- **Aim** (a gate call that touches no heavy package runs in well under a minute).
  - No code change maps to it; it is the expected outcome of G1. Neither the summary nor the commits claim a measured figure, so nothing to hold.

**Changes.**

- **C1** `internal/impactset` (`targets.go`, `derive.go`, `doc.go`): `DeriveChangedTargets` and the `changedOnly` path. → G1, G3
- **C2** `internal/gateslot` (`tiers.go` `ScopeOwn`, `config.go` scope switch and refusal wording, `doc.go`): the new value `own`. → G1, G4
- **C3** `internal/gatecli/scope.go` (`withGateScope` case, `computeScope` derive switch and stderr line, doc comments) and `gatecli/doc.go`. → G1, G2, G3
- **C4** `internal/gateslot/template.yaml`: the two keys move to `own`, and the `gate.gates` comment is rewritten. → G1, G5
- **C5** `internal/gateslot/reinterpret.go` `MoveWriterKeysToOwnScope` and its `configreg` registration: rewrites a hub `gate.yaml` from `diff` to `own`. → G5 (the hub's `gate.yaml`, which pins `scope: diff` on both keys at `_bolt/_lym/config/gate.yaml`)
- **C6** `pattern/PATTERN-test-speed.md` gate key table. → G5 (documented defaults)
- **C7** Tests: `targets_test.go` rows, `scopes_integration_test.go` new case, `reinterpret_test.go`. → forced by C1, C3, C5
- **C8** Test fixtures follow the template:
  - `config_test.go` `templateDefaults` and the unknown-scope wording, forced by C2 and C4.
  - `landingdeps_verify_test.go` and `wiring_darn_test.go` replacer strings, forced by C4. Each replacer has to match the new template text.
  - The `scopes_integration_test.go` cases moved from `darn-write` to `pr-review`, forced by C4. They pin scope `diff`, which `darn-write` no longer holds.
- **C9** `internal/gatecli/cli.go` long help.
  - The scope sentence adds `own`. → G5
  - The detached-runner sentence goes from "it prints the result once the run ended" to "it then prints the result". → forced by C9's own addition.
    Commit 52c75a134 says "shorten gate test help under its cap". `cmd/lym/clitree_test.go` holds the help-size check, and adding `own` pushed the help over it.
    The shortened sentence keeps its meaning, because the sentence before it already says the call answers done false while the run is still going.

**Unrequested scope:** none. Every hunk traces to a goal point or is forced by one that does.

**Decisions with no change building them:** none.

**Findings:** none from this lens.

Outside my lens: `docs/dotnet-hub.md:131-132` still recommends `darn-write` and `code-burler-fix` at `scope: diff`. Under the dotnet scoper, scope `own` behaves as `diff`, so that is for the affected-set lens and the handler to judge.

Tool calls:
1. `git show --stat 52c75a134` and a grep for a help cap: to find why the detached-runner help sentence changed. The manifest held the hunk but not the commit's files or the cap.
2. `git show 52c75a134 -- internal/gatecli/cli.go` and a grep for the cap test: to see the help text before the shortening and confirm it was forced by the cap.
