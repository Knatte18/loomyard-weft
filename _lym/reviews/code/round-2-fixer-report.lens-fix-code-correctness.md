No findings for lens fix-code-correctness (commit 18c2d61de).

- `go build ./...` is clean.
- No reference to the removed engine `DeriveWarpName` remains. Every other `DeriveWarpName` hit is the core definition and its own test.
- All edited files import `fabriccore`. `clone.go` still uses it, and the fixer's `go vet ./internal/fabricengine` and `lym gate test ./internal/fabricengine ./internal/fabriccore` passed with this change.
- The change is a pure delegate removal with no behaviour change, so no new test was needed.

Tool calls:
1. One `Bash` call ran `git show --stat`, a grep for stray `DeriveWarpName` references, a grep for the `fabriccore` imports, and `go build ./...`. My context lacked the post-commit state of the whole tree.

Throwaway repositories created: none.
