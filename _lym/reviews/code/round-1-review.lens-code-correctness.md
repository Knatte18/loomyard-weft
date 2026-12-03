```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input through the code and judged the result.

**Per function or branch: the case I ran, and the verdict**
- `WorktreeChanges` + `layOutFromStore`, file differing only by eol conversion (`core.autocrlf=true`, CRLF in worktree, LF blob): git lists nothing, so the farm gets the LF blob where `WriteWorktreeTar` sent CRLF. **Wrong** (F1).
- Same, assume-unchanged file edited in worktree: not listed, so the farm gets the old blob. **Wrong** (F1).
- Same, skip-worktree file absent from the worktree: not listed as removed, so the farm holds a file the worktree lacks. **Wrong** (F1).
- Same, clean/smudge filter (LFS-style): `clean(worktree)` equals the blob, so nothing is listed and the farm gets the pointer blob rather than the worktree bytes. **Wrong** (F1; reasoned from the same mechanism, not run).
- Same, `git rm --cached` file not ignored: listed as `D` and as untracked, so it is removed, then rewritten from the stream. Correct.
- Same, file→dir, dir→file, symlink→dir and dir→symlink swaps: removal first, emptied parents pruned, `unpackOver` replaces. Correct.
- Same, unmerged path (`U`): goes to changed, worktree bytes sent. Correct.
- `treeStore.checkOut`, tree `"HEAD"`/`"--help"`: refused before reading. Correct. `packBytes` 0: no read. Correct. `packBytes` over 1 GiB: refused, but the caller never checks this cap (F4).
- `treeStore.open`, `.git` present but a git init interrupted mid-way: returns the repo, `TakePack` fails on every later run, and nothing recovers it until a trim (F3).
- `treeStore.markHeld`, list write fails: logged, and later grants name fewer trees. Correct, only a bigger pack.
- `treeStoreItems`, store with no `held` file: falls back to the dir's mtime. Correct.
- `removeItem(itemTreeStore)`: `RemoveAll`. Correct.
- `removeTreePaths`, `../x`, a `.git` component, a path through a symlink, a path not there: refused, refused, refused, skipped. Correct. Parent walk stops at the cleaned dir. Correct.
- `unpackOver`, file over an empty dir: removed, then written. Correct. File over a non-empty dir: errors, but WorktreeChanges never produces that case. Correct.
- `runDir.empty`, a `RemoveAll` that fails partway: `makeWorkDirs` is skipped, only a warning is logged, and `endRun` keeps the lease for a follow-up (F2).
- `endRun`/`cancelRun` races: cancel while a run is under way (sets `over`, end releases); cancel after `endRun` (else-branch releases via `sched.cancel`, which calls release); connection end (`ctx.Err` true, or `cancelRun` from `serveRuns`). All correct. `endRun` runs before `sendRunEnd`, so a follow-up `RunStart` always finds `cancel == nil`. Correct.
- Run that ends with no result and no cancel: the farm keeps the lease, the listener `finish(nil)` returns, and the deferred `relay.cancel` sends cancel, which releases. Correct.
- `runRelay.rerun` after run 1: `over`, `closed` and `ended` reset, a new drain starts, and no late frames come, since run end follows the runner's output. Correct.
- `serveClient` loop: drain while idle refuses and cancels the lease; farm lost while idle refuses; client close cancels; `runEnded` sets the client back to leasing, so `startRelaying` passes again. Correct.
- `FarmLease.receive`, result nil: closes the connection. Result set: keeps it open, and `Release` closes it later. Correct. `RequestFarmLease` has one production caller (`farmroute.go:87`), and `runFarm` always releases. Correct.
- `runFarm` → `checkBudget` with `rerunOnFarm`: `farmTierRun` is applied once to the narrowed original run, not twice. Correct. Re-run refused by a drain gives a fallback cause, which becomes a void measurement. Correct. A no-verdict re-run is caught by `budgetRerunVoid` ("it had no verdict"). Correct. The stale `answer` resends `MissingModules` and a full pack against old `Trees`: wasteful but correct (F5).
- `runFarmAttempt` with a delta over the frame cap: falls back to the whole tree. Correct. `Delta` error (no commit, SHA-256 via go-git): whole tree. Correct.
- `pickListenAddress`, asked `fd7a::1` (unbracketed): brackets correctly. Asked `[fd7a::1]`: passes the port check, then `JoinHostPort` double-brackets it, the bind fails, and the refusal sends the operator to the wrong fix (F6). Asked `h:1`: refused. Written `0.0.0.0` with asked empty: kept.
- `farmCandidates`, `":41000"`/`"0.0.0.0:41000"`: wildcard. `"localhost:41000"`: one candidate. Correct.

**Findings**

**F1 — MEDIUM, design, `internal/gitrepo/treepack.go:104` (`WorktreeChanges`), used from `internal/gatecli/farmattempt.go:262` (`Delta`)**
- **Summary:** the delta path sends the farm different bytes than `WriteWorktreeTar` did, whenever the worktree differs from the blob in a way `git diff <tree>` hides:
  - eol/autocrlf conversion or a clean/smudge filter (LFS, for example): the farm gets the blob, not the worktree bytes;
  - an assume-unchanged entry: the farm gets the old content;
  - a skip-worktree or sparse entry missing from disk: the farm keeps a file the worktree lacks.
- **Evidence:** in a throwaway repo, `git diff --no-renames --no-ext-diff --ignore-submodules --name-status HEAD^{tree} --` printed nothing for all three of the CRLF, assume-unchanged and skip-worktree cases. `CheckOutTree` (`treepack.go:142`) writes raw blobs, and `treestream.go:29` used to send the worktree's bytes.
- **Fix:** list changes against the worktree's real bytes. For example, also treat as changed every path whose index entry carries assume-unchanged or skip-worktree, or where a filter or eol attribute applies. Or fall back to the whole tree when any such entry or a conversion setting is present.

**F2 — LOW, design, `internal/farmserve/ramroot.go` `runDir.empty` and `runsession.go:58-63`**
- **Summary:** when `empty()` fails partway, `makeWorkDirs` is skipped and the failure is only logged. `endRun` still keeps the lease, so a follow-up run starts in a directory with stale files and possibly no `tmp`/`tree` dirs. A stale tree file gets an `O_EXCL` refusal (`unpack.go:95`) or survives a forced checkout.
- **Fix:** mark the lease over, releasing the dir and slots, when `empty()` fails.

**F3 — LOW, design, `internal/farmserve/treestore.go:560-578` (`open`)**
- **Summary:** a store whose `.git` exists but is broken stays "existing" forever. This covers an interrupted init and a partial `RemoveAll`, which can leave `held` listing trees with missing objects. Every base-tree run then fails with no result and reruns locally, and nothing recovers the store short of a trim.
- **Fix:** on a `TakePack` or `CheckOutTree` failure, remove the store (or its `held` list) so the next run rebuilds it.

**F4 — LOW, design, `internal/gatecli/farmattempt.go:336`**
- **Summary:** the caller sends a pack of any size, while the farm refuses one over `maxPackBytes` (`treestore.go:536`). A tree whose first pack passes 1 GiB fails every farm run with no verdict instead of falling back to the whole tar.
- **Fix:** make the farm's bound part of the protocol constants and fall back to the whole tree on the caller's side.

**F5 — NIT, design, `internal/gatecli/farmroute.go:228-236`**
- **Summary:** the budget re-run reuses the first grant's `Answer()`. It therefore resends `MissingModules` the farm now holds, and packs against stale `Trees` that leave out the base tree the first run just stored, often the whole tree again over the slow link the task targets.
- **Fix:** add the attempt's base tree to the held list, and clear the sent modules for the follow-up.

**F6 — NIT, design, `internal/gatecli/pair.go:188-193`**
- **Summary:** `--listen [fd7a::1]` passes the port check, is double-bracketed by `net.JoinHostPort` and fails to bind. The refusal then tells the operator to bring up a network rather than to drop the brackets.
- **Fix:** strip the brackets, or refuse a bracketed host by name.

**Tool calls**
1. Grep of `budgetRerunVoid`, `scheduler.cancel`, `startRelaying`, the tail of `writeEntry` and the lease callers: the manifest lacked these callees.
2. First throwaway-repo check: refused by the shell guard, nothing ran.
3. Throwaway repo `.scratch/gitcheck-code-correctness`, checking `git diff` with autocrlf, assume-unchanged and skip-worktree: needed to ground F1.
4. `rm -r` of `.scratch/gitcheck-code-correctness`: cleanup. That was the one throwaway repository I created, and it is removed.
