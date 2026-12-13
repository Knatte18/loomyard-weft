```yaml
lens: fix-way-forward
outcome: reported
```

Task: check, through the fix-way-forward lens, that every next step, row or test the F16 fix added can be carried out and leads somewhere that makes progress.

**LOW — the guard's failure message points to a fix that no longer clears the new delete token**

- **Changed text:** D4, `_lym/discussion/decision-record.md`, the added sentences: "The new delete token is checked in every scanned file, the whole-file allowlisted ones included, ahead of the allowlist's early return in `TestNoDestructiveBypass_FabricengineProductionSource`, so housekeeping's token row is the token's only exemption."
- **Summary:** With this order, a whole-file `destructiveGuardAllowlist` row no longer exempts a file from the new token. The guard's failure message still tells the author to add such a row, and doing so would not clear a hit on the new delete token. D4 does not say the message changes for that token.
- **Evidence:** The message at `cmd/lym/destructiveguard_test.go:224` reads "...or add a destructiveGuardAllowlist entry in cmd/lym/destructiveguard_test.go with a reason if this is a new audited exemption". Under the fixed D4, only a token-scoped row clears the new token.
- **Proposed change:** In D4, add that the failure for the new token names a token-scoped row as the exemption, not a whole-file entry.

The other changes check out:
- **Criterion at line 187:** it can be carried out. It needs a test with the new token in an allowlisted file such as `boltsquash.go`, and the reordered check makes that test fail.
- **PATTERN-fabric-boundary bullet:** it can be reached by a review step.

Tool calls: none; my context already held the changed record and the guard file. Throwaway repositories: none created.
