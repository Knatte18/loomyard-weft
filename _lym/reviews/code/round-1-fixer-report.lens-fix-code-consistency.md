```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Set checked for F2, the adopt gate key as a repeated literal:
- The non-test search found two gate-key sites: `internal/adoptcli/check.go:51` and `goReadGates` in `internal/gateslot/tiers.go`. Both now use `AdoptGateKey`.
- The other `"adopt"` hits are different concepts: `HoldKindAdopt`, `JunctionAdopt`, `AdoptDirName`, `RoleAdopt`, `ActionAdopt`, a shellguard verb form and the fronttask CLI args.
- `internal/testkit/envkit/envkit.go:376` also writes `"adopt"` as a gate key, in the `fixedGateLists` map. It is not a twin the fix missed. Every neighbouring key there is a plain literal, `"finalize"` included, although `FinalizeGateKey` exists. The map's convention is literals, so the fix leaves it consistent. It is test infrastructure outside the finding's named sites.
- I did not search `_test.go` files for the literal. Test literals do not break the one-constant rule for production code.

Calls made:
1. `git grep` on `envkit.go` for `"adopt": {0, 1}` and `FinalizeGateKey`/`"finalize"`. My context lacked the earlier non-test grep's `envkit.go:376` hit in context. I needed to know whether that hit is a gate key and whether its siblings use constants.

Throwaway repositories created: none.
