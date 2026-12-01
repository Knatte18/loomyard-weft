---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/modules.go#receiveModules
    summary: "The root server installs received module files through paths the run user controls: a symlink a run plants in the module cache's download directory is followed by os.Stat, makeOwnedDirs and os.Rename, so root creates run-user-owned directories and files outside the RAM root."
    fix: "In internal/farmserve/modules.go, make the install unable to leave dir. Open dir with os.OpenRoot (Go 1.26, per go.mod) once per receiveModules call. For each staged file, take relative as now. Walk its parent components with root.Lstat and refuse the stream, naming the path, when a component exists and is not a directory (a symlink included). Create a missing component with root.Mkdir(component, 0o755) and give it to owner with root.Lchown when owner is set, replacing makeOwnedDirs and the os.Stat check. Replace os.Rename with a copy: open the staged file, create the target with root.OpenFile(relative, os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0o644), treat fs.ErrExist as a file the cache already holds and keep it, io.Copy, close, then root.Lchown it when owner is set. Remove ownPath once nothing calls it. Add a tier0 test in package farmserve, a TestReceiveModules table, with a row whose download directory holds a symlink at a module path component pointing to another t.TempDir(): receiveModules returns an error and the symlink's target directory stays empty."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/farmserve/scheduler.go#grantHeads
    summary: "weigh calls root.pressure() under s.mu, and ramRoot.pressure walks every file of the build cache, the prebuilt binaries and the module cache, so every grant pass and release holds the scheduler's lock for a walk of up to the 8192 MB bound's files, blocking request, cancel, release and report meanwhile."
    fix: "In internal/farmserve/scheduler.go, take the measurement out of the lock. In grant, before each grantHeads pass, lock s.mu only to read whether the queue holds a request and no trim runs, unlock, and when it does, call s.root.pressure() outside the lock. Pass the pressure string and error into grantHeads, and from there into weigh in place of its own s.root.pressure() call. weigh keeps its s.trimming and s.trimmed checks under the lock and keeps calling s.root.freeMB(), a single statfs. A pass whose queue was empty when read and filled meanwhile is weighed by the grant of the request that filled it, so no head goes unweighed."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/trim.go#chooseTrim
    summary: "No test pins the trim's target of three quarters of the bound: TestChooseTrim passes its own target, and the tier1 trim test passes whatever the target is, so a wrong trimTargetQuarters or target expression in ramRoot.trim fails nothing."
    fix: "In internal/farmserve/trim.go, change chooseTrim to take the bound in bytes, chooseTrim(items []cacheItem, boundBytes int64), and compute the target inside it as boundBytes * trimTargetQuarters / 4; ramRoot.trim passes r.boundMB << 20 and logs the same target. In internal/farmserve/trim_test.go, replace each row's target with a bound of 80, so the target is the literal 60, and add a row whose items hold 70 bytes over a bound of 80 (under the bound, over the target) with the least recently used 20-byte item chosen. Unverified: that each existing row still fails once the target computation is broken, which the fixer checks by breaking it once."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/modules.go#receiveModules
    summary: "The trust-boundary refusals of receiveModules have no test: a stream entry that is no module file, a stream that ends short of its named length, and a file the cache already holds being kept are all undriven."
    fix: "In the tier0 TestReceiveModules table F1 adds in package farmserve, add rows that build a tar stream in memory with archive/tar: an entry named example.com/m/@v/list refuses with an error naming it; a valid example.com/m/@v/v1.0.0.mod entry with size given as its stream length plus 512 refuses with the short-stream error; a valid entry whose target already exists in the download directory with other content leaves that content unchanged; a valid entry installs the file with its bytes. Pass a nil owner, so the test needs no root."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/trim.go#removeItem
    summary: "The trim's item kinds other than a build-cache file have no test: a prebuilt file, an extracted module directory removed whole after its read-only directories are opened, and the log emptied in place are all undriven."
    fix: "Add a tier0 test in internal/farmserve/trim_test.go that builds a ramRoot literal over t.TempDir() with boundMB 1 and lays out, with mtimes set by os.Chtimes from fixed times: a file under lymdirs.FarmGoCacheDirName, a file under lymdirs.FarmPrebuiltDirName, an extracted module directory example.com/m@v1.0.0 under lymdirs.FarmGoModCacheDirName holding a file, with the directory then made 0o555, and a log file at lymdirs.FarmLogName, sizes chosen so the trim removes the module, the cache and prebuilt files and reaches the log. Call trim and assert the module directory and the files are gone and the log exists with size 0. Register a cleanup that makes the directories writable, as moduleCacheDir in internal/gatecli/farmmodules_integration_linux_test.go does."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/trim.go#moduleCacheItems
    summary: "moduleCacheItems treats any directory whose name holds @ as an extracted module, so each cache/download/<module>/@v directory becomes one item of every version's files, dated by the directory's mtime, which contradicts cacheItems' doc that each file of the downloads is an item."
    fix: "In internal/farmserve/trim.go#moduleCacheItems, treat a directory as an extracted module only when it does not lie below the download directory: compute downloads := filepath.Join(dir, filepath.FromSlash(farmwire.ModuleDownloadDir)) once, adding the farmwire import, and require path != downloads && !strings.HasPrefix(path, downloads+string(filepath.Separator)) beside the existing @ check, so each file below the download directory stays one itemFile."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/scheduler.go#grantHeads
    summary: "After a trim whose queue emptied meanwhile, trimmed stays set until the next weigh, so a later request finding the caches over the bound is granted with no hold or trim."
    fix: "In internal/farmserve/scheduler.go#grantHeads, in the switch case that clears s.hold, also set s.trimmed = false when len(s.queue) == 0, so a trim's mark lasts only for the queue it ran for. Add a TestScheduler row: a request held for a trim with run 1 holding a slot, the held request cancelled, run 1 released (one trim runs), root.over set again, then a new request is held and not granted."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/doc.go
    summary: "The package doc says a module needed whole lacks its zip in the download directory, while missingModules counts it missing when either its go.mod or its zip is absent."
    fix: "In internal/farmserve/doc.go, replace `A module needed whole lacks its zip there; any other lacks its go.mod.` with `A module needed whole lacks its go.mod or its zip there; any other lacks its go.mod.`"
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/trim.go#runningBinaries
    summary: "No test pins that cacheItems marks a binary a live process runs as in use; TestChooseTrim sets inUse by hand."
    fix: "Add a tier0 test in internal/farmserve/trim_test.go asserting that runningBinaries() holds the path os.Executable returns for the test process, which is itself a live process."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/scheduler_test.go#TestScheduler
    summary: "No row drives weigh's trimming branch, where a request arriving while a trim runs is held with the current hold and starts no second trim."
    fix: "In internal/farmserve/scheduler_test.go, give fakeRoot an optional onTrim func() field that trim calls, and add a TestScheduler row whose onTrim asks for a second request: assert inside onTrim that the second request is unanswered and the report's Hold is set, and after the release that both are granted and trims is 1."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmchoice.go#farmModules
    summary: "No test covers farmModules keeping a run local when the lease request naming the go.sum modules passes farmwire.MaxFrameBytes."
    fix: "Add a tier0 test in package gatecli that writes a go.sum of distinct module lines enough to pass farmwire.MaxFrameBytes into t.TempDir(), calls farmModules on an execution whose request.root is that directory, and asserts no modules and a cause naming the cap. Unverified: that an execution with only request.root set suffices for farmModules, which reads request.root, run.tier.Slots and run.number alone in the diff."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farm.go#farmStatus
    summary: "No test covers the new hold key gate status adds while a farm's queue report carries a hold."
    fix: "site not found — add a row to the farmStatus tests in internal/gatecli/farm_test.go that records a connected farm whose queue report carries Hold and asserts status[\"hold\"] equals it, and another without a hold asserting the key is absent. Unverified: that the existing fixtures can record a connected farm's queue report; the read of farm_test.go covered only a listener with no farm."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmmodules_integration_linux_test.go#TestFarmRunGetsTheModulesItLacks
    summary: "The three subtests run without t.Parallel and depend on their order, and no comment says why they are sequential."
    fix: "In internal/gatecli/farmmodules_integration_linux_test.go, above the first t.Run, add a comment saying the subtests share the rig's one farm and run in order, since a later one relies on the module an earlier one left on the farm."
