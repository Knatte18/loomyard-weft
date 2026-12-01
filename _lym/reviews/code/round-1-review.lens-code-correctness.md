```yaml
lens: code-correctness
outcome: reported
```

Restating my task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input, including empty, boundary and failing-call cases.

**Per function or branch: the case I ran, and whether it is correct**

`farmwire`
- `Module.CacheFile`:
  - `BurntSushi/toml@v1.2.0` gives `!burnt!sushi/...zip`. Correct.
  - A path `../x`, a version holding `/`, a `!` in the text, or an empty path or version gives false. Correct.
- `IsModuleFile`:
  - `@v/v1.0.0.mod`, which has no module path, gives false. Correct.
  - `x/@v/.mod`, `x/@v/list` and `a/../@v/v.mod` give false. Correct.
  - `x/@v/v1.0.0.ziphash` gives true. Correct.
- `NeededSuffixes` with `GoModOnly` true gives `.mod` only. Correct.

`farmlisten`
- `WorktreeModules`:
  - With no `go.sum` it returns nil. Correct.
  - A `/go.mod` line followed by a hash line of the same version makes `GoModOnly` false. Correct.
  - A blank or CRLF line is skipped or split by `Fields`. Correct.
- `ModuleSource.Archive`:
  - `missing` empty gives size 0, and `Write` writes nothing. Correct.
  - `go env` failing returns the error. Correct.
  - A module the cache lacks runs `go mod download path@ver`. When that fails, the error carries the go command's stderr. When it succeeds but files are still lacking, the error names the modules. Correct.
  - The tar is sized by a dry write that includes the trailer, and `Write` re-checks the length. Correct.
- `ModuleSource.run`: setting `Stderr` alongside `Output()` is allowed, and the spawn and its end are both logged. Correct.

`farmserve` modules
- `missingModules`:
  - An invalid module counts as missing. Correct.
  - A `GoModOnly` module needs only its `.mod`. Correct.
- `receiveModules`:
  - A short stream fails either in the tar reader or at `counted.read != size`. Correct.
  - A padded remainder is drained only within the `LimitReader`. Correct.
  - A file the cache already holds is kept. Correct.
  - A non-module entry is refused, though files already renamed in before it stay installed; that is harmless.
  - A symlink planted in the module cache is followed. **Finding 1.**
- `makeOwnedDirs`: an existing directory, or a create race (`ErrExist`), returns nil. Correct.
- `runSession.layOutTree`: with `ModuleBytes` 0 or negative it skips the module stream. A `receiveModules` error refuses the tree. Correct.
- `answerLease`: `missingModules` runs only on a grant. A grant implies a real root, because the no-root gauge refuses every request, so `c.dialer.root` is non-nil. Correct.

`farmserve` scheduler
- `scheduler.grant` / `grantHeads` / `weigh`:
  - Over the bound with a holder present: the hold is set and no trim runs. Correct.
  - On release with no holders: a trim runs, then the next pass sees `trimmed`, re-measures and grants. Correct.
  - Free space still short after the trim: a busy refusal, and the hold is cleared. Correct.
  - A request arriving during a trim is held with no second trim. Correct.
  - A cancel that empties the queue clears the hold. Correct.
  - A drain refuses ahead of everything else. Correct.
  - A trim that ends with an empty queue leaves `trimmed` set. **Finding 3.**
- `noRoot` gives the same refusal text as before the change. Correct.

`farmserve` trim
- `chooseTrim`:
  - Total ≤ target returns none. Correct.
  - An item in use is skipped. Correct.
  - A stable sort by time keeps ties in input order. Correct.
- `ramRoot.trim`: the target is `((bound<<20)*3)/4` by Go's operator precedence. A removal that fails is logged and not counted as freed. Correct.
- `ramRoot.pressure`:
  - A `freeMB` error is returned. Correct.
  - An error listing the caches gives a warning and no trim. Correct.
  - MB truncation means a cache up to the bound + 1 MB − 1 B is not counted as over. That is negligible.
- `moduleCacheItems`: an extracted `mod@v1` directory is one item. Correct. The `cache/download/<mod>/@v` directory also matches `@`. **Finding 2.**
- `removeItem`:
  - The log is emptied with `Truncate`; it is opened `O_APPEND`, so no sparse growth follows. Correct.
  - A module directory is chmodded top-down, then `RemoveAll`. Correct.
  - A symlink is never followed: `IsDir` is false for it and `RemoveAll` does not follow it. Correct.

`gatecli`
- `farmModules`: a `go.sum` read error becomes a cause and the run stays local. The frame-cap probe differs from the real request only by the digits of zero-valued fields; this repo's `go.sum` holds 96 versions, about 9 KB against 64 KB. Correct.
- `runFarmAttempt`: a `Modules` error returns a fallback, which the caller releases like the other fallback paths. `ModuleBytes` is set before the cap check. `sendTree` writes the modules before the tree. Correct.
- `farmStatus` hold: set only when non-empty. Correct.

**Findings**

1. MEDIUM, design, `internal/farmserve/modules.go` (`receiveModules` / `makeOwnedDirs`, diff 003 lines 160–171 and 176–189).
   - In production the server runs as root and installs module files under the module cache's download directory. The run user owns that directory and writes to it during builds.
   - The install resolves `target := filepath.Join(dir, relative)` with `os.Stat` and `os.Rename`, which follow symlinks. `makeOwnedDirs` then `Lchown`s the directories it creates to the run user.
   - So a run's code can plant a symlink there, for example `cache/download/evil -> /etc`. A later module stream naming `evil/...` then makes root create run-user-owned directories and files outside the RAM root.
   - The tree unpack refuses a path below a symlink (`unpack.go` `writeEntry`). This install path has no such check.

2. LOW, design, `internal/farmserve/trim.go` (`moduleCacheItems`, diff 004 line 190).
   - `strings.Contains(entry.Name(), "@")` also matches the `@v` directory under `cache/download/<module>/`.
   - The whole `@v` directory, every version's `.info`/`.mod`/`.zip`, becomes one item, dated by that directory's mtime. That contradicts the `cacheItems` doc: "each file … of the module cache's downloads" is an item.
   - A trim then evicts every downloaded version of a module at once. The farm's next grant reports them missing again, so the effect heals itself, but the trim is coarser than documented.

3. LOW, design, `internal/farmserve/scheduler.go` (`grant`, diff 003 lines 552–556; `weigh` lines 625–626).
   - After a trim, `trimmed` is set and is cleared only by the next `weigh`.
   - When the queue emptied during the trim, for example by a cancel, no `weigh` runs and the flag stays set.
   - A request arriving later, even much later, with the caches over the bound and free space above the floor, is granted without a hold or trim. Only the grant after it is held.

Throwaway repositories created: none.

Tool calls:
1. `internal/gatecli/farmattempt.go` lines 225–300, `farmchoice.go` lines 40–75, and a grep for `MaxFrameBytes`: to trace the fallback flow after the grant, the start of the placement, and the frame cap the probe guards. The diff showed only hunks.
2. A `go.sum` line count and `connection.go` lines 355–375: to size the module list against the 64 KB frame cap, and to see the cap's other use.
