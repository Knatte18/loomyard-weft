# Card 23 — upkeep-guards-over-the-module

**Create:**
- `plan:cmd/lym#repositoryDirectory` -> `func repositoryDirectory(importPath string) (string, bool)`

**Edit:**
- `cmd/lym#unreachableProductionFunctions`
- `cmd/lym#testSupportPackages`
- `cmd/lym#testOnlyCodeAllowed`
- `cmd/lym#TestCrossCompileLinux`
- `pattern/PATTERN-test-only-code.md`

**After:**
- `2-module-go-mod-guard`
- `7-module-links`
- `8-module-watch`
- `9-module-tree-store-git`
- `15-peerengine-move`

**Intent:** Cover the module with two of the guards that run the `go` command over packages instead of walking files.
The third, the tree-sitter link guard, stays on the root module: the guard on `lymnet/go.mod` already refuses the modules such a link needs.

**Test-only code.** The analysis also loads `github.com/Knatte18/lymnet/...` from the root module, which the replace line resolves,
so a module package no main imports is examined too.
`repositoryDirectory` maps an import path of either module to its directory in the repository, `lymnet/…` for the module,
and reports false for any other path; the roots and the examined functions use it in place of cutting lym's prefix.
It maps through `scankit.NetworkModulePath` and `scankit.NetworkModuleDir`,
and every other path or import path of the module in these two guards is built from them.
`testSupportPackages` gains `lymnet/testkit`.
`testOnlyCodeAllowed` gains one entry per module function that nothing but a test reaches yet, each naming `lymnet-farm-layer` as the part that adds its caller:
`links.Create`; `watch.Watch`, `Watcher.Events`, `Watcher.Close`, `Watcher.forward` and `operationName`; and `gitstore.Run` and `environ`,
each keyed by its `lymnet/internal/…` directory.
Those are temporary entries of the kind the list's comment already defines, and that part removes them.

**Cross-compile.** `TestCrossCompileLinux` runs its build in the root and in `lymnet`, since the root's `./...` holds only the module packages lym imports.

Both are existing `tier1` guards and keep their markers; no new test is added.
`pattern/PATTERN-test-only-code.md` says the rule covers the module.

**ImpactSummary:** Two tier1 guards examine more code; lym's own functions are judged as before.