---

### [BLOCKING] Module install follows run-planted symlinks as root

**Location:** `internal/farmserve/modules.go#receiveModules`
**Issue:** In production the server runs as root, and the shared directories in the RAM root, the module cache included, belong to the run user, who writes them during builds. `receiveModules` builds `target := filepath.Join(dir, relative)` and acts on it with `os.Stat`, `os.Mkdir` (in `makeOwnedDirs`) and `os.Rename`, all of which follow symlinks, then `Lchown`s what it created to the run user. A run's code can plant `cache/download/x -> /some/host/dir`. A later run whose go.sum names a module below `x`, which the farm then reports missing, makes root create run-user-owned directories and files there, outside the RAM root and outside every namespace the runner bounds. The tree unpack (`unpack.go` `writeEntry`) refuses a path below a symlink; this install has no such guard. The farm's design is to bound what a run reaches, so this is a sandbox escape from the run user to root-made files at a run-chosen host path.

### [MEDIUM] Cache walk runs under the scheduler's lock

**Location:** `internal/farmserve/scheduler.go#grantHeads`
**Issue:** `grantHeads` calls `weigh` with `s.mu` held, and `weigh` calls `s.root.pressure()`. `ramRoot.pressure` runs `cacheItems`, a full `WalkDir` of the build cache, the prebuilt store and the module cache. That walk runs on every grant pass with a fitting head and every release, so every caller's lease request, cancel and queue report waits behind it. The cost grows with the cache, which the bound lets reach 8192 MB of small build-cache files.

