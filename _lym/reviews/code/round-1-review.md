---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun.go:745
    summary: The prebuilt-lost line is a per-run notice that readers take as a call-level unjudged line, so one lost run beside a real test failure in another run makes the whole call read as unjudged and skips the detached cold fixer.
    fix: "Make the lost line a closing line, as the runner-crash and memory-pressure lines are. (1) In internal/gateslot/prebuiltlost.go, split the line into a per-run notice with its own prefix, renderer and finder, for example PrebuiltLostNoticeLine and FindPrebuiltLostNotice, and keep PrebuiltLostLine and FindPrebuiltLost for the call's closing line. runInvocations (internal/gatecli/tierrun.go:745) and RunAttempt (internal/gaterun/attempt.go:161) print the notice. (2) Add a prebuiltLost bool to runEnd (internal/gatecli/run.go:304). Set it for a failed run whose log holds the notice, read with FindPrebuiltLostNotice. Unverified: that a farm run's output, which RunAttempt writes the notice into, reaches the run's log on this machine. Trace farmroute.go before relying on it. (3) In internal/gatecli/closing.go, give unjudgedRuns a lost list. add() puts a prebuiltLost run there instead of setting judged. closingLine() returns gateslot.PrebuiltLostLine for those runs only when judged is false. stopsCall() treats such a run as it treats a crash. verifytree's prebuiltLostDetail and detachRun.endedUnjudged then see the line only when no failed run judged the code. Add a row to the closing-line tests in internal/gatecli for a lost run beside a judged failure: it gets no closing line."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gaterun/prebuild.go#pruneUnheld
    summary: The prune unlinks a hold file while it holds the lock, so on Unix a reader woken on the unlinked inode can report held=true once a third process recreates the path, and on Windows the removal of the open hold file fails on every prune.
    fix: "Serialise opening a hold with removing one through a store-wide lock outside the store. (1) Add a constant for its suffix in internal/gaterun/prebuild.go, and build its path with lock.TrackedFileLockPath(storeDir, <suffix>), which yields storeDir+suffix beside the store dir, so pruneStore never lists it. (2) holdStored takes that lock with lock.AcquireReadLock (storeDir is filepath.Dir(stored)). It holds it from before AcquireReadLock on the hold path until the hold is taken and refreshStored has passed, then releases it and keeps the hold. (3) pruneStore takes it with lock.TryAcquireWriteLock for its whole loop. When the lock is busy, it logs and skips this prune. (4) Under it, pruneUnheld try-locks the hold exclusive. When free, it releases that lock first, closing its handle, then removes the entry and the hold file. No holder can open the hold file while the store lock is exclusive, so the removal is safe, and Windows can delete a file no handle holds. With this in place the Chtimes-ENOENT retry in holdStored is no longer needed and can be dropped. Unverified: that Go on Windows opens the lock file without FILE_SHARE_DELETE. No Windows host was available to confirm the failed removal, and the Unix race stands without it."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/farmserve/trim.go#cacheItems
    summary: The farm's cache trim removes stored prebuilt binaries and their .hold files by last use and running processes alone, ignoring holds. A farm run's binary can still vanish mid-run, and unlinking a held .hold file lets a later prune take a fresh hold file exclusive and delete a held binary.
    fix: "Export one function from internal/gaterun/prebuild.go that removes a single store entry unless a live run holds it, for example RemoveUnheldPrebuilt(path string) bool. It runs pruneUnheld under the store lock from F2's fix and reports whether it removed the entry. In internal/farmserve/trim.go, leave every file ending in the hold suffix out of the prebuilt items cacheItems returns. Remove each chosen prebuilt item through that function rather than removeItem, and do not count the bytes of an item it kept as freed. farmserve already imports internal/gaterun (runner.go:226)."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/fixerrun.go#run
    summary: FixerHead is written only when a turn reaches the gate check, so a last turn that commits and then times out or dies leaves FixerHead at an earlier turn's head or empty, and the spent halt on resume omits commits that turn made.
    fix: "In fixerRun.run (internal/landingshed/fixerrun.go), once f.seats.Run returns without a start failure, read f.deps.TaskHead(). When the session charged at least one turn, set session.rec.FixerHead to it and write it with WriteFixerAttempts(attemptsPath, session.rec) before the outcome is mapped. Do this whatever the outcome: timeout, no report or a halt. Keep the write in judge. Add a row to TestFinalize_GateAndFixer (internal/landingshed/finalize_gate_test.go) where the last turn moves the head and then times out, and the resumed spent entry names Baseline..<that head>."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/gaterun/prebuild_integration_test.go#TestPrebuildLymKeyedBySource
    summary: No test fails if prebuildLym stops taking the hold on its reuse or fresh-build path, or if either runner stops printing the lost line. The new tests call holdStored and LostPrebuiltLine directly, and the integration test discards PrebuildLym's cleanup.
    fix: "In TestPrebuildLymKeyedBySource (package gaterun, tier 1), keep the cleanup of the first (fresh-build) and second (reuse) PrebuildLym calls unreleased. Age the stored entries past prebuiltRetention, run pruneStore(build.StoreDir, \"\", now.Add(3*prebuiltRetention)), and assert the returned binary still exists. Then call both cleanups, prune again, and assert it is gone. For the lost line, add a row to internal/gaterun/attempt_integration_test.go where a command removes the binary named by the prebuilt-lym env var and exits non-zero, and assert the attempt's output holds the prebuilt-lost line. Unverified: that attempt_integration_test.go already builds an Attempt with a BuildRoot and StoreDir it can reuse; it was not read."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gaterun/prebuild.go:140
    summary: On the fresh-build path, a prune race that removes the just-refreshed binary before holdStored makes the tier refuse with "cannot build lym for the tier ... fix the build", although no build is broken.
    fix: "In prebuildLym (internal/gaterun/prebuild.go), when holdStored on the fresh path reports held=false, publish the built binary again before giving up. Move the cleanup() call after the hold, so bin still exists. Call copyIntoPlace(bin, stored, time.Now()) and holdStored once more, and return the error only if that second hold also fails."
  - id: F7
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: internal/gatecli/copies.go#runTierCopies
    summary: A --copies tier run uses the prebuilt lym but never prints the lost line, because runTierCopies builds once and turns PrebuiltLym off for its copies, so runInvocations' check never runs.
    fix: "In runTierCopies (internal/gatecli/copies.go), after running.Wait() and before mergeCopies, when bin is set and any copy's record.ExitCode is non-zero, call gaterun.LostPrebuiltLine(tierName(run.number), bin). When it returns a line, print it to request.stderr and append it to the merged result's log. Shape it per F1's split so it is the per-run notice."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/weaverengine/verify.go:144
    summary: The doc comments of the other verify sites still list exactly three kinds of result that judged no code, though Result.Unjudged now also covers a lost prebuilt binary.
    fix: "Add a lost prebuilt binary to the list in each of internal/weaverengine/verify.go:144, internal/websterengine/verifygate.go:227, internal/webstercli/verify.go:8 and its help text at lines 45-48, internal/landingshed/prreview.go:723 and internal/landingshed/parentalign.go:127."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/detachfixer.go:107
    summary: The runWithFixer doc comment and gatecli/doc.go:882 still name only a runner crash, or the runner-crash and memory-pressure lines, as red verdicts that end the call with no cold fixer, though endedUnjudged now also ends it on the prebuilt-lost line.
    fix: "In internal/gatecli/detachfixer.go:107, add the red verdict whose output holds gateslot.PrebuiltLostLine to the verdicts that end the call. In internal/gatecli/doc.go:882, name gateslot.PrebuiltLostLine beside RunnerCrashLine and MemoryPressureLine."
