```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each changed branch on a concrete case and found one defect.

**List (function or branch, case, result)**

| Function or branch | Case run | Result |
|---|---|---|
| `filelock.Acquire`, `TryAcquire`, `AcquireShared`, `Release` | missing directory, held lock | correct |
| `records.ReadJSON` | no file, no lock directory, undecodable file | correct; no caller of a moved reader tests `state.ErrDecode` |
| `records.WriteJSON`, `UpdateJSON`, `writeUnlocked`, `keepUnknown` | unreadable old file, invalid JSON, mutate error | correct, matches `state` |
| `records.WriteFile` | key, manifest, policy and script modes; rename failure | correct |
| `tempdir.Make`, `NewRun`, `openRoot`, `sweep`, `removeTree` | empty base, nested `TMPDIR`, mode 0755 root, held lock, read-only tree | correct |
| `links.Create`, `Copy` | occupied path, dangling source | correct |
| `watch.Watch`, `Close`, `forward` | missing directory, double close, unread event at close | correct |
| `spawn.Command`, `Run`, `IsBusy`, `gitstore.Run` | unset logger, failing process, inherited `GIT_DIR` | correct |
| `testmain.run`, `setEnv`, `killLeftovers`, `holdsPath` | positional argument, left process, prefix-named directory | correct |
| `tiercheck.Require` | unset, `2-0`, `-1` | correct |
| `netstate`, `lymrelease.UserDirs`, `peerengine.UserDirs` | no state directory | correct |
| `lymrelease.installParts` `TempDir` | `TempDir` error; every production `Machine` that installs sets it | correct |
| `RunProbe`, `shellQuote`, `writePolicy`, `writeSetupScript` | busy binary, quote in path, absent policy directory | correct |
| `worktreeModules` | no `go.mod`, no `go.sum`, version in two files | correct |
| `NestedModules` | replace outside the root, target without `go.mod`, unparsable file | correct |
| `listPackages`, `impactedFor`, `moduleTargets` | nested `go.sum` change, nested root package, root `.` | correct |
| `RequiredTier` | both kit imports, neither | correct |
| `nestedModuleDirs`, `splitNestedTargets`, `holdingModule` | `./...`, `./nested/...`, absolute path, tier dir `sub` | correct |
| `scopeInvocations`, `withRerootedTargets` | nested-only targets, same directory name in both modules | correct |
| `allTargetsOf`, `wholeBase`, `carriesOverInert`, `recordPass`, `coversAllTargets` | nested invocation with no test of the tier (still recorded whole), uncovered key | correct |
| `importersOf`, fed by the new per-module derived targets | changed `lymnet/peerengine` under a scope-own key | **wrong**, finding 1 |

**Findings**

1. **MEDIUM, design.** Location: `internal/gatecli/changereach.go:56` (`importersOf`), fed from `internal/gatecli/scope.go:422-437` and `scope.go:365-366`.
   - **Summary:** the vet run that compiles a changed package's importers misses every root-module importer of a changed `lymnet` package.
   - **Case:** a `--gate` key of scope own, after an exported signature change in `lymnet/peerengine`.
     - `DeriveChangedTargets` returns `{lymnet: ./peerengine}`.
     - `importersOf` calls `DependentPackages(<root>/lymnet, ["./peerengine"])`, which lists the `lymnet` module alone.
     - `gatecli`, `peercli`, `farmserve` and `cmd/lym` are therefore never vet-compiled, and the call can pass while the root module no longer builds.
     - The `--gate card` path (`sc.importers = importersOf(ctx, root, own, ...)`) fails the same way.
   - **Regression:** before the move these packages were in the root module, so their importers were compiled.
   - **Scope of the fix:** plan card 17 says `DependentPackages` stays inside one module (`_lym/plan/17-nested-modules-in-impactset.md:44`), so the fix belongs in `importersOf`. It could list importers over the root graph for a nested module's packages.
   - **Related, plan-stated:** `cardDependents` (`changereach.go:30`) has the same one-module bound, so the batch key also runs no root test that depends on a `lymnet` card.
   - **Evidence:** `changereach.go:45-70`, `impactset/dependents.go:20-22`.

**Tool calls**

1. `policy.go`, a grep for `lymrelease.Machine{`, `state.Err*` and `shell` `Quote`: the manifest lacked `writePolicy`'s directory check, the full list of `Machine` builders and the old quoting.
2. `targetpath.go`: rerooting runs after the new nested split and was not in the manifest.
3. A grep of `tierrun.go` for the no-command path: needed to see whether an empty nested invocation is recorded.
4. A grep of plan cards 17 and 18 for dependents: the cards were not in the manifest, and they decide whether the finding is against the answer key.
5. `tierrun.go` `noTestNotice` and the `recordPass` caller: needed to see which invocations get recorded.
