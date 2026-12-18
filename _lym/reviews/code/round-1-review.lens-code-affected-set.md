```yaml
lens: code-affected-set
outcome: reported
```

**Lens code-affected-set: what the diff's changes force outside the lines it touches**

**Per change, the set found and whether it is covered:**

- **Finding prefix `tmuxkit:` → `testmain:` (`main.go`, `gitentry.go`, `pushers.go`, `reexecguard.go`).**
  - Readers: `internal/gateslot/runlog.go:487-496` (the open constants for leaked-process, machine-finding and removal lines), `internal/gateslot/failedtests_test.go:189` and the testmain tests.
  - Covered for the lines `main.go` prints.
  - **Not covered** for `gitentry.go`: its machine-finding lines now read `testmain:machine finding, …` with no space after the colon, and `machineFindingOpen` (`runlog.go:495`) expects a space. See finding 1.
- **`tmuxkit.Main` → `testmain.Main` and the guard renamed to `…ThroughTestmainMain`.**
  - Live docs and rules: `PATTERN.md:78`, the PATTERN-test-isolation, test-speed, lym-files, child-processes and network-module backgrounds, `docs/overview.md`, `docs/logging-inventory.md`, `gatecli/budgetdoc.go`, the `costkit` and `accountkit` docs, `cmd/lym/tmuxisolation_test.go` and every `testmain_test.go`.
  - Covered.
  - `tmuxkit.Main` still appears in `docs/benchmarks/test-suite-timing.md` and in study reports under `docs/research/**`. These are measurement reports or dated artifacts and are exempt.
- **`/proc` probes, `KillPushersOnCleanup` and `BindStaleSocket` moved to `testmain`.**
  - Callers: the driftcli, gatecli, machinecli, reedengine, shedverbs, loomcli, reedcli, landingqueue, parentlock and hardenshed tests.
  - Rules: the tier-purity allowlist and spawn matcher, and PATTERN-test-speed lines 137-141.
  - Covered: no reference to the old names remains in Go code.
- **`lymtemp` now imports `lock/oslock` instead of `lock`.**
  - Covered: `lymtemp/doc.go`, `lymtemp/leaf_enforcement_test.go`, `docs/overview.md` and `PATTERN-lym-files.md:178`.
  - **Not covered:** `pattern/PATTERN-leaf-packages.md:167` still says `internal/lock`. See finding 3.
  - PATTERN-network-module's lock row (`lock`) still holds, since `oslock` sits under `internal/lock`.
- **`fswatch` drops the logger import and its debug log.**
  - Covered: `fswatch/doc.go` and `fswatch/leaf_enforcement_test.go`.
  - **Not covered:** `pattern/PATTERN-leaf-packages.md:172,174` still admits `internal/logger` for the logging of fsnotify errors the diff removed. See finding 3.
- **`lock` split: `FileLock` becomes an alias of `oslock.Lock`, and `flockFile` becomes `oslock.LockFile`.**
  - Callers: `lock/nofollow.go`. Rules: the network-module owner scan for `gofrs/flock` (lymnet only) and the testmain closure guard.
  - Covered.
- **`tmuxkit` limited to server starts, and the PATTERN-test-isolation sentence that a package whose tests start no tmux server imports no tmux kit.**
  - Importers: 16 packages.
  - **Not covered:** `internal/shuttleengines/shuttleengines_test.go:25,248` imports `tmuxkit` only for the pure `ServerEnviron` and starts no server. See finding 2.
- **Testkit invariant: testmain exempt from the `os/exec` ban, and only tmuxkit may import it.**
  - Covered: `internal/testkit/doc.go`, `internal/testkit/enforcement_test.go` and PATTERN-test-isolation lines 203-221.
- **Declared PATTERN changes:** none are declared in the directive. Nothing to check.
- **Commit messages:** the Loosened-Check trailers on 646712ef name the measured cause, the moved exports. Covered.

**Findings:**

1. **BLOCKING, design.** `internal/testkit/testmain/gitentry.go:165,167,175`
   - The `.git` machine-finding lines now open `testmain:machine finding, …` with no space.
   - `isNonFailingPackageLine` (`internal/gateslot/runlog.go:495,510`) matches only `testmain: machine finding, …`.
   - So the gate no longer treats these lines as non-failing. A package with a leaked process and a `.git` machine finding is then reported failed instead of rerun.
   - The same lost space hits the blame and removal lines at `gitentry.go:169,188-200` and `pushers.go:34,44`.
   - `gitentry_test.go:70-178` asserts only substrings after the prefix, so no test catches the mismatch.
2. **MEDIUM, consistency.** `internal/shuttleengines/shuttleengines_test.go:25`
   - The package's tests start no tmux server, yet it imports `tmuxkit` (only `tmuxkit.ServerEnviron`, `:248`).
   - This contradicts the rule the diff adds at `pattern/PATTERN-test-isolation.md:33` and the change description's claim that only packages starting a tmux server import the kit.
   - The `shuttleengines` test binary still links `tmuxkit` and `agentname`.
3. **MEDIUM, consistency.** `pattern/PATTERN-leaf-packages.md:167,172,174`
   - The leaf-package rule document still says `lymtemp` imports `internal/lock`, and that `fswatch` imports `internal/logger` because it logs fsnotify errors at Debug.
   - The diff changes both: `lymtemp` now imports `internal/lock/oslock`, and `fswatch` imports no logger and drops the log.

**Tool calls:**
1. Grep for stale `tmuxkit.Main`, moved-export and prefix references across the repository: the context lacked a repository-wide search.
2. Grep for `tmuxkit` in contracts, lymnet, `PATTERN.md` and top-level docs, plus the stat of the contracts, testtiming and gitkit diffs: these were outside the pieces read.
3. Grep of `pattern/` for `tmuxkit` and `fswatch` mentions: the backgrounds other than the diffed ones were not in context.
4. Read the PATTERN-leaf-packages `lymtemp` and `fswatch` sections and the lock mentions in PATTERN-lym-files: these files were not in context.
5. Grep for `gofrs/flock` guards and read the PATTERN-lym-files tracked-lock section: to check whether a lock-owner guard is affected.
6. Read `cmd/lym/networkowner_test.go`'s owner map and the PATTERN-network-module lock row: to confirm the lymnet-only scope of the flock owner rule.

I created no throwaway repositories.
