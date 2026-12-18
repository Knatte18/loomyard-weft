```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set through the consistency lens, covering F1's set of fragment registration and reference sites and the F2/F4 twins.

No findings.

- **F1 fragment sites:** I searched every reference to `gatefix-fragment-commit-rules` and the `GatefixFragment*` symbols. The new `gatefix-fragment-commit-subject` has all three registration sites the existing fragments have: the embed var in `contracts/stencils/stencils.go`, its registry row, and its row in `contracts/stencils/markers_test.go`. The `jobtexts_test.go` owner row for the phrase "says what the fix repairs" moved to the new fragment, which is the only fragment now holding that phrase.
- **Other includers of commit-rules:** `gatefix-body-darn`, `gatefix-body-guards`, `weaver-body-verify-fix` and `webster-body-verify-fix` still include `gatefix-fragment-commit-rules`. It includes the new fragment, so they render the same subject and trailer text as before.
- **Docs:** `docs/research/one-instruction-per-job.md:253` only says commit-rules "holds the rules for those that commit", which is still true through the include. Nothing there is stale.
- **F2/F4 twins:** both call sites, `fixAndRerun` and `settleLiveFixer`, go through the one helper `appendFixerTreeFindings`, so neither can drift from the other.

Calls made:
1. `grep -rn` for the commit-rules and what-to-leave names across the repo outside `_lym`, `.lym` and `.git`. It lists every registration and reference site of the gatefix fragments, which my context lacked.

No throwaway repositories created.
