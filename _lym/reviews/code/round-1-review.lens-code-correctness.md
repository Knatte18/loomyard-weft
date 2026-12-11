```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, run one concrete input through it and record whether the result is right.

**Cases run**
- `holdStored`, reuse path, two readers and a prune on one hold file, where a third process recreates the hold path before the waiting reader's `Chtimes`: **wrong**. The reader returns held=true while its lock sits on the unlinked inode (F1).
- `holdStored`, the prune unlinks the hold file while the reader waits on it, and nobody recreates it: correct. `Chtimes` gets ENOENT and the loop locks a fresh file.
- `holdStored` on a missing entry: correct (held=false, release nil, err nil). The flock open does create a stray `<entry>.hold` (F5).
- `holdStored` when `AcquireReadLock` fails, for example because the store dir is gone: correct, the error is returned.
- `holdStored` release closure: correct. `hold` is declared inside each iteration, so the closure releases the lock of its own iteration.
- `prebuildLym` reuse path, holdStored fails: an error and a refusal, where the old code reused the binary. Acceptable.
- `prebuildLym` reuse path, held=false: correct, it falls through to a build.
- `prebuildLym` fresh path, held=false, after another process's prune that had already listed an old entry removes the binary just refreshed by `storePrebuilt`: **wrong**. The tier gets the refusal "cannot build lym for the tier … fix the build" (F3).
- `pruneStore` with keep="": correct, and the `keep+".hold"` comparison is harmless.
- `pruneStore` on a binary entry, a `.hold` entry and a `source-…` index entry: the hold path is right for each, beside the entry since the store has no `_lym` ancestor. The `source-`, `lym-` and `.partial-<pid>` entries have no hold file, so the prune's lock creates one (F5).
- `pruneUnheld`, entry held: correct, kept and logged.
- `pruneUnheld`, free, removal of the entry fails: it returns early and leaves behind the hold file the prune just created (F5).
- `pruneUnheld` on Windows: **wrong**. The prune removes the hold file while its own handle holds it open (F2).
- `LostPrebuiltLine`, missing / present / stat error other than ENOENT: correct ("" when the error is not ErrNotExist).
- `runInvocations` lost-line defer: correct. The named return `exit` is read; defers run LIFO, so the check runs before `cleanup` removes a store-less build dir; the line reaches `logBuffer` before `finishTierRun`.
- `RunAttempt` lost line, failed attempt with the binary gone: correct, written to `shared` before the deferred cleanup. The early shell-start refusal skips the line, which is fine.
- `runAndRecord`, log with "--- FAIL" plus the lost line: PrebuiltLost is set and Detail names the run. Correct.
- `runAndRecord`, log where a real failure in tier0 stands beside a lost binary in tier2: **wrong**. The result reads as unjudged (F4).
- `endedUnjudged` (detachfixer), the same mixed log: **wrong**, it skips the cold fixer for a real failure (F4).
- `checkResult`, lost then pass: correct. Lost then lost: halts as prebuilt-lost. Lost then config-refused: halts as config-refused. All correct.
- `gateHaltKind` / `Transient` for PrebuiltLost: correct.
- `UnjudgedStop` / `UnjudgedAdvice` for PrebuiltLost: correct.
- `judge`, FixerHead write: correct on a normal turn. A `TaskHead` failure surfaces through `s.err`, as before.
- `judge`, a turn that ends without reaching the check (session timeout, agent death after charge): **wrong-ish**. FixerHead stays at an earlier turn's head or empty (F6).
- `endSpent`, Baseline set and FixerHead empty: no clause. Baseline equal to FixerHead: no clause. Both correct.
- `endSpent`, a record written before this change with Spent equal to the cap and commits made: no clause, so the fixer's commits are dropped (F6).
- `rebaseAfterParentMerge`, clearing FixerHead: correct. A later turn sets it again from the new Baseline.
- `failAsCulprit` → `endSpent`: correct.

**Findings**

**F1 — MEDIUM — design — `internal/gaterun/prebuild.go` `holdStored`.** A run can hold a lock on an unlinked hold file yet report held=true.
- The loop checks that the hold *path* exists with `os.Chtimes(holdPath, …)`, not that the inode it locked is still the one at that path.
- Sequence:
  1. Reader A opens the hold file (inode I1) and blocks in `RLock`, because the prune holds `LOCK_EX` on I1.
  2. The prune removes `lym-X` and unlinks I1.
  3. Process C publishes the same content again (`copyIntoPlace`) and its `holdStored` creates and locks a new inode I2.
  4. A wakes holding I1. Its `Chtimes` succeeds on I2's path and `refreshStored(lym-X)` succeeds, so it returns held=true.
- Once C releases, a later prune takes `LOCK_EX` on I2 and deletes the binary A still uses, which is the exact failure the goal targets.
- Fix: after locking, compare the locked file (Stat on its handle) with `os.Stat(holdPath)` via `os.SameFile`, and retry on a mismatch. The `lock` package needs to expose the handle, since flock v0.8.1 has no accessor.
- Evidence: `internal/gaterun/prebuild.go` lines 165-199 (holdStored), lines 405-425 (pruneUnheld removes the hold file under its lock); gofrs/flock v0.8.1 `flock_unix.go:42-64` (RLock blocks on the opened fd).

**F2 — MEDIUM — design — `internal/gaterun/prebuild.go` `pruneUnheld`.** On Windows the prune cannot remove a hold file it holds open.
- `pruneUnheld` deletes the hold file while it still holds `TryAcquireWriteLock` on it, through an open handle.
- On Windows, Go opens files without `FILE_SHARE_DELETE`, so `os.RemoveAll(holdPath)` fails. Each prune then removes the binary, logs "could not prune", and skips the "pruned" log.
- Each binary's `.hold` file stays, and every later prune finds it old, locks it, fails again and warns. Hold files pile up with one warning per prune.
- The repository ships Windows code in `gaterun` and `proc`.
- Fix: release the lock before removing the hold file, or handle the platform.
- Evidence: `internal/gaterun/prebuild.go` lines 405-425; flock v0.8.1 `setFh` opens with plain `os.OpenFile` (`flock.go:117-128`).

**F3 — LOW — design — `internal/gaterun/prebuild.go` `prebuildLym`, fresh path.** A prune race refuses the tier with the wrong way forward.
- When another process's prune removes the binary just refreshed by `storePrebuilt` (it listed the entry while it was old, and no hold existed yet), `holdStored` returns held=false.
- The code turns that into an error, so the tier refuses with "cannot build lym for the tier: … a prune removed it before the run held it; way forward: fix the build". No build is broken.
- A republish (`copyIntoPlace` again, then hold) would recover.
- Evidence: `internal/gaterun/prebuild.go` lines 135-146; `internal/gatecli/tierrun.go` lines 736-741 (the refusal text).

**F4 — MEDIUM — design — `internal/verifytree/verify.go` `runAndRecord` and `internal/gatecli/detachfixer.go` `endedUnjudged`.** A run that lost its binary makes the whole call read as unjudged, even beside a real failure.
- The prebuilt-lost line is a per-run notice, printed whenever any failed run's binary is gone. Readers treat it as a call-level unjudged line.
- Case: tier0 fails a real test, and tier2 loses its binary in the same call.
  - verifytree sets PrebuiltLost, so `Unjudged()` is true. Landing reruns once more than it needs to and could halt as a transient `prebuilt-lost` with no fixer.
  - `endedUnjudged` returns true, so the detached cold fixer is skipped for the real tier0 failure.
- The runner-crash and memory-pressure lines come only from `unjudgedRuns.closingLine`, and only when no failed run judged the code (`closing.go` `judged`). This line takes no part in that.
- `stopsCall` also still stops a `--stop-on-fail` call on a lost-binary run, which a crash or pressure run does not.
- Evidence:
  - `internal/gatecli/tierrun.go` lines 745-750 (per-run notice);
  - `internal/gatecli/closing.go` lines 61-95 and 123-125;
  - `internal/verifytree/verify.go` lines 549-551;
  - `internal/gatecli/detachfixer.go` lines 140-149.

**F5 — LOW — design — `internal/gaterun/prebuild.go` `pruneUnheld` and `holdStored`.** Stray hold files.
- `TryAcquireWriteLock` and `AcquireReadLock` create the hold file (O_CREATE) for entries that have none. Those entries are source index entries, `.partial-<pid>` staging files, and a missing binary in `holdStored`.
- When `os.RemoveAll(path)` fails, `pruneUnheld` returns before removing the hold file it created.
- `holdStored` on a missing entry leaves a new `<entry>.hold` behind.
- Each stray file gets a fresh modification time and lives in the store until a later prune.
- Evidence: `internal/gaterun/prebuild.go` lines 167-168, 405-424; flock `setFh` uses O_CREATE.

**F6 — LOW — design — `internal/landingshed/fixerrun.go` `judge` and `finalize.go` `endSpent`.** A turn that never reaches the check leaves FixerHead stale.
- FixerHead is written only when a turn reaches the gate check.
- A charged turn that commits and then times out or dies ends as timeout or no-report. It leaves FixerHead at an earlier turn's head, or empty.
- On resume with Spent equal to the cap, `endSpent` names `Baseline..<stale head>` or no range, which drops commits the fixer did make.
- A record written before this change with Spent equal to the cap names no range either.
- Evidence: `internal/landingshed/fixerrun.go` lines 412-422 and 220-232; `internal/landingshed/finalize.go` lines 1505-1509.

One more point, which belongs to the affected-set lens: `internal/farmserve/trim.go` `cacheItems` lists every file of the farm's prebuilt dir, `.hold` files included. Its trim removes held binaries and hold files regardless of any hold, so the hold does not protect a farm run.

Tool calls: one. I read gofrs/flock v0.8.1 `flock_unix.go` (`RLock`, `lock`, `Unlock`, `TryLock`) to settle blocking, close-on-unlock and handle exposure; my context held only `setFh`. I created no throwaway repositories.
