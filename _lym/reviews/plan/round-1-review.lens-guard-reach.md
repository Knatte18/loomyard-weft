```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: I checked whether each guard, refusal or branch the cards add can be reached from a real entry point, and whether the site it guards recurs unguarded elsewhere.

**Per guard, reachable or not**
- Card 3 `backupNumber` (no `.n` or `.n.meta` taken): reachable from `backUpBaseline` → `nextFreeBackup`.
- Card 3 new fallback for a failed `os.ReadDir` (a parent that can be searched but not listed): reachable only when an operator changes the permissions of the baseline's parent, which lym creates. The numbering rule recurs on that path outside `backupNumber` (finding 2).
- Card 9 `updateBeginRefusal` (drain, a build refused for good, pending update installed, shared or taken from another, `blocked` set): reachable through `updater.begin` (update.go:237-253). The two-step ask keeps today's order.
- Card 9 `judgeReport` (warn, close, refuse for key, offer): reachable; the `held == nil` early return stays at its site (connection.go:273-286).
- Card 9 `keptOffEnded`: reachable (connection.go:232).
- Card 10 `provisionStartRefusal`:
  - kept-off or unnamed row: reachable (connection.go:467).
  - decode refusal: reachable (connection.go:475).
  - stream refusal: reachable (connection.go:490), and asked once per toolchain inside the loop. No other admission refusal exists at this site today, so nothing is left unguarded.
- Card 11 `floorPressure` and `cachePressure`: reachable through `ramRoot.pressure` (trim.go:120-139). The warn branch for caches that cannot be measured stays at its site.
- Card 11 `weighRoot` (drain, trim hold, unreadable root, grant, `trim:` hold, check due): reachable. The `s.trimmed` clear it moves around is not placed correctly (finding 1).
- Card 11 `busyAfterTrim`: reachable once `freeMB` is read after a trim (scheduler.go:476-490).
- Card 12 `serveExitCode` own-user branches (`ErrRestart`, `ErrSelfCheck`): reachable only through `runOwnUserEntered` (modesownuser.go:80-87). With the flag false, `runServeMode` keeps today's map, and `exitRestart` cannot come back there.
- Card 12 `probeExitCode`: reachable. Its facts fill step by step, and `runProbeMode` stops at the first error (modes.go:375-385).
- Card 23 `ownHoldStep`: reachable inside `ownHoldCovers`' walk (watch.go:152-165). The early `false` with no hold stays ahead of it.
- Card 23 `remoteControlStrand`: reachable (remotecontrol.go:86-97). Filling the "engine has it" fact even when the config is off would add only a registry lookup (remotecontrol.go:57-64), with no I/O. No finding.
- Card 23 `noticeForHub` and `drivableEntry`: reachable (pushnotifier.go:37 and 77, reconcilenotifier.go:35).
- Card 28: all reachable.
  - `noteTriaged` (dobbytriage.go:84).
  - `filingRunInFlight` (dobbytriage.go:248-266). The driver-profile and filer-kind guards and the memo stay at the caller.
  - `ownerArchiveSlug` (ownerarchive.go:72-75).
  - `landedPairReason` (landedpair.go:58-84). The tips fact carries "read", so the skips for git off and a gone worktree stay distinguishable.
  - `leftoverRequest` (dobbydeps.go:758-771). The kinds that are handed over or orphaned return before it.
  - `isTaskPair` (hubstop.go:204-217). The skips for an unreadable junction or origin stay at the caller.
  - `statusWorktrees` (status.go:113-118).
- Card 29 `pushBeamRefusal`: reachable. Both reads happen before the check today (deps.go:413-423), so no read order changes.
- Card 29 `parentUnmergedOf`: reachable. The closure stops at the first tip not held (deps.go:491-498).
- Card 29 `heldSlugsOf`: reachable.

**Findings**

1. **MEDIUM, design, card 11 (`11-farm-root-rules`, `scheduler.weigh` / `weighRoot`).** The card's split cannot keep where `s.trimmed` is cleared.
   - Today `s.trimmed = false` runs on every weigh that gets past the drain and trimming checks, including the unreadable-root, no-pressure and first-pass branches (scheduler.go:462-466).
   - The card moves the drain and trimming checks into `weighRoot`, which returns only `(admission, due)`. Its text says the caller "keeps clearing `s.trimmed` and reading `s.root.freeMB()` only when `weighRoot` says the check is due".
   - Clearing only when due leaves `trimmed` set after a weigh with no pressure. That state is common: a trim lifts the pressure, then a weigh with no hold runs. The next pressured weigh then skips the `trim:` first pass and goes straight to the busy check.
   - Clearing on every call instead would clear `trimmed` on a draining or trimming scheduler, which today returns before the clear.
   - Fix: `weighRoot` also reports whether the after-trim mark was consumed, meaning it passed the drain and trimming checks. The caller clears `s.trimmed` on that, separately from the due-check read.

2. **LOW, design, card 3 (`03-drift-step-rules`, `nextFreeBackup`).** The new fallback for a failed `os.ReadDir` keeps the old per-candidate `os.Lstat` loop (capture.go:265-274). So the numbering rule (`<base>.<n>` and its `.meta` both free) recurs on a path that does not go through `backupNumber`, and `TestStepRules` covers only one of the two copies.
   - The state it guards (a parent that can be searched but not listed) can occur only by an operator's permission change to a directory lym creates.
   - Fix: on that path, build `backupFacts` from per-candidate `Lstat` probes and call `backupNumber`. Or drop the fallback and return the read error to `backUpBaseline`.

Tool calls:
1. Read `connection.go`'s `beginProvision` and `deps.go`'s `PushBeam` and `ParentUnmerged` closures, to trace card 10's and card 29's refusal order; the reading manifest lacked them.
2. Read `remotecontrol.go`'s `orchHasRemoteControl`, to judge whether filling card 23's engine fact adds a read; the reading manifest lacked it.

I created no throwaway repository.
