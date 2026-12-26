```yaml
lens: code-correctness
outcome: reported
```

Task: review round 1 of `3ef97536832a..HEAD` (commit `da67f8e38`) through the code-correctness lens only.

**No findings.** I worked every case by reading the source and ran no test. The only executable code changed is `TestLeafInvariant_ImportsNothing` in `internal/buildinfo/leaf_enforcement_test.go`; the rest is comments and Markdown.

| Function or branch | Case run | Result |
|---|---|---|
| Import loop, no iterations | Current tree: `buildinfo.go` and `doc.go`, no imports | No error, `scanned` is 2 against a floor of 1, passes. Correct |
| Import loop, standard library | A production file importing `"fmt"` | One `t.Errorf` naming file and path. Correct; the old check let it through, and the stricter rule is intended |
| Import loop, module path | A production file importing a module package | Reported, as before. Correct |
| Import loop, several | Several imports across both files | `t.Errorf` does not stop the walk, so all are reported. Correct |
| File selection, tests | The package's `_test.go` files, which have imports | The zero-value `Prod` filter leaves them out. Correct |
| File selection, build constraints | An import in a `_windows.go` or tagged file | Constraints are not evaluated, so the file is scanned, as before. Correct |
| File selection, subdirectory | A nested package with production files | Now scanned too, because `Shallow` is false. None exists today. Correct |
| `f.AST` failure | A file that does not parse | `t.Fatalf` with the file and the parse error (`scankit.go`, `File.AST`). Correct |
| `scankit.Walk` failure | `internal/buildinfo` missing or unreadable | The collect error reaches `t.Fatalf`. Correct |
| `scankit.RequireFloor` | No production file, `scanned` is 0 | `t.Error` (`scankit.go:425-430`), so no vacuous pass. Correct |
| Shared state | Another test in the binary walks the same files | The test only reads the shared tree, as the `File` contract requires. Correct |
| Comment-only Go changes in six files | No branch to run | The new `stepsdoc.go` tier comment matches `internal/impactset/guards.go:223-299`. Correct |

**Tool calls as the fork (1 of 6):**
- One Bash call read `File.AST`, the file matching and `RequireFloor` in `internal/testkit/scankit/scankit.go`, and listed `internal/buildinfo`. My context lacked the body of `File.AST`, so its parse-failure path was unconfirmed, and it did not firmly show that the package has no subdirectory.

I created no throwaway repository and changed no file.
