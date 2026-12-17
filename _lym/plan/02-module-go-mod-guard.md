# Card 2 — module-go-mod-guard

**Create:**
- `plan:internal/testkit/scankit#NetworkModuleDir` -> `const NetworkModuleDir = "lymnet"`
- `plan:internal/testkit/scankit#NetworkModulePath` -> `const NetworkModulePath = "github.com/Knatte18/lymnet"`
- `plan:cmd/lym#networkModuleFailures` -> `func networkModuleFailures(lym, module *modfile.File) []string`
- `plan:cmd/lym#TestNetworkModule_GoModKeepsItsBounds` -> `func TestNetworkModule_GoModKeepsItsBounds(t *testing.T)`

**After:**
- `1-module-and-tier-check`

**Intent:** Hold the module boundary and the shared dependency versions with one guard in `cmd/lym`.

`networkModuleFailures` takes the two parsed `go.mod` files and returns one failure line per break, each naming its fix:
the module's path equals lym's path or lies under it;
the module requires lym's path or a module under it;
the module requires, directly or indirectly, a version other than the one lym's `go.mod` requires, or a module lym does not require;
the module requires `github.com/Knatte18/quarry` or a module under `github.com/tree-sitter/`;
the module's `go` line differs from lym's;
lym's `go.mod` does not require the module at `v0.0.0` or does not replace it with `./lymnet`.
The version break's fix is a `go get` in `lymnet` of that module at lym's version.
`scankit.NetworkModuleDir` and `scankit.NetworkModulePath` are declared here as the module's directory and path for lym's test code.
The function compares the module path with `scankit.NetworkModulePath`
and the replace target with `"./" + scankit.NetworkModuleDir`, never with a literal.
The bound "under" is the path followed by a slash, so `github.com/Knatte18/loomyard2` is not under lym's path.
The quarry and tree-sitter row holds the tree-sitter link rule of `PATTERN-test-speed` for the module:
the link guard lists the root's test binaries alone, and a module that requires neither can link no grammar.

The test is `tier0` and adds under 1 second to one `tier0` run.
One subtest parses both real files with `modfile.Parse` from `scankit.Root`;
the other is a table of parsed fixture pairs, one row per break above and one clean pair.
It carries `//lym:guard` and `//lym:watch go.mod lymnet/go.mod`, so a narrowed gate runs it when either file changes.
