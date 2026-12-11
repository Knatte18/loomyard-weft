```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F11 fix (`OldPlaceTokenFiles`, `migrateCredentials`, their callers and the two changed tests).

no findings

I traced these cases:
- **Inside a closed area:** `installAreaSeams` runs for every non-test invocation and installs the token before any tent check. The `ReadDir` `EACCES` then yields the two fixed names with no error, and the probe prints neither unless it opens.
- **Outside an area, unlistable old place:** the move returns nil and `OldPlaceTokenFiles` still returns the error, so the tented start is still refused.
- **Other listing failures:** a missing directory or a non-permission error behaves as before, as does an error from the second listing under the lock.
- **Callers:** every `CredentialDir` caller only receives fewer errors. `OldPlaceTokenFiles` has one non-test caller, `resolveTentCredentials`, which still holds.
- **Tests:** per the parent's red check, both changed tests failed with the two branches removed.

Tool calls:
1. Read `cmd/lym/main.go` around the `installAreaSeams` call site and `Proc.Self` in `internal/areaengine/inside.go`, because my context did not show when the area token gets installed.