---

### [MEDIUM] The prebuilt-lost line reads as a call-level unjudged line

**Location:** internal/gatecli/tierrun.go:745

**Issue:** `runInvocations` and `RunAttempt` print `gateslot.PrebuiltLostLine` for any failed run whose binary is gone.
`verifytree.runAndRecord` (verify.go:549) and `detachRun.endedUnjudged` (detachfixer.go:147) find the line anywhere in the log and read the whole call as unjudged.
Suppose tier0 fails a real test and tier2 loses its binary in the same call.
The landing reruns once more than it needs to, and a rerun that loses its binary again halts as the transient `prebuilt-lost` with no fixer.
The detached run skips the cold fixer for the real tier0 failure.
The runner-crash and memory-pressure lines come only from `unjudgedRuns.closingLine` (closing.go:85), and only when no failed run judged the code.
`endedUnjudged`'s own doc says it reads "a line a call closes with when no failed run judged the code".
The lost line is no such line.
`stopsCall` (closing.go:123) also still stops a `--stop-on-fail` call on a lost-binary run, which it does not do for a crash or pressure run.

### [MEDIUM] The prune unlinks a hold file under its lock: race on Unix, failed removal on Windows

**Location:** internal/gaterun/prebuild.go#pruneUnheld

**Issue:** `holdStored` checks that the hold *path* exists (`os.Chtimes`), not that the inode it locked is the one at the path.
Sequence:
1. Reader A opens the hold file (inode I1) and blocks in `RLock` while the prune holds it exclusive.
2. The prune removes the binary and unlinks I1.
3. Process C republishes the same content, and its `holdStored` creates and locks I2.
4. A wakes on I1. Its `Chtimes` succeeds on I2's path and `refreshStored` succeeds, so it returns held=true while holding nothing on the live path.

Once C releases, a prune past the retention deletes the binary A still uses, which is the hibernate failure the goal targets.
gofrs/flock v0.8.1 exposes no file handle, so the fix cannot compare inodes and serialises with a store-wide lock instead.
On Windows, `pruneUnheld` removes the hold file through the path while its own lock handle is open.
That removal fails, assuming no `FILE_SHARE_DELETE`, which is unverified.
The `.hold` file then stays, and every later prune locks it, fails and warns.
The repository ships Windows code in `gaterun` and `gatecli`.

