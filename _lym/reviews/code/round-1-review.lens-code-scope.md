```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal and listed what traces to nothing.

**Decisions** (decision record alone; the record has no `Added after Discussion` entries):
- G1, from `## Goal`/`## Idea`: skip the known leftovers of earlier layouts in the reset's work check, or remove them in a reconcile step, so a plain `--reset` passes on an old hub.

**Changes and what they trace to:**
- C1: `earlierLayoutLockFiles` plus the base-name skip in `mayHoldWork` (`internal/fabricengine/clone.go:51-63`, `:1196-1198`). Traces to G1, the skip option.
- C2: the Bolt store's `written` list shrinks to the render manifest (`clone.go:1053`). Forced by C1, because `board.lock` and `board.push.lock` move into the shared list.
- C3: the `ignoredWork` doc comment names the leftovers (`clone.go:1156-1157`). Forced by C1.
- C4: the package doc in `internal/fabricengine/doc.go`, near line 634. Forced by C1, since the old text ("Other lock files left there are still named") goes stale.
- C5: step F12 of `tools/sandbox/SANDBOX-FABRIC-SUITE.md`. Forced by C1, since the hand check's "no ignored file but…" clause goes stale.
- C6: the subtest `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft` in `clone_singlerepo_integration_test.go`. Forced by C1 as its test.

**Per decision:**
- G1 is built by C1, with C2–C6 forced by it. It is built for leftover files git lists one by one. The case where git lists a leftover's whole directory is a correctness question for the code-correctness lens, not a scope gap, so I note it here only.

**Findings:**

1. **LOW, scope.** Location: `internal/fabricengine/clone.go:1196`, with `clone_singlerepo_integration_test.go`, the new subtest's prime-worktree lines.
   - Summary: the skip also applies in the prime code store. No earlier layout left these names there hidden by an exclude, so that reach goes beyond the "known leftovers of earlier layouts" G1 licenses.
   - In the code store it silently deletes an operator's ignored file of a listed name, such as `board.lock`. The test fabricates the code-store case with its own `ignoreInStore(t, h.PrimeWorktree(), ".gitrepo-push.lock")`.
   - Evidence:
     - Commit `b261d82cc` says the names were excluded in "the weft repo's checkouts: in the Bolt root, and beside the review records of a run directory". Its `legacyLockFileNames` comment is at line 965 of `git show b261d82cc`.
     - The same commit's removed `Fabric.Status` doc (lines 714-718 of that show) says fabric "seeds a `.git/info/exclude` entry for it only on the weft worktree it owns". A warp-side `.gitrepo-push.lock` was therefore untracked, not ignored.
     - `seedWeftArtifactExcludes(weftPath)` in `3d3b48127` writes only the weft repository's exclude.
   - Fix: apply the skip only to the records store and the Bolt checkout, for example through a per-store flag in the `stores` table at `clone.go:1044-1054`. Drop the code-store lines from the subtest and from the summary's "every store" claim, and change the matching wording in `doc.go` ("In every store") to match.

No other change lacks a trace. No `Pattern-Departure:` trailer appears in the range.

Tool calls: none. Everything I needed was already in the inherited context.
