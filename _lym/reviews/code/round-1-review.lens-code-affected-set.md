```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced everything outside the changed lines that reads, asserts or describes the behaviour the diff changes, and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. **`earlierLayoutLockFiles` plus the skip in `mayHoldWork`.** Anything that matches any listed name at any depth, in every store, is no longer counted as work.
   - `ignoredWork` (`clone.go:1158`) is the only caller of `mayHoldWork`. Its doc comment gains "and the lock files earlier layouts left". Covered.
   - `storeWorkOriginLacks` and `hubWorkOriginLacks` work through that caller and have no signature change. Their doc comments say "ignored files lym did not write" (`clone.go:1018`, `1091`), which is still accurate because earlier binaries wrote these files. Covered.
   - The CLI long help (`internal/fabriccli/fabric.go:70`) says "ignored files lym did not write in the code store, the records store or `_bolt`". Still accurate. Covered.
   - The `fabriccli` package doc (`internal/fabriccli/doc.go:23`) says the same. Covered.
   - The `fabricengine` package doc (`internal/fabricengine/doc.go:632-636`) is changed by the diff and names the new skip. Its summary sentence at line 632 is left behind; see finding F1.
   - Step F12 of `tools/sandbox/SANDBOX-FABRIC-SUITE.md:437-438` is changed by the diff. Covered.
   - `pattern/PATTERN-lym-files.md:88-102` (Tracked-file locks): the diff adds no `*.lock` or `*.swaplock` ignore and puts no lock beside a tracked file, so it does not conflict. Covered.
   - The list against history: it is identical to the `legacyLockFileNames` that `b261d82cc` added and `3d3b48127` removed (seen in `git show 3d3b48127`). The summary's claim holds. Covered.
   - No other production code refers to the list. The only other occurrence is the literal `swapLockSuffix` in `boardengine/store.go:30`, which writes under `.lym/locks` through `lock.TrackedLockPath`. Covered.
2. **The `_bolt` `written` list shrinks to `fabriclayout.BoardRenderManifestFile`** (`clone.go:1053`).
   - The fixture `leaveLymsIgnoredFiles` (`clone_singlerepo_integration_test.go:96-97`) still writes `board.lock` and `board.push.lock` at the Bolt root. They now pass through the new list instead of `written`, so the subtests at lines 380 and 481 that call it still prove a reset proceeds over them. Covered.
   - The `fabricengine` package doc line "In the Bolt checkout it skips the board's render manifest" (`doc.go:634`) is updated. Covered.
   - Production code still uses `fabriclayout.BoardWriteLockFile` and `fabriclayout.BoardPushLockFile` through `BoltLockPath` (in `bolt.go`, `pushclassified.go`, `junctionnames.go`, `heddleengine`, `heddlecli`). That behaviour is unchanged and the constants stay. Covered.
3. **The test move in commit `96abedfe2`.**
   - The leftovers move out of `leaveLymsIgnoredFiles` into the new subtest. `git show 96abedfe2` bears out the commit message's account.
   - Against the review base, the net diff only adds to the test. No assertion is removed or loosened. Covered.
4. **Commit messages and trailers.**
   - The `Root-Cause:` trailer on `510240bf4` names the skip set of `hubWorkOriginLacks`, which is the defect the diff changes.
   - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
   - The directive declares no PATTERN changes, so nothing has to land in `PATTERN.md` or `pattern/`. Covered.
5. **Repository rules.**
   - `PATTERN-code-conventions`: the names sit in one named var. They are frozen historical names, so they cannot go stale.
   - `PATTERN-lym-files`: no lock path is built. Covered.

**Findings**

- **F1.** Severity NIT, class `consistency`, at `internal/fabricengine/doc.go:632`.
  - The summary sentence "Every ignored path counts … except links and what lym writes itself" is left incomplete.
  - Two lines later the doc adds a third exception: lock files that "No current code writes" (`doc.go:635-636`).
  - So the summary contradicts the list beneath it.
  - Evidence: `doc.go:632` and `doc.go:635-636`, read in the span from 624 to 640.

The `doc.go:635` claim "In every store it skips" overstates what happens when a directory is wholly ignored. That is the code-correctness lens's behaviour finding; this doc follows the code, so I don't raise it here.

**Tool calls**
- Grepped `.md` and `.go` files for the leftover names and "earlier layout": the manifest held no docs or rule files that describe the reset skip set.
- Read `pattern/PATTERN-lym-files.md:88-104` and grepped the CLI and docs for the reset help text: the manifest held neither the rule's text nor the CLI help.
- Read `internal/fabriccli/fabric.go:62-76`, `internal/fabricengine/doc.go:624-640` and `git show 96abedfe2`: the manifest held only the doc's diff hunk, not the doc around it, and the net diff hid what the test move changed.
