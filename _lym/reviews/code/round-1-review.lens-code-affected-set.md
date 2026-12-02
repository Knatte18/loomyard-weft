```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change in the diff forces outside the lines it touches.

**Per change: the affected set, and whether the diff covers it**

1. **`ApplyCodeBudget` replaced by `ApplyCodeProfile(dirs, cfg, settings)`** (`internal/loomengine/codeprofile.go`, `caps.go`)
   - Callers: `internal/loomcli/riskbudget.go:86,94` — covered.
   - Test: `internal/loomengine/config_test.go` `TestApplyCodeProfile` — covered.
   - No reference to `ApplyCodeBudget` is left in any `.go`, `.md` or `.yaml` file (repo grep) — covered.
   - The `caps.go` header still says only what remains in the file — covered.
2. **What a risk-selected profile lays: from budget only to every `loom.code` key**
   - `internal/gateslot/template.yaml:59` comment — covered.
   - `internal/gateslot/config.go` and `keynames.go` profile key comments — covered.
   - `internal/loomcli/doc.go:352-357,370` — partly covered; lines 362–366 still say "budget" (F2).
   - `internal/loomcli/riskbudget.go` doc and logs — covered.
   - `internal/gateslot/doc.go:145` — neutral, still holds.
   - `internal/runprofile/doc.go:18-20` — not covered (F1).
   - The shipped profiles in `internal/runprofile/template.yaml` (`speed` and `wide` blocks hold `reviewer_model` and `reviewer_fan`) are now laid on risk-ranked runs, and no reinterpretation ships (F3).
   - `internal/loomcli/riskbudget_integration_test.go` asserts the budget only and is still true — no stale assertion.
3. **The new error path of `ApplyCodeProfile`**, and the message shape `config key profiles.<n>.<r>.loom.code.<leaf>…`
   - `riskbudget_integration_test.go:100` asserts the `profiles.bad.darn.loom.code.max_bounces` prefix, and `codeKeyPath` keeps that shape — covered.
   - The path is rendered outside the key-name helper (F4).
4. **Key names in the new comments and messages**
   - The `template.yaml` comment names loom keys by bare leaf (F5).
5. **Commit messages**
   - The `Root-Cause:` trailer on 9ecfa1341 names the defect the diff removes: only the budget leaves were read — holds.
   - d7986a819 and 93f9fd76a are comment rewraps and need no trailer.
   - No `Pattern-Departure:` or `Loosened-Check:` trailers are present, and none is needed for a loosened check: the test only gains a row.
6. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
7. **Stencil wording:** the diff changes no stencil, so this does not apply.

**Findings**

- **F1 — MEDIUM, consistency** — `internal/runprofile/doc.go:18-20`
  - The package doc still says a profile picked by risk level contributes only "the Code-Review budget", and that "A loom run reads the budget from the profile each time it needs it".
  - The diff now lays every `loom.code` key of that block, so this package contract is stale.
  - Evidence: `internal/runprofile/doc.go:18-20`; `internal/loomengine/codeprofile.go` `ApplyCodeProfile`.
- **F2 — LOW, consistency** — `internal/loomcli/doc.go:362-366`
  - The Risk budget section the diff edits still says the risk level "sets the budget of the steps that follow it".
  - It also says a `lym loom run` "keeps the budget it wired", an unreadable change "keeps the run's own budget", and a profile with no block "leaves the run's budget as it is".
  - In each of these the run now takes or keeps every `loom.code` key, not just the budget.
  - Evidence: `internal/loomcli/doc.go:362,363,365,366`, next to the rewritten lines 352–357.
- **F3 — BLOCKING, design (PATTERN-config-layers)** — `internal/loomengine/codeprofile.go` `ApplyCodeProfile` and `internal/loomcli/riskbudget.go:86`
  - The diff changes what the hub values `gate.risk.high_profile` and `gate.risk.low_profile` mean: from "the profile whose bounce budget a run takes" to "the profile whose every `loom.code` key a run takes".
  - This bites existing hubs: the shipped `speed` and `wide` profiles already carry `reviewer_model: "opus[medium]"` and `reviewer_fan: ""` in their `darn` and `tapestry` blocks.
  - So a hub that set a risk profile silently starts laying those keys on risk-ranked runs.
  - PATTERN-config-layers requires a meaning change to ship a `configreg.Reinterpretation` on the module, run by `hubreconcile`, that rewrites the value to its old meaning or flags it with a way forward. The diff ships none.
  - Evidence: `pattern/PATTERN-config-layers.md:3,177`; `internal/runprofile/template.yaml:28,31,36,83`.
- **F4 — BLOCKING, design (PATTERN-config-key-names)** — `internal/loomengine/codeprofile.go:51-53` `codeKeyPath`
  - The new code renders the key name `loom.code.<leaf>` with `fmt.Sprintf("%s.%s.%s", loomModule, areaCode, leaf)` rather than through `configengine`'s one key-name helper.
  - The rule wants something like `FullKeyName(segmentKey(areaCode, leaf))`, which wraps `configengine.KeyName`.
  - The paths that use it (`ApplyCodeProfile`, `checkLaidCodeModels`, `checkLaidCodeFans`) all put this hand-built name into messages.
  - Evidence: `codeprofile.go:52`; `internal/loomengine/keys.go:35-41,142-144`.
- **F5 — BLOCKING, design (PATTERN-config-key-names)** — `internal/gateslot/template.yaml:59`
  - The rewritten comment names another module's keys by bare leaf: `max_bounces, hard_max_bounces, reviewer_model and reviewer_fan`.
  - The rule asks for a key named in a comment to be in full, as `loom.code.reviewer_model`.
  - The comment it replaced named `loom.code.max_bounces` and `loom.code.hard_max_bounces` in full.
  - Evidence: `internal/gateslot/template.yaml:59`; the base text in the diff, `001-internal-gateslot.diff:41`.

**Tool calls**
- grep for `high_profile`, `low_profile`, `withRiskBudget` and risk-budget wording across `.go`, `.md` and `.yaml` — to find the readers and docs of the changed behaviour, which the manifest lacked.
- Read the `gateslot` `doc.go` risk lines, the head of the risk integration test, and the `pattern/` and spec risk references — to see whether the tests and docs that assert the behaviour are stale.
- Listed `internal/runprofile`, grepped its docs, and read the `speed` and `wide` template blocks — to see what a risk-selected profile now lays.
- Read `runprofile/doc.go:1-30`, the `template.yaml` risk lines and the loomcli doc "budget" lines — to confirm the stale wording.
- Checked for a `loomengine` `doc.go` and read the `caps.go` header — to find any file listing left stale by the move.

I created no throwaway repository.
