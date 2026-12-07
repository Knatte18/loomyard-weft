```yaml
lens: fix-affected-set
outcome: reported
```

Task: re-run each set-based finding's search (fix-affected-set lens) and check the fix covers every member.

Unchecked findings: none. F1 and F3 are decision-class and the fixer did not act on them. F4 is about one site, not a set.

**F7 — LOW.** The twin in the package doc was not updated.
- **Changed text:** `internal/importimpact/derive.go:99-100`. The `DeriveSeeds` doc now says the fallback calls a seed's name a module.
- **Problem:** the package doc describes the same fallback and still says only `a seed names neither a file nor a name`, with no such note. A reader of the package doc still expects "name" wording, but the code at `internal/importimpact/derive.go:125` prints "module".
- **Evidence:** `internal/importimpact/doc.go:27`. The review gave the premise as "while its own doc says a name", and the package doc is a second member of that set.

**F2:** covered. The only toolchain kinds whose `dependencyProgram` returns "" are dotnet-sdk and the fixed node-dist. dotnet's row name is its program's name. The shipped rows use go-env, dotnet-sdk and uv-python only (`internal/langtable/languages.yaml:33,96,153`).

**F6:** covered. No test outside `provision_test.go` calls `WriteToolchainRoot`. `TestWriteToolchainRoot_APythonInstallCarriesTheUVOnPath` stays separate for its stated `t.Setenv` reason.

**F5:** covered. Each remaining toy row shows something no pythonimpact row shows:
- `ChangedFile` shows tool-path exclusion and the transitive import of a second extension.
- `FileThatSelectsBelow` shows the test-directory suffix.
- `ToolPathsAndReaderDrops` shows the reader's drops.
- `ReaderForcesWhole` shows the "forces a whole run" fallback.
- `NonSourcePath` shows the two-extension "or" join.

No throwaway repositories created.

Tool calls:
- Grepped `internal/langtable` for the shipped rows' toolchain kinds. My context did not show which kinds ship, which F2's set depends on.
- Grepped the repo for the seed-fallback wording. My context lacked the other sites of that wording, which F7's set depends on.
- Grepped `internal` for test calls to `WriteToolchainRoot` outside `provision_test.go`. My context lacked any other stream test files, which F6's set depends on.
