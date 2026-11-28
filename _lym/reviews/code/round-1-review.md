---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/clone.go#ignoredWork
    summary: A wholly ignored directory that holds only leftover lock files is still named as ignored work, so a plain --reset on such an old hub is still refused.
    fix: "In `ignoredWork` (internal/fabricengine/clone.go), when an entry ends in `/` and `holdsWritten` is false, list its files with `ignoredPaths(dir, \"--\", \":(literal)\"+entry)`. Drop the directory entry when that list is non-empty and every file in it has a base name in `earlierLayoutLockFiles`. Otherwise keep the directory as one entry, as today. Add a subtest row, or extend `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft`, that writes `_lym/runs/old/settle-record.json.lock` under `h.PrimeRecords()`, in a directory with no other file, and asserts the reset proceeds."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/clone_singlerepo_integration_test.go:493
    summary: No test places a listed lock file below a store's root, so the base-name match the design rests on (record locks beside records under _lym) is unpinned.
    fix: "In `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft`, also write `_lym/runs/old/settle-record.json` and `_lym/runs/old/settle-record.json.lock` under `h.PrimeRecords()`, and commit and push the record (via `gitkit.Git` add/commit, then `pushRecordsStore`) before the reset, so git lists the lock file by itself and changing `path.Base(trimmed)` to `trimmed` in `mayHoldWork` fails the test."
  - id: F3
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/clone.go#hubWorkOriginLacks
    summary: The skip also applies in the prime code store, where no earlier layout left these names ignored, so an operator's ignored file of a listed name there is now deleted unnamed.
    fix: "Add a field to the `stores` table in `hubWorkOriginLacks` saying whether a store may hold earlier layouts' lock files, true for the records store and the Bolt checkout and false for the prime code store. Pass it through `storeWorkOriginLacks` and `ignoredWork` to `mayHoldWork`, and apply the `earlierLayoutLockFiles` skip only when it is set. In `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft`, drop the two `h.PrimeWorktree()` lines. Change doc.go's \"In every store\" to name the records store and the Bolt checkout."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/clone_singlerepo_integration_test.go:345
    summary: No test pins that an ignored directory with a listed name stays counted as work, so dropping the trailing-slash guard in mayHoldWork goes undetected.
    fix: "Add a row to the refusal table of `ResetOfAHubHoldingWorkOriginLacksIsRefusedAndKeepsTheHub` that excludes `board.lock` in `h.PrimeRecords()` and writes `board.lock/kept.txt` under `h.BoardDir()`, and asserts the refusal names `board.lock/`."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/doc.go:632
    summary: The doc's summary sentence says every ignored path counts except links and what lym writes itself, yet three lines later it adds a skip for lock files no current code writes.
    fix: "In internal/fabricengine/doc.go, extend the sentence \"Every ignored path counts, since git cannot tell output from work, except links and what lym writes itself.\" to end \"except links, what lym writes itself and the lock files earlier layouts left.\""
---

### [MEDIUM] A directory holding only leftover locks still refuses the reset

**Location:** `internal/fabricengine/clone.go#ignoredWork`, with the guard at `internal/fabricengine/clone.go:1196`.

**Issue:** `mayHoldWork` skips a listed name only when the entry does not end in `/`, and `ignoredWork` expands a directory entry only when it holds a written path.
With git 2.53, `git ls-files -z --others --ignored --exclude-standard --directory` lists `_lym/runs/b/` for a directory whose only file is an excluded `settle-record.json.lock`, which was probed in a throwaway repository.
That entry passes every skip and is named as work.
The earlier layout kept review-record locks beside their records under `_lym`, so a run directory whose records are gone leaves this shape.
The board entry asks that "a plain reset passes on an old hub", and doc.go claims that "In every store it skips the lock files earlier layouts kept beside the files they guarded".
Both fail for this shape.

### [MEDIUM] The nested-location match has no test

**Location:** `internal/fabricengine/clone_singlerepo_integration_test.go:493`

**Issue:** Every leftover the new subtest writes sits at its store's root: the prime, the Bolt checkout and the records store.
The summary justifies matching by base name "anywhere in a store" with the record locks that sat under `_lym`, yet no row puts a lock below a root.
Replacing `path.Base(trimmed)` with `trimmed` in `mayHoldWork` passes every test.

### [LOW] The skip reaches into the prime code store

**Location:** `internal/fabricengine/clone.go#hubWorkOriginLacks`

**Issue:** `b261d82cc`'s `legacyLockFileNames` excluded these names only in the weft repository's checkouts: the Bolt root and beside a run directory's review records.
Its removed `Fabric.Status` doc says the exclude was seeded "only on the weft worktree it owns", so a warp-side `.gitrepo-push.lock` was untracked, not ignored.
The board entry licenses skipping "the known leftovers of earlier layouts", and no such leftover sits ignored in the code store.
The test builds that case with its own exclude on `h.PrimeWorktree()`, and its comment says an earlier layout did so.
The summary's "To check by hand" names the cost: an operator's ignored `board.lock` in the code store is now removed unnamed.

### [LOW] The directory guard has no test

**Location:** `internal/fabricengine/clone_singlerepo_integration_test.go:345`

**Issue:** The summary says "A directory entry never matches: only a file of a listed name is skipped".
No row writes an ignored directory with a listed name, so removing `!strings.HasSuffix(entry, "/")` from `mayHoldWork` passes every test.

### [NIT] The package doc's summary sentence omits the new exception

**Location:** `internal/fabricengine/doc.go:632`

**Issue:** "Every ignored path counts, since git cannot tell output from work, except links and what lym writes itself" is followed by the new lines saying it skips earlier layouts' lock files, which "No current code writes".
The sentence's exception list no longer matches the lines beneath it.

## Rejected

- Focus 1, a missing or extra name on the list: `earlierLayoutLockFiles` is identical to `legacyLockFileNames` from `b261d82cc`, the names the exclude seeding wrote until `3d3b48127`. The `*.lock` and `*.swaplock` wildcard lines were removed before that, so other old locks show as untracked, not ignored, and lie outside the ignored-files check.
- Focus 2, current code writing a listed name: `board.lock`, `board.push.lock`, `board.json.swaplock` and the record locks are now written only under a checkout's `.lym/locks` (via `lock.TrackedLockPath` and `lock.TrackedFileLockPath` on `_lym` files), which `mayHoldWork` already skips. The comment's claim is about locks kept beside the files they guard, and it holds.
- Merge danger `two-way` / `fabric`: the diff deletes nothing itself and changes no record, board or config format. It only lets an operator-invoked `--reset` proceed. The one unnamed deletion it adds is the code-store reach, raised as F3.
- Root-Cause trailer: it names the narrow skip set of `hubWorkOriginLacks`, which is the defect the diff changes, not a symptom.
- Loosened checks: the test file's net diff only adds lines. `board.lock` and `board.push.lock` still sit in `leaveLymsIgnoredFiles` and are now skipped through the new list.