### [MEDIUM] Trim target is not pinned

**Location:** `internal/farmserve/trim.go#chooseTrim`
**Issue:** `TestChooseTrim` passes its target as a literal, and `TestServerTrimsItsCachesBeforeAGrantOverTheirBound` removes a 2 MB blob that any target under 2 MB removes. The goal's three quarters of the bound, `r.boundMB << 20 * trimTargetQuarters / 4` in `ramRoot.trim`, is held by no test.

### [MEDIUM] receiveModules refusals are untested

**Location:** `internal/farmserve/modules.go#receiveModules`
**Issue:** The package doc states that a module stream holding anything but a module version's files, or ending short, refuses the tree. No test drives the `IsModuleFile` refusal, the `counted.read != size` refusal or the keeping of a file the cache already holds. These checks sit at the farm's trust boundary with a caller's stream.

### [MEDIUM] Trim item kinds are untested

**Location:** `internal/farmserve/trim.go#removeItem`
**Issue:** The only real trim in a test removes one build-cache file. An extracted module directory (made writable, then removed whole), a prebuilt file and the log (truncated in place) are each handled by their own branch of `cacheItems`, `moduleCacheItems` and `removeItem`, and none is driven.

### [LOW] Download @v directories are trimmed as one item

**Location:** `internal/farmserve/trim.go#moduleCacheItems`
**Issue:** `strings.Contains(entry.Name(), "@")` also matches each `cache/download/<module>/@v` directory, so a trim removes every downloaded version of a module at once, dated by the directory's mtime. That contradicts `cacheItems`' doc. The farm reports the files missing at the next grant, so the effect heals, but the trim is coarser than its doc says.

### [LOW] A stale trimmed mark skips one trim

**Location:** `internal/farmserve/scheduler.go#grantHeads`
**Issue:** `grant` sets `trimmed` after a trim, and only `weigh` clears it. When the queue emptied during the trim, no weigh runs, and a later request over the bound is granted without a hold.

### [LOW] Doc understates when a module is missing

**Location:** `internal/farmserve/doc.go`
**Issue:** The doc says a module needed whole lacks its zip. `missingModules` checks every suffix `NeededSuffixes` returns, the go.mod and the zip.

### [LOW] In-use marking is untested

**Location:** `internal/farmserve/trim.go#runningBinaries`
**Issue:** The rule that a trim never removes a binary in use is pinned only at `chooseTrim` with a hand-set `inUse`. The `/proc/*/exe` reading that sets it is undriven.

### [LOW] Trimming branch of weigh is untested

**Location:** `internal/farmserve/scheduler_test.go#TestScheduler`
**Issue:** The fake trim runs synchronously and no request arrives during it, so the branch that holds a request during a trim and starts no second one is undriven.

### [LOW] Frame-cap fallback is untested

**Location:** `internal/gatecli/farmchoice.go#farmModules`
**Issue:** The local fallback for a lease request whose module list passes `farmwire.MaxFrameBytes` has no test.

### [LOW] gate status hold key is untested

**Location:** `internal/gatecli/farm.go#farmStatus`
**Issue:** The `hold` key added to `gate status` is asserted nowhere. The chooser's test of `Hold` covers the chooser, not the status.

### [NIT] Sequential subtests carry no reason

**Location:** `internal/gatecli/farmmodules_integration_linux_test.go#TestFarmRunGetsTheModulesItLacks`
**Issue:** The subtests are not parallel and rely on running in order, and no comment says so.

## Rejected

- code-scope's NIT that the `hold` key in `gate status` is unlicensed: `gate status` already renders the farm's queue report (its `holders` and `queue`), so carrying the report's new `Hold` there follows from the goal's "the hold in the farm's queue report" and is a forced edit, not new scope.
