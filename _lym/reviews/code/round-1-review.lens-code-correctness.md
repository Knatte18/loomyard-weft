```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether the result is correct**

- **`rerootTarget`**, run dir `&lt;root&gt;/services/api`:
  - `./services/api` gives `.` and `./services/api/...` gives `./...`. Correct: `rel == "."` skips the `./` prefix, and the wildcard adds `/...`.
  - `services/api` (no `./`) gives `.`; `./services/api/handlers/` (trailing slash) gives `./handlers`. Correct, because `Join` cleans the path.
  - `./...` cuts to named `.`, which exists in the run dir, so it comes back as typed. Correct.
  - A bare `...` cuts nothing and names no path in either place, so it comes back as typed. Correct.
  - An empty target joins to the run dir itself, which exists, so it comes back as typed. Correct.
  - A bare word `foo` that exists only at the root gives rel `../../foo`. `filepath.IsLocal` is false, so it comes back as typed. Correct.
  - `../x` and `./services/api/../web` give rels that are not local, so they come back as typed. Correct.
  - A path present in both places: the run dir wins, as typed. Correct.
  - An absolute path comes back as typed. Correct.
  - A tier dir of `""` or `.` makes the run dir the root, so both existence checks stat the same path and the target never changes. Correct.
  - A run dir that does not exist has no root path below it, so the target comes back as typed. Correct.
  - Windows `.\services\api\...`: `ToSlash` gives `./services/api/...`, the `./` test runs on the slash form, and `FromSlash` is used for the joins. The output is slash form, which go accepts. Correct.
  - An import path or a pytest `file::test` names no path, so it comes back as typed. Correct, and the change description documents this limit.
  - `os.Stat` fails with a permission error: the path reads as missing, so the target comes back as typed. Acceptable.
- **`testRequest.targetsIn`**:
  - With `-C`, it returns `r.targets` unchanged. Correct.
  - Without `-C`, it builds a new slice, so `request.targets` is never mutated. Correct.
- **`withRerootedTargets`**:
  - `range` copies each `tierRun`, but `run.invocations` shares its backing array with `plan[i]`, so the in-place write reaches the plan as intended. Correct.
  - `scopeInvocations` builds a fresh slice for each tier and the code replaces the `targets` field rather than its elements, so no state shared with `request.targets` or another tier is changed. Correct.
  - Guard, vet and marked runs are skipped by `scopeForm`, as are runs whose command lacks `{targets}`. Correct.
  - With `-C`, `slices.Equal` is true, so no stderr line is printed. Correct.
  - Targets `["./handlers", "./services/api/x"]` in run dir `services/api`: the line says `./handlers ./services/api/x names nothing`, but `./handlers` exists in the run dir. **Wrong message** (finding 1).
- **`runTest` call site**: rerooting runs once, after `planTierRuns` and before green subtraction, the budget, the farm and the run. The refusal at `tiers.go:238` and `tierSite` still show the typed targets. Correct.
- **`markedScope`**:
  - With `-C`, targets stay as typed. Correct.
  - Tier0 dir `sub` with `./sub/held` becomes `./held`, which matches marked dir `held`. Correct; the new test pins this.
  - The rewrite is local to `markedScope`'s copy of `request`, so the caller's request is untouched. Correct.
  - No reroot line is printed on this path, and `narrowedLine` names the rerooted forms, not the typed ones. **Message gap** (finding 2).
- **`targetsReach`**: `packagesOutside` now compares rerooted targets in tier0's dir with module-relative packages, so a root-typed package the call names is no longer vetted twice. Rerooting happens once, from the typed form. Correct.

**Findings**

1. **LOW, design**, `internal/gatecli/targetpath.go:28-29` (`withRerootedTargets`)
   - The stderr line always renders the whole typed list as "names nothing".
   - When only some targets are rerooted, it falsely says that a target which exists in the tier's dir (such as `./handlers`) names nothing.
   - It also presents targets left as typed as if they had been read from the worktree root.
   - The line should name only the targets that changed.
   - Evidence: `targetpath.go:24-31`; `rerootTarget` keeps a target that exists in the run dir (`targetpath.go:58-60`).
2. **LOW, design**, `internal/gatecli/only.go:94` (`markedScope`)
   - A `--gate` key of scope marked rereads root-typed targets silently: `withRerootedTargets` skips `scopeMarked` runs, so no line names the reroot.
   - `narrowedLine` (`only.go:138`) then echoes the rerooted forms (`./held`) where the caller typed `./sub/held`.
   - `stepsdoc.go`'s new line says the path "is read from the worktree root, as for a listed run". `doc.go` gives the listed run a stderr line.
   - Evidence: `only.go:94,120-121,138`; `targetpath.go:21`.

Tool calls: none; my inherited context held every definition the traces needed. I created no throwaway repository.
