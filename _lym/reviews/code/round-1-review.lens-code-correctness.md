```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the functions and branches the diff adds or changes.

**Per-function list (case run → verdict)**

- **`gitrepo.Log`, `MessageFilter` nil:** `logEntry` skips the filter, so the result is unchanged. Correct.
- **`gitrepo.Log` with `FirstParent`, a filter and `Limit` 1, on M→B→A where the filter rejects M:** it visits M (rejected), then B (kept, count 1, `ErrStop`) and returns [B]. It reads nothing past B. Correct.
- **Same query, but B's parent object is missing:** it now returns [B] with no error, where the old full walk failed. That is a strict improvement and leaves the newest-match result the same. Correct.
- **Same query, with `Since` set after B's commit time:** it breaks at B before calling `visit` and returns [] (found false). That matches the old behaviour. Correct.
- **`gitrepo.Log`, full walk with a filter and `Limit` 1:** M is rejected and S is kept, then `ErrStop`. go-git's `ForEach` turns `ErrStop` into nil, so the result is [S] and the test row's `shaS` is right. Correct.
- **`gitrepo.Log` with a filter and `PathPrefix`:** the filter runs first, and a rejected commit never pays for its changed paths. The prefix keep rule is unchanged. Correct.
- **`lastTransitionCommit`, no commit marks the slug:** an empty slice gives (zero, false, nil). Correct.
- **`lastTransitionCommit`, two transitions of the slug:** the newest is first on the first-parent line, which is the same commit the old loop returned first. Correct.
- **`lastTransitionCommit`, `Log` error:** it wraps the error as before. Correct.
- **`readCodeTipAt`, origin code ref absent:** `originTip` is "", the key is compared, and on a miss `readCodeTipFromHistory` sets `Missing` true when a tip exists. Correct.
- **`readCodeTipAt`, `RefSHA` fails with an error other than ref-not-found, for a slug whose records hold no transition:** it now returns that error, where it used to return the zero reading without reading the ref. This is an error-path change (finding F3).
- **`readCodeTipAt`, a hit with equal `recordsTip` and `originTip`:** it returns the kept reading, whose inputs are the same commits. The `Machine` field also depends on config read inside `originStatusBytesAtTip` (`RepoWiredNames`, `AnchorRel`), which is not in the key (finding F2).
- **`readCodeTipAt`, `readCodeTipFromHistory` fails:** nothing is kept and the error is returned, so the cache stays consistent. Correct.
- **`readCodeTipAt`, two goroutines miss on the same key:** both compute, and the last write wins with a reading valid for its own tips. Correct.
- **`readCodeTipFromHistory`, tip not held locally while `originTip` is set:** `isAncestorOrEqual`'s `cat-file` fails, so held is false and `Missing` is true. That matches the old behaviour. Correct.
- **`readCodeTipFromHistory`, transition with an empty Warp-SHA:** it returns the zero reading, which is then kept. Correct.
- **`fabricengine.HeadContains`, unborn HEAD:** it passes through to `gitrepo.HeadContains`, which answers false or `ErrInvalidSHA` as before. Correct.
- **`fabricengine.HeadContains`, invalid sha with a valid HEAD:** a miss, then `ErrInvalidSHA`, and nothing is kept. Correct.
- **`fabricengine.HeadContains`, sha absent locally:** it answers false and keeps it. Without a shallow clone, an ancestor of an unmoved HEAD is always present, so the answer stays true. Correct.
- **`fabricengine.HeadContains`, HEAD moves H→X→H while the walk runs:** the walk reads HEAD itself (`blobread.go:89`) and answers for X, the check after the walk sees H, and the answer is kept under H (finding F1).
- **`fabricengine.HeadContains`, second `CurrentSHA` fails:** the answer is returned and not kept. Correct.
- **`gitkit.RemoveLooseObject`, linked worktree:** `--git-path objects` resolves to the common directory, which is absolute for a linked worktree and relative for a main one, joined to dir. Correct.

**Findings**

1. **F1 — LOW, design.** `internal/fabricengine/warpforward.go:93-100`
   - The before-and-after HEAD check cannot catch a HEAD that moves and moves back during the walk.
   - The walk reads HEAD again on its own (`internal/gitrepo/blobread.go:89`), so it can answer for an intermediate commit X.
   - That answer is then kept under H and handed out for H until HEAD moves.
   - The window is narrow, but the kept answer is wrong for the life of the process.
   - Evidence: `warpforward.go:78`, `:93`, `:98`; `blobread.go:89`.

2. **F2 — LOW, design.** `internal/fabricengine/originreads.go:155-172`
   - The kept reading's `Machine` is decoded from the status record at a path built from `RepoWiredNames(prime)` and `prime.AnchorRel` (`originreads.go` `originStatusBytesAtTip`, around lines 69-76).
   - `codeTipKey` and `keptCodeTip` hold neither, and the new doc comment says the reading is "a function of the commits its two tips name".
   - A config change in a long-lived process leaves `Machine` stale while the refs stay put.
   - Evidence: `originreads.go:161`, `:172`, and the `originStatusBytesAtTip` body.

3. **F3 — NIT, design.** `internal/fabricengine/originreads.go:150-157`
   - The origin code ref is now read before the history.
   - For a slug whose records name no transition or tip, an unreadable code ref or checkout now fails `OriginCodeTip`, where it used to return the zero reading.
   - The summary mentions the extra read's cost but not the new failure.
   - Evidence: `originreads.go:150-157`; the old code read the ref only after a tip was found (diff `001`, lines 184-191).

Tool calls:
- One grep for line numbers in `warpforward.go`, `originreads.go`, `historyreads.go` and `blobread.go`. My context held the code without line numbers, which the evidence needs.
