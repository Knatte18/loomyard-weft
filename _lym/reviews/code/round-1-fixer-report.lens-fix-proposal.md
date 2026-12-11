```yaml
lens: fix-proposal
outcome: reported
```

No findings. F2 is the only finding fixed as proposed, and I couldn't build a case where the change is wrong.

- **Builds:** the restored constant sits in `gateslot`, and `adoptcli/check.go` already imported `gateslot`, so it adds no import. `checkGateKey = gateslot.AdoptGateKey` is a constant expression, so it is legal inside the `const` block. The fixer's `go build` and `go vet` of both packages passed.
- **Nothing refers to the old constant:** no test or testkit file references `AdoptGateKey`, so no caller is left broken.
- **Remaining `"adopt"` literals:** the ones in test and testkit files are fixture data for gate configs (`config_test.go:84`, `envkit.go:376`, `scopes_integration_test.go`) or expected record values (`check_test.go:115`). They are fixtures, not production key sites, and the review's rule targets the production literals it named. Using the constant in those tests would be an improvement the review did not ask for.
- **Other `"adopt"` literals** in non-test code (`HoldKindAdopt`, `JunctionAdopt`, `RoleAdopt`, `ActionAdopt`, `AdoptDirName`) name other concepts, not the gate key.

Throwaway repositories created: none.

Tool calls:
1. `git grep -E 'AdoptGateKey|"adopt"'` over `*_test.go` and `internal/testkit`: my context held only the non-test grep, so I needed it to check for stale test references and twin literals.
