The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/language-table-gate/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestPlanTierRuns/a_--card_scope_under_the_none_scoper_plans_no_vet_run:
internal/gatecli/tiers_test.go:554: planTierRuns() = ["tier0 card dir=. ./..." "tier1 vet none"]; want ["tier0 card dir=. ./..."]

github.com/Knatte18/loomyard/internal/landingshed.TestToldGeometryInvariant_AllowlistOnly:
internal/landingshed/seam_enforcement_test.go:53: internal/landingshed imports outside its allowlist: finalize.go: github.com/Knatte18/loomyard/internal/langtable
internal/landingshed/seam_enforcement_test.go:53: internal/landingshed imports outside its allowlist: fixcap.go: github.com/Knatte18/loomyard/internal/langtable
internal/landingshed/seam_enforcement_test.go:53: internal/landingshed imports outside its allowlist: mergerecord.go: github.com/Knatte18/loomyard/internal/langtable
internal/landingshed/seam_enforcement_test.go:53: internal/landingshed imports outside its allowlist: parentalign.go: github.com/Knatte18/loomyard/internal/langtable

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
