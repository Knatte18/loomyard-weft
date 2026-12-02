```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the goal point it builds and found nothing to report.

**Decisions.** The answer key is the decision record alone. Its two goal points are below; the record has no `Added after Discussion` entries.
- **G1.** The rank lays the whole `loom.code` block of the profile. This includes renaming `ApplyCodeBudget`, extending an existing broad test to cover `reviewer_model` and `reviewer_fan`, and updating the `template.yaml` risk comment and the `loomcli` `doc.go` Risk budget paragraph.
- **G2.** The F16 and F17 pattern gaps: name the segment once as `codeReviewSegment` and use it at both sites, and add `gateslot.RiskKey` and `RiskKeyName` so both keys render through the key-name helpers.

**Per change:**
- **C1: G1.** The new `internal/loomengine/codeprofile.go` defines `ApplyCodeProfile`, which lays every `code` key and checks bounce counts, unknown keys, model-specs and fans. `ApplyCodeBudget`, `codeBudgetValue` and the leaf constants move out of `internal/loomengine/caps.go`. The value checks follow from laying more keys, since the old function already refused an invalid budget value.
- **C2: forced by C1.** `internal/loomcli/riskbudget.go:86` and `:94` now call `ApplyCodeProfile(dirs, …)`, and `dirs` is pulled out at `:87`.
- **C3: forced by C1.** In `riskbudget.go`, the file header, the doc comments of `withHubRiskBudget` and `withRiskBudget`, and three log messages change "budget" to "settings". The comment at `internal/loomcli/wiring.go:136` changes the same way.
- **C4: G1, named explicitly.** The `loomcli` `doc.go` Risk budget paragraph is rewritten.
- **C5: G1, named explicitly.** The risk comment in `internal/gateslot/template.yaml` is rewritten.
- **C6: forced by C1.** The `HighProfile`/`LowProfile` comments in `internal/gateslot/config.go` and the `Risk*ProfileKey` comments in `internal/gateslot/keynames.go` change "budget" to "settings".
- **C7: G1, named explicitly.** In `internal/loomengine/config_test.go`, `TestApplyCodeBudget` is renamed `TestApplyCodeProfile` and gains a row for `reviewer_model` and `reviewer_fan`. It is the existing broad test, not a new one.

**Per decision:**
- **G1** is built by C1 to C7.
- **G2** is built by no change in the range, because the merge base `0cd956d94` already satisfies it:
  - `RiskKey` and `RiskKeyName` exist at base in `internal/gateslot/keynames.go:27-28` and `:65-67`.
  - `codeReviewSegment` is at `internal/loomcli/wiring.go:1501-1502` and is used at base in `internal/loomcli/sharedbootstrap.go:501`.
  - At base, `riskbudget.go:57` renders `gate.risk` through `gateslot.RiskKeyName()`, and `:98` renders the hard-cap key through `loomengine.FullKeyName`.
  - At base, `sharedbootstrap.go` holds no `"Code-Review"` literal.

  The change description says the same. Since the code already does what G2 asks, its having no change in the range is not a scope finding.

**Findings:** none.

**Tool calls:**
1. `git show 0cd956d94` of `internal/loomcli/riskbudget.go` and `internal/loomcli/sharedbootstrap.go`, plus `git log` on both files. My context had only the HEAD greps, so this checked whether the G2 fixes already existed at the merge base.

I created no throwaway repositories.