### [MEDIUM] The farm's cache trim ignores holds

**Location:** internal/farmserve/trim.go#cacheItems

**Issue:** A farm run builds or reuses its binary through `prebuildLym` with `StoreDir` set to the farm's prebuilt dir (runner.go:218), so the goal's hold applies there.
`ramRoot.trim` lists every regular file of that dir through `fileItems`, `.hold` files included.
It removes the least recently used of them, sparing only binaries a live process runs at that instant.
A held binary that is idle between test processes can be trimmed mid-run.
A trimmed `.hold` file also breaks the hold for the hub's own prune: the next `pruneStore` try-locks a newly created hold file, finds it free and deletes the held binary.
The goal is to keep a stored binary while a live run uses it, and this path does not.

### [MEDIUM] FixerHead misses a last turn that never reaches the check

**Location:** internal/landingshed/fixerrun.go#run

**Issue:** `judge` writes `FixerHead` only when a turn reaches the gate check (fixerrun.go:416-422).
A charged turn that commits and then times out, or whose session dies, ends as `timeout` or `no-report` and leaves `FixerHead` at an earlier turn's head or empty.
On resume with `Spent` equal to the cap, `gateAndFix` reaches `endSpent`.
`endSpent` then names `Baseline..<earlier head>` or no range, which omits commits the fixer made.
The goal asks for the head where the fixer's last turn ended.

### [MEDIUM] No test pins the hold in prebuildLym or the lost line in either runner

**Location:** internal/gaterun/prebuild_integration_test.go#TestPrebuildLymKeyedBySource

**Issue:** `PruneSparesAHeldEntryUntilItsHoldIsReleased` calls `holdStored` directly.
`TestPrebuildLymKeyedBySource` discards the cleanup `PrebuildLym` returns.
So deleting either `holdStored` call from `prebuildLym`, or returning `func() {}` again, passes every test.
The lost line is tested only through `LostPrebuiltLine` and a verifytree row.
Removing the emission from `runInvocations` or `RunAttempt` passes every test.
Both behaviours guard against the failure the task fixes: a broken landing that spends fixer attempts.

### [LOW] The fresh-build path refuses the tier on a prune race

**Location:** internal/gaterun/prebuild.go:140

**Issue:** A prune that listed an old entry before `storePrebuilt` refreshed it can remove it before `holdStored` runs.
`prebuildLym` then returns "a prune removed it before the run held it", which `runInvocations` turns into "cannot build lym for the tier: ...; way forward: fix the build".
No build is broken, and a second publish would recover.

### [LOW] --copies runs never print the lost line

**Location:** internal/gatecli/copies.go#runTierCopies

**Issue:** `runTierCopies` builds the binary once, sets `run.tier.PrebuiltLym = false`, and runs the copies through `runTierCommands`.
`runInvocations` never builds in a copy, so its deferred `LostPrebuiltLine` check never runs.

### [LOW] Other verify sites' docs list three unjudged kinds

**Location:** internal/weaverengine/verify.go:144

**Issue:** weaverengine/verify.go:144, websterengine/verifygate.go:227, webstercli/verify.go:8 and its help text at lines 45-48, landingshed/prreview.go:723 and landingshed/parentalign.go:127 still say a result that judged no code is a runner crash, a memory pressure stop or a gate config refusal.
Each reaches the new flag through `Result.Unjudged`.

### [LOW] The cold-fixer skip list omits the lost line

**Location:** internal/gatecli/detachfixer.go:107

**Issue:** The `runWithFixer` comment names only a red verdict whose every failed run crashed.
gatecli/doc.go:882 names only `RunnerCrashLine` and `MemoryPressureLine`.
`endedUnjudged` now also ends the call on `PrebuiltLostLine`.

## Rejected

- Stray hold files (lens:code-correctness F5): the lock helpers create a `.hold` file for an entry that has none, and a failed removal can leave it behind. Each such file is a fresh zero-byte entry that a later prune removes once past the retention, so it neither accumulates nor breaks a hold.
- Commit 5a529b4 spells the halt kind "prebilt-lost" (lens:code-affected-set, NIT): the code and docs spell it right, and fixing the message means amending a pushed commit, which the run refuses. No change to the diff can satisfy it.
- code-scope returned no finding: every change traces to a goal point or is forced by one. The empty-tier move into `emptytier.go` is forced by `PATTERN-file-length`, since `tierrun.go` sat on the ratchet and gained lines.

## Focus departures

- "Whether the line reaches the log each reader reads, local, farm and detached runs alike": the local path was settled (notice writes the tier log and stderr; verifytree reads the verify log of the whole call, and detachfixer reads the stderr file). For the farm, the line was traced only into `RunAttempt`'s output writer (farmserve/runner.go:226). Its relay into the local run's log through gatecli's farm route was not read, and F1's fix names that as unverified.
