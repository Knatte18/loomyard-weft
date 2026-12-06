```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, I looked for what calls, reads or asserts it and checked whether the diff left any of it wrong.

**Per change, the affected set and whether it is covered:**

- **New package `internal/gatecore`** imports only the standard library in production. Its tests also import go-cmp, `tiergate` and `tmuxkit`, which is allowed.
  - `docs/overview.md:326` lists it. Covered.
  - `pattern/PATTERN-leaf-packages.md:195-201` lists it. Covered.
  - The one-line `PATTERN-leaf-packages` entry in `PATTERN.md:17` names only `fabriccore` and `fabriclayout` as doing no I/O. `farmcore` is not named there either, so leaving `gatecore` out matches the repository's practice. Covered.
  - Some leaf packages have an import-enforcement test (fabriclayout, fabriccore, fabricvocab); `gatecore` has none. `farmcore` has none either, and the entry is not marked "(test)". Consistent with the repository.
- **Shorter `tierrun.go`.** The ratchet entry in `cmd/lym/filelength_test.go:41` is 1065, and `wc -l` gives 1065. Covered.
- **Symbols removed from gatecli:**
  - `greenForCall`, `callExit`, `mergeGuards`, `guardsByTier`, `markedInTargets`, `targetNamesDir`, `guardPackages`, `oneTestCall`, `releaseLine`, `requireNoDetachDir`, `TestGoJSONCounter_MarksTheFailureOfAKilledTestBinary`: nothing outside `gatecore` still references them in Go, docs or pattern.
  - The `baseGroup` struct became `gatecore.BaseGroup`. Its other caller, `dotnetscope.go:87-93`, was updated to `.Tiers` and `.Base`. Covered.
- **Type change from `impactset.GuardTest` to `gatecore.GuardTest`** in `dropUnconcernedWatched`: its caller `guardscan.go:665` and `scope_test.go:41` were both updated. Covered.
- **`frontDecision` now takes `gatecore.CapEntryFacts`:** both callers were updated, `cardverify.go:153` and `detachfront.go:288`. Covered.
- **Phase and verb constants now aliased to gatecore** (`detachrun.go:55-67`): the values are the same, so readers of the phase file see no change. Covered.
- **Removed top-level test names:** none of them is referenced in `docs/`, `pattern/`, `PATTERN.md`, `internal/` or `cmd/` outside `docs/research/`. Covered.
- **Moved functions such as `frontDecision`, `markedScope`, `answerRunGoing` and `finishTierRun`:** no doc or pattern file names them. Nothing to update.
- **Refusal and stderr texts and the status envelopes** moved into gatecore. In the code I read they are byte-identical, so no test, doc or stencil that asserts them is invalidated.
- **Research docs:** the `docs/research/README.md` index entry and the study's preamble `outcome` changed together, as `PATTERN-research-preamble` requires. Covered.
- **Commit messages and departures:** no commit in the range carries a `Pattern-Departure:` trailer, and none is needed for this lens. The directive declares no PATTERN changes, so there is nothing to check for landing.

**Findings:** none.

**Tool calls:**
1. Grep for references to the removed symbols, the PATTERN.md and leaf-pattern lists, docs naming gatecli, and gatecli file lengths. The context had no search for callers outside the diff.
2. The head of `pattern/PATTERN-leaf-packages.md`, plus doc and pattern references to the moved functions. The context lacked the pattern file's rules and any reverse references.
3. Locate the leaf import-enforcement tests and PATTERN.md's leaf line, to see whether a scan list needed `gatecore`.
4. List the `farmcore` and `gatecore` directories, and start a per-name search for removed test names. That search hit the 120s timeout and was moved to the background, where it was left running. It only reads.
5. One batched search for the removed top-level test names across docs, pattern and code, to find stale references to cut tests.

I created no throwaway repository.
