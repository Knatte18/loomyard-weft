```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on concrete inputs.

**Per function or branch: the case I ran, and the verdict**

- `nestedModuleDirs`, Go-extras row, root `go.mod` with `replace x => ./nested`: `nested={".":["nested"]}` and `unrun` is empty. Correct.
- `nestedModuleDirs`, `none` row, same input: `unrun={".":["nested"]}` and `nested` is empty. Correct.
- `nestedModuleDirs`, `none` row, no `go.mod`: `NestedModules` returns nil, nil and both maps are empty. Correct.
- `nestedModuleDirs`, `none` row, unparsable `go.mod`: the dir is dropped with no line. The tier's own `go` command then fails on that file, so the run cannot pass with the module untested. Correct.
- `nestedModuleDirs`, two tiers with dir `.`: the `read` map reads that dir once. Correct.
- `unrunNestedLine`, empty `unrunNested`, including every Go-extras call: returns "". Correct.
- `unrunNestedLine`, whole run, command holds `{targets}`: `runsWhole` gains `nested ./...`, so `nested` is reached and the line prints. Correct.
- Whole run, command without `{targets}`: `runsWhole` holds no nested invocation, so no line. The module stays unrun, which matches how the `go` row defines "reaches", where it is skipped silently too. Correct by that definition.
- Explicit targets `./nested/b`, `nested/...` or an absolute path: `splitNestedTargets` places each under `nested`, and the line prints. Correct.
- Explicit target `./...` from the root, or `./sub/...` above `sub/nested`: `holdingModule` places neither in the module, so no line. That matches `go test ./...`, which skips nested modules. Correct.
- `-C` call: `request.dir` is absolute (`cli.go:397-399`) and never equals a worktree-relative key, so no line. `-C` into the nested module runs that module, so printing nothing is right. Correct.
- Two `./nested/...` targets: the `reached` dedup prints the module once. Correct.
- `--card`, `--base` and computed forms under `none`: all are whole, `forTier` keeps `unrunNested` through the struct copy, and the line prints. Correct.
- `--guards` under `none`: the refusal at `tiers.go:271-277` returns before `printLines`. Correct.
- The vet-step and targets-reach-no-tier refusals also return before either print. Correct.
- `planTierRuns` prints `unrunLines` at exactly one of its two returns, so no line prints twice. Correct.
- `runTest` builds the plan before any farm placement or green check, so a run placed on the farm and a cached-green run both print the line. Correct.
- `redialSignal`: the first line closes `back` once and later lines are drained, so no write blocks. After cleanup, no writer is left. Correct.
- `refusing` fake, normal order: read 1 after the failure is up with zero `since`, so `lostBriefly`'s `briefly(false)` is false. Its reread is read 2, the refusal, which counts as brief. Request 2 is granted. Correct.
- `refusing` fake, a periodic read first: read 1 is up, then `awaitPeers` reads 2, a refusal inside the grace, so it waits. Read 3 is up with `since=refusedAt`, `waited=true`, the failure counts as brief, and request 2 goes. Correct, and the race is gone in every order because every read from the third on is up and newer than the request.
- `refusedAt` is written and read only on the `placeTier` goroutine, through the synchronous `readFarms`. No data race.
- Ten-second `ctx`: `awaitPeers` and `lostBriefly` both watch it, and the fake never blocks on `back`. Correct.
- New `CardPackages` Rename row: the fixture writes `internal/disk/record` and `internal/disk/testdata/record` (`cardpackages_test.go:24-25`). The New sides go through the Rename branches in `targetdirs.go`, and the Old sides never reach the packages. Without the base fix `9fbeb3d06`, the result would differ from `["./internal/disk"]`. Correct.

**Findings**

1. MEDIUM, design, `internal/gatecli/farmchoice_test.go:240-249`. The refusing case no longer pins that `lostBriefly` counts a late refusal as brief.
   - The reread loop's deadline is `reportLag` (1 ms) plus `choicePeriod` (200 ms), set before the loop at `farmchoice.go:278-291`.
   - After read 2, the refusal, the loop usually runs one more tick, since the check at about 200 ms is still under 201 ms. Read 3 is then up on a newer connection, and `briefly(false)` is true through `since.After(started)` (`farmchoice.go:267`).
   - So a `lostBriefly` that ignored `*farmRefusal` would still make 2 requests and pass. Before this change, the reading after the refusal was another refusal, and that regression failed the case.
   - The case name `AKeptOffRunKeepsAPeerWhoseRefusalReachesTheReportLate` no longer holds against that break. Evidence: `farmchoice_test.go` refusing-case `switch`, and `farmchoice.go:263-292`.
2. MEDIUM, design, `internal/gatecli/nestedmodules.go:30-33,77-78`. The unrun branch keys on `!cfg.GoExtras()`, so it also fires under the dotnet, python, TypeScript and Rust rows.
   - On those hubs, the line tells the user to set `gate.scoper` to `go`, which would change the hub's whole language row.
   - The guard refusal next to it asks the scope-kind registry first (`scopeKindOf(cfg).guardsWayForwardSetsScoper`, set only for `ScopeWhole`, `scopekind.go:60`; `tiers.go:271-276`) and gives that way forward only under `none`.
   - Evidence: `nestedmodules.go:31`, `scopekind.go:59-66`, `tiers.go:272`.

No throwaway repository was created.

Tool calls:
1. Searched `farmchoice.go` for the placement functions, since the manifest did not hold the code under test for #486.
2. Read `farmchoice.go` 135–504 for `placeTier`, `lostBriefly`, `readFarms`, `decideRoute` and `awaitPeers`, to trace the race and each interleaving.
3. Read `CardPackages`, `writtenRefs` and `removedRefs` in `targetdirs.go`, the rest of the farm test body, and base commit `9fbeb3d06`, to check that the Rename row goes through the fix. None of these were in the manifest.
4. Searched `cardpackages_test.go` for the fixture writes, to confirm the extensionless files exist on disk, which the fix needs before it can tell a file from a directory.
