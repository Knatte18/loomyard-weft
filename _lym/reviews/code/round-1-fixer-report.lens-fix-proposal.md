```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposal behind F1 (remap inside `CardTargetDirs`' `add` closure, applied to every caller), the only finding carried out.

- **LOW**: the changed text is `internal/planparser/targetdirs.go`, the `isFile(dir)` remap in `CardTargetDirs`' `add` closure, as `createdDirs` in `verifypackage.go` now uses it.
  - **Summary:** a plan that replaces an extensionless file with a Go package at the same path can now be refused by `verify-package-missing`.
  - **Case:** `scripts/deploy` is a file on disk. Card 1 deletes `scripts/deploy#`, creates `plan:scripts/deploy#Run`, and has `Verify: go test ./scripts/deploy`.
  - **Trace:** the handle's package unit is `scripts/deploy`. The plan is validated while the file still exists, so `isFile` is true and both targets remap to `scripts`. `createdDirs` no longer holds `scripts/deploy`, and `missingPackageArgs.exists` then fails on `info.IsDir()`, so the check reports the argument as missing.
  - **Before this change:** `createdDirs` listed `scripts/deploy` from the spelling, so the line passed.
  - **Narrowing:** a member ref such as `scripts/deploy#Run` names a package and never the file itself. Applying the remap only to path and self-glyph refs would keep the reviewer's intent without this case. I did not run the case; it comes from reading the code.

I built no other breakage for the merged parent entry in `CardPackages` (`DeleteOnly` with `removedPackage`), or for the estimate and footprint keys.

Tool calls: none. No throwaway repositories created.
