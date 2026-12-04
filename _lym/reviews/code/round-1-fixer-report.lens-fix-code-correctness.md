```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: I ran each changed branch with a concrete input and checked the added tests against the defects. I found one LOW issue, outside the lens's strict scope. No tool calls were needed.

**Walkthroughs**
- **`errorWord` (`failurereport.go`):**
  - `Foo.cs(3,5): error CS1002: ; expected` matches on `error CS1002:`.
  - `0 Warning(s)`, `1 Error(s)` and `Build failed with 1 error(s)` do not match, since none has a colon after the word or code.
  - `error MSB1009:` matches.
  - The load error `..., error: libunwind-...` matches and stays the last match in its log.
  - `lastErrorLine` therefore returns the compiler error for an MSBuild log.
- **`silent` without the cause term:**
  - A farm run with `Discovered == 0`, causes `["timed out"]` and no failures or output gets `unparsed = [lastErrorLine]`.
  - `reportLines` lists the causes first, then the `case len(run.unparsed) > 0` branch prints the output header and the line.
  - The `len(run.causes) == 0` fallback is skipped correctly.
  - `tierFailedRun`'s signature is unchanged, so its callers still hold.
- **Merged `TestTierFailedRun`:**
  - `tt` is a per-iteration copy, so `tt.result.record.RunDir = module` is safe in parallel subtests.
  - The module row has failures, so it is not silent; `unparsed` stays `["output"]`, and `modulePath` and `moduleDir` resolve to `example.com/m` and `sub`.
  - The rows without a `RunDir` leave `modulePath` and `moduleDir` empty, and the want literals match that.
  - The gate ran it green, and the fixer's red-checks failed the new compiler-error row (error word broken) and the cause row (cause term restored).
- **Provision row (`apt_integration_linux_test.go`):**
  - The floor rows keep `nil` for `wantInstalled`, and `slices.Equal(nil, nil)` holds, matching the old `installed != nil` check.
  - The dotnet row expects `["jq","libunwind8","libicu-dev"]` and an empty cause.
  - The fixer's red-check showed it fails with `request.Packages` (`installed = ["jq"]`).

**Findings**
- **LOW:** the `named` field comment in `internal/farmserve/dial.go:34` now exceeds the 120-character line limit.
  - The text after `// ` is about 137 characters: "named are the packages the caller's last Provision asked for, its language's own included, which the next Hello reports on; mu guards it."
  - The comment lint may flag it. Only the tier0 test run passed; the comments lint was not run.
  - A split at `; mu guards it` onto a second line fixes it.

Out of scope: `TestProvisionRefusesAToolStillBelowTheFloorAfterTheInstall` now also covers a successful install, so its name no longer describes every row. This is a naming issue only.

Throwaway repositories created: none.
