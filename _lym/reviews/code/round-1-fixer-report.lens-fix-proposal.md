```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out, through the fix-proposal lens.

**1. MEDIUM — F2 `worktreeTree.Toolchain` / `socket.go` refusal: a Go worktree whose own `go` differs from the listener's now never reaches the farm.**
- **Changed text:** `internal/gatecli/farmattempt.go` `worktreeTree.Toolchain` and the new refusal in `internal/farmlisten/socket.go` `serveClient`.
- **Case:**
  - A Go hub has a worktree whose `go.mod` has a `toolchain go1.25.4` line, or a `go` newer than the listener's.
  - With `GOTOOLCHAIN=auto`, `go env GOVERSION` run in that worktree prints the switched version.
  - The listener's `Provision.Toolchain` came from `CallerToolchain` run in the anchor directory.
  - So `named != provisioned`, `serveClient` refuses, and the run falls back to local slots.
  - Before the fix, every Go run used the provisioned toolchain and went to the farm. The proposal turns a Go path that worked into a permanent local fallback, which the review never found broken.
- **Second gap:**
  - `CallerToolchain` runs the `go` on the process's PATH, with no `tree.env`.
  - `tree.program`, the call's own `request.goBinary`, is ignored.
  - The version the run is stamped with can therefore differ from the binary that fetches its modules, and from any `GOTOOLCHAIN` the gate env sets.
- **Evidence:** `goHub.callerToolchain` in `language.go` runs `runToolchain(ctx, dir, "go", ...)`. `worktreeTree.Toolchain` passes only `t.root`, never `t.program` or `t.env`.
- **Narrower alternative:** apply the per-worktree stamp and the refusal to .NET only, where F2's `global.json` premise holds.

**2. MEDIUM — F3 restore check: an unrestored project the build never uses keeps every tier local.**
- **Changed text:** `internal/farmlisten/dependencies.go` `worktreePackages` and `hasCurrentRestore`.
- **Case:**
  - The check covers every `*.csproj`, `*.fsproj` and `*.vbproj` outside `.git`, `node_modules`, `bin` and `testdata`.
  - A sample, template or fixture project in `samples/`, `templates/` or `tests/Fixtures/` that no solution builds is never restored.
  - It has no `obj/project.assets.json`, so `WorktreeDependencies` returns an error.
  - `farmDependencies` turns that into the cause that keeps all of the hub's tiers local. The `testdata` skip covers only one directory name.
- **Second case:** a project with a custom `BaseIntermediateOutputPath` writes its assets file outside `<dir>/obj`. The project always reads as unrestored.
- **Evidence:** `hasCurrentRestore` looks only at `filepath.Join(dir, objDirName, assetsFileName)` and a lock file beside the project.

**3. LOW — F3 mtime rule: an edit to the project file is enough to keep the tier local.**
- **Changed text:** `hasCurrentRestore`, `!assetsInfo.ModTime().Before(projectInfo.ModTime())`.
- **Case:**
  - A whitespace edit, a `touch`, or a branch switch that rewrites an unchanged project file leaves the assets file older.
  - The hub then stays local until a restore runs.
  - A local run restores implicitly, so the next run recovers.
  - The cost is one local run, but the message tells the user to run `dotnet restore` by hand.

**4. LOW — F12 deleted `TestExactVersion`: some `exactVersion` cases are no longer covered.**
- **Changed text:** the `dependencies_test.go` `Differing.Pack` and `Exact.Pack` assets entries replace the deleted table.
- **Case:** `[6.0.36]` (no comma), `[, ]` and a bare `6.0.36` have no row. A regression that accepted a bare or single-bound version as exact would pass, and the package would be named although the global packages folder may not hold that exact version.
- **Evidence:** the assets fixture holds only `[8.0.0, 8.0.0]`, `[6.0.36,6.0.36]`, `[1.0, 2.0)` and `[1.0, 2.0]`.

Tool calls: none. My context already held every file the findings concern in its changed form.
