```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: the existing code paths that each decision's new state, setting or file runs into, and whether the decision survives each one.

**Paths traced, per decision**

- D17 → `runGreenAware` / `runWithSlots` / `retryTier` (run.go:681-695, 722-761; tierrun.go:499-541): one lease covers both attempts. **Breaks**: the local rerun after a farm attempt holds no local slot.
- D11 → `runTierCommands` puts the tier env after the env it is handed, then runs `WithTestCacheOff` (tierrun.go:143, 155; pool.go:500). The runner calls this same code. **Breaks**: the tier env re-applies over the runner's redirects.
- D11 → `runMarker(env)` / `runMarkerEntry(os.Getpid())` (processcap.go:94; run.go:860). The marker the caller sends carries the caller's pid. **Breaks** when two callers share one farm.
- D11 → `gateEnv` (run.go:970): strips the strand, trace id and prebuilt `lym`, adds hub env and build-server-off. Survives, since D11 sends those entries.
- D11/D10 → lymtemp root from `os.TempDir` (lymtemp/root.go:34) against PATTERN-lym-files' "No code hands a child a TMPDIR that is not a run directory". **Breaks**: the runner sets a plain RAM directory as `TMPDIR`.
- D10/D12 → `untrackedWorktreeFiles` runs `git ls-files --others --exclude-standard` in the run directory (strayfiles.go:21). Survives for the sent files. **Breaks** for the runner's own one-slot pool files and any per-run directory placed inside the tree.
- D10/D12 → `prebuildLym`'s `go build` with default VCS stamping (prebuild.go:113), read by `buildvcs` (buildvcs.go:68-76) and its users (stencilstore.go:146, hubreconcile/stamp.go:38, stencilcommit.go:88). **Breaks**: the farm's prebuilt `lym` gets a different build identity from the local one.
- D12 → nested `lym gate test` against `Pool.Inherited` (pool.go:439-449) and `resolveHub`: a test hub's pool differs from the runner's, so a nested call acquires in its own hub, as it does locally. Survives.
- D15 → `Wait` record (wait.go:22-30) and `WaitDir(anchorRoot)` (wait.go:32): no priority field, one directory per worktree. **Breaks**: the chooser's local input does not exist.
- D15 → `chooseCap` / `longWait` (detachfront.go:473-539): D15 names the change (the longer host figure). Survives.
- D18 → `RunRecord` (runlog.go:56): the tolerant JSON record takes the new `Host` field. Survives.
- D4 → `tools/deploy` installs by rename over the target (deploy/main.go:9-10, 124), and the listener's replaced-binary check drains on it. Survives.
- D6 → `gate.slots` stays `CategoryMachine` (config.go:161). Survives.
- D13 → `-mod=readonly` that the runner puts in `GOFLAGS` is replaced by the tier's `GOFLAGS` (tierrun.go:143). It is lost, harmlessly, since Go already defaults to readonly. Folded into F2.

**Findings**

F1. BLOCKING, design, decision-record.md D17
- **Summary**: the one local rerun runs inside the farm lease, not in held local slots.
- **Evidence**: `runGreenAware` calls `retryTier` inside the one `runWithSlots` body (run.go:681-695). `runWithSlots` acquires a single lease before `body` and releases it after (run.go:733-761). Both attempts therefore share the lease the call took. When that lease is a farm lease (D14), the local rerun D17 asks for holds no `internal/gateslot` local slot. That breaks PATTERN-gate-slot ("A gate build or test runs only holding `internal/gateslot` slots"). It also runs locally while still holding a farm slot.
- **Fix**: have D17 release the farm lease and acquire a local lease of the tier's count before the rerun, with its wait recorded. Alternatively, move the rerun above `runWithSlots`. Add a criterion that the rerun holds a local slot.

F2. BLOCKING, design, decision-record.md D11
- **Summary**: the runner's redirects (`HOME`, `TMPDIR`, `GOCACHE` and the rest) are applied before the shared attempt code puts the tier env and the `GOFLAGS` rewrite on top, so a tier env entry undoes them.
- **Evidence**: the attempt code that moves into `internal/gaterun` builds `tierEnv := slices.Concat(env, renderTierEnv(run.tier))` (tierrun.go:143). It then passes `WithTestCacheOff(tierEnv)` to the commands (tierrun.go:155; pool.go:500). A later duplicate entry wins in `exec`. D11 says the runner "applies the sent entries, then sets HOME…GOCACHE…itself, so a sent entry for any of them is overridden." If the runner hands its redirected env to `gaterun` with a tier that still carries its `env`, a tier `GOCACHE` or `HOME` lands on Septim's disk. The same ordering drops D13's `-mod=readonly`, since the tier's `GOFLAGS` replaces it.
- **Fix**: state where the redirects sit relative to `gaterun`'s tier-env step. Either `gaterun` takes a final override set applied after the tier env and the test-cache-off rewrite, or the runner gets the tier with its env already merged into the sent entries.

F3. BLOCKING, design, decision-record.md D10/D11
- **Summary**: the runner hands children a `TMPDIR` that is not a lymtemp run directory, against PATTERN-lym-files.
- **Evidence**: the PATTERN-lym-files background, Temp root, says: "No code hands a child a TMPDIR that is not a run directory." `lymtemp.ProcessRoot` resolves from `os.TempDir()` (lymtemp/root.go:34). D11 has the runner set `TMPDIR` itself to a directory under the RAM root. D10 sizes only that bare path (under 32 characters). Every process then appends `lym-&lt;uid&gt;/r…` below it.
- **Fix**: make the runner's `TMPDIR` a lymtemp run directory under the run's RAM root, and size the tmux limit against the full nested path.

F4. MEDIUM, design, decision-record.md D10/D12
- **Summary**: the runner's own state inside the git-initialised tree reads as stray files, a farm-only false red. That state is the one-slot pool and any per-run `HOME` or `TMPDIR` placed there.
- **Evidence**: D12 puts the one-slot `internal/gateslot` pool "in its run directory". D10 runs `git init` in that same run directory, which is the worktree root. The pool writes lock files and holder records under its `Dir` (pool.go:463-472). The stray check lists every untracked, non-ignored file under the root (strayfiles.go:21, 55-58). Locally, pools sit under the hub's ignored `.lym`. The record does not say whether the farm's before-listing is taken before or after those files appear.
- **Fix**: place the pool and the per-run `HOME`, `TMPDIR` and logs in a sibling of the tree under the run's RAM directory, never inside the git-initialised directory.

F5. MEDIUM, design, decision-record.md D10/D12
- **Summary**: the prebuilt `lym` on the farm carries a different build identity than the local one, so tests that read it can pass or fail on the farm alone.
- **Evidence**:
  - `prebuildLym` runs `go build … -trimpath -o bin ./cmd/lym` with default VCS stamping (prebuild.go:113).
  - `buildvcs` reads `vcs.revision` and `vcs.modified` from the binary (buildvcs.go:68-76), and `Clean()` feeds stencil seeding (stencilstore.go:146), hubreconcile's build key (stamp.go:38) and stencil commit labels (stencilcommit.go:88).
  - In a commitless repository, Go stamps no revision and marks the build modified. This is from Go's `cmd/go/internal/vcs` and is not pinned here; my throwaway check was refused by the shell guard. Locally, a clean worktree stamps HEAD and a clean flag.
- **Fix**: decide the identity the farm's prebuilt `lym` carries, for example a revision sent with the tree, or `-buildvcs=false` on both hosts, and pin the observed `go build` result in a commitless repository.

F6. MEDIUM, design, decision-record.md D15
- **Summary**: the chooser's local input, "live Wait records of equal or higher priority", does not exist, because Wait records carry no priority and are kept per worktree.
- **Evidence**: `Wait` has only `Site`, `PID` and `Started` (wait.go:22-30). `WaitDir(anchorRoot)` is a per-worktree directory (wait.go:32). `acquireSlot` writes the record under the caller's own anchor (run.go:873). Priority lives only in the pool's ticket queue (priority.go:63-110).
- **Fix**: have D15 count the pool's priority tickets, or extend the Wait record with its priority and read every worktree's wait directory. State which one.

F7. LOW, design, decision-record.md D11
- **Summary**: the process cap's run marker that the caller sends carries the caller's pid. On a farm shared by two callers, one run's cap can count or kill another run's processes.
- **Evidence**: `runMarkerEntry` is `LYM_GATE_TEST_PID=&lt;caller pid&gt;` (run.go:860-861; watchdog.go:25). The cap watches every process carrying `runMarker(env)` (processcap.go:94; tierrun.go:580, 630-634). D11 sends "the entries lym sets itself, such as … the run marker". Runners share the farm's pid namespace. Two callers on different machines can have equal pids.
- **Fix**: have the runner replace the marker with one unique on the farm, such as its own pid or the run id.

F8. LOW, design, decision-record.md D10
- **Summary**: the caller's global git excludes are not sent, so a file only the global excludes ignore is a stray on the farm and not locally.
- **Evidence**: the local check uses `--exclude-standard` (strayfiles.go:21), which honours `core.excludesFile`. D10 sends only the worktree's `info/exclude` patterns.
- **Fix**: send the effective global exclude patterns with the `info/exclude` ones.

Tool calls:
1. Read pool.go 395-475, wait.go 15-70, and grepped `Outcome`, `vcs.revision` and green.go keys. The manifest named these files only by signature, and F1 and F4-F6 needed their bodies.
2. Grepped prebuild.go flags, the buildvcs functions and buildvcs callers. These were one hop from `prebuildLym`, which the manifest did not cover, for F5.
3. Tried to build in a throwaway commitless repository to pin Go's VCS stamping. The shell guard refused it, so F5's stamping fact rests on Go's source and is not pinned.
