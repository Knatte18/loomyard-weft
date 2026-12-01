```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the goal points of the board entry (code-scope lens).

**Goal points** (the decision record holds no `Added after Discussion` entries):

- **G1:** A hub config maps path globs to a risk level.
- **G2:** The paths a run changed pick its review profile and its gate scope before Finalize.
- **G3:** A change confined to low-risk paths takes the lighter review and the changed packages alone.
- **G4:** A change touching a high-risk path takes the deeper review and the packages that depend on it.

**Per change:**

- **C1:** `gateslot` risk mapping (`RiskConfig`, `RiskOf`, `RiskProfile`, the key constants and key-name helpers, the guard categories, `template.yaml` `risk:`, the `gateslot/doc.go` paragraph). Traces to G1.
  The `matchesPattern` extraction out of `Inert` is forced by C1.
- **C2:** `gatecli` `highRiskChange` and the `ownScope` condition in `computeScope`, plus the `gatecli/doc.go` lines. Traces to G2 and G4 (gate half).
- **C3:** `loomengine.ApplyCodeBudget`, `loomcli/riskbudget.go` `withRiskBudget` and the `wire` call in `wiring.go`. Traces to G2, G3 and G4 (review half).
- **C4:** `docs/overview.md`, `loomcli/doc.go` "Risk budget", `runprofile/doc.go`. Forced by C1–C3.
- **C5:** `TestConfig_RiskOf`, `TestApplyCodeBudget`, the high-risk row in `TestGateTest_Scopes`, `TestWithRiskBudget_FollowsTheTaskChange`. Forced by C1–C3.
- **C6:** the rewrap commit `a7a26bb6a`. Forced, comment layout only.

**Per goal point:**

- **G1:** built by C1.
- **G2:** built by C2 and C3.
- **G3:** the review half is built by C3. The gate half is not built: no change consumes `RiskLow` at the gate (see finding 1).
- **G4:** built by C2 (gate) and C3 (review), partly (see finding 2).

No change traces to nothing; I found no unrequested scope.

**Findings**

1. **MEDIUM** · class `scope` · `internal/gatecli/scope.go:317`
   A low-risk change does not narrow the gate scope to the changed packages alone, so G3's gate half is unbuilt.
   Only `highRiskChange` reaches `computeScope`, and `RiskLow` is never read by gatecli. A low-risk change therefore runs exactly as before. Keys run before Finalize with scope `diff` or `all` still run the dependents or the whole tree: `webster-fix`, `harden-live`, `harden-burler-fix` (diff) and `webster`, `parent-align` (all).
   The board entry says "a change confined to low-risk paths takes … the changed packages alone".
   Evidence: `internal/gatecli/scope.go:317`; `internal/gateslot/template.yaml:32-41` (key scopes); `_lym/discussion/decision-record.md:14`.
   The summary's "Design decisions" restricts this to the own-scope keys on the writer's own say. Per the rubric that section is a claim, not the measuring stick, and the record carries no added entry for it.

2. **MEDIUM** · class `scope` · `internal/loomcli/riskbudget.go:84-90`, `internal/loomengine/caps.go:48-63`
   The rank does not pick the run's review profile. It takes only `loom.code.max_bounces` and `loom.code.hard_max_bounces` from the named profile.
   The rest of the profile's Code-Review block is dropped silently, though it also sets review depth: `reviewer_fan: ""` (a solo round) and `reviewer_model`. The block's other modules are dropped too, such as `sampler: {code_review: true}`.
   The board entry says the changed paths "pick its review profile" and the deeper or lighter review follows.
   Evidence: `internal/runprofile/template.yaml:28-93` (`speed` and `docs` blocks carry `reviewer_fan: ""`, every darn block carries `reviewer_model`, the light/solid/wide sampler blocks carry `sampler.code_review`); `internal/loomengine/caps.go:48-63` reads only the two bounce leaves.
   The narrowing to the bounce budget appears only in the change description's "Design decisions". No `Added after Discussion` entry licenses it.

**Tool calls**

- `grep` of `internal/gateslot/template.yaml` for gate key scopes, and of `_lym/discussion/` for `Added after Discussion`. My context lacked the scopes of the gate keys that run before Finalize, and I needed to confirm the record carries no added entries.

I created no throwaway repositories.
