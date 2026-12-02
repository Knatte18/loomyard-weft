```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (add `shedrun.KeptDirRel()` to `runStateExemptRels`).

No findings.

- The kept directory is committed by `statusCommitPathspec`, which adds `shedrun.KeptDirRel()` when the directory holds a file (`internal/loomcli/wiring.go:132-134`). Exempting it from the clean check therefore does not leave kept data uncommitted, and it mirrors the usage directory, which that function treats the same way (`wiring.go:129-131`).
- The exemption covers only the weft-side check, which is where `_lym` lives, and `Clean` scopes the exempt paths under the anchor (`warpclean.go:29`, `exemptPathspec`). A file outside the exempt state, such as `_lym/plan/plan.md`, still refuses, and the test pins that.
- The test extension would fail without the fix. The fixer's red-check showed this: with the line removed, both anchors failed.
- The doc-comment line says "copies of reports, asks and landing records" and omits the index row. The review names the index row among the kept files. This is wording only and misleads no one, so it is not a finding.

Throwaway repositories created: none.

Tool calls:
1. Read `internal/loomcli/wiring.go` lines 110-145, to confirm the kept directory is committed by the status commit. My context lacked that file's body.
