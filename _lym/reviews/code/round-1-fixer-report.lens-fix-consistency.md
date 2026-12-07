```yaml
lens: fix-consistency
outcome: reported
```

Checked the fix-consistency lens: whether the farmlisten and importimpact edits still agree with their sibling docs, rows and twins.

no findings

- `nodeDistRoot`'s reordered checks and their doc agree with its siblings, which list the refusals with no order: `internal/farmlisten/doc.go:32`, `internal/farmlisten/provision.go:69` and `docs/languages.md:114`.
- `dependencyProgram` returning `"npm"` matches its doc line. `dotnetSDKToolchain` returning `""` is correct, since its row name is its program's name. `farmserve` has no `dependencyProgram` twin.
- Nothing outside the moved, renamed or dropped tests refers to them: `TheStreamHoldsNodeAndNpmAlone`, `TestNodeDist_…` and `TestDeriveSeeds`. The toy fixtures dropped from `toyTree` (`lonely.x`, `gone.test.x`) served only the removed rows.
- The new `DeriveSeeds` doc sentence matches the fallback text at `derive.go:124` and the `SeedNamingNothing_Whole` row in pythonimpact.

Tool calls:
1. Grepped the repo for the old test names, the shim and Debian wording, and the node-dist row in `docs/languages.md`. My context lacked the docs and other packages that might cite them.
2. Read the `ToolchainNodeDist` comment in `internal/langtable/langtable.go` and grepped `internal/farmserve` for a dependency-program twin. My context lacked both.

I created no throwaway repositories.
