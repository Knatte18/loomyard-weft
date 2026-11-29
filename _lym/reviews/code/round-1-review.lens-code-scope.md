```yaml
lens: code-scope
outcome: reported
```

code-scope lens: trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points.** The record has a `## Goal` and no `Added after Discussion` entries.
- **G1.** A poll of the overview where nothing changed costs almost nothing. The entry says every frame rebuilds the shed status of each run, the dobby view, the orch states and the beam parents, and that nothing is cached between polls.
- **G2.** Profile one overview process under load, with `pprof` or a CPU profile written on a signal, to find the hot reads.
- **G3.** Cache each input by its file's mtime or with `internal/fswatch`, so an unchanged poll costs almost nothing.

**Changes and what they trace to.**
- **C1.** `gitrepo.LogQuery.MessageFilter` and its check in `logEntry` (`internal/gitrepo/historyreads.go:134-136,221-223`) trace to G1, and through it to G3: they make the per-poll transition lookup cheaper. C2 relies on them.
- **C2.** `lastTransitionCommit` now uses `MessageFilter` with `Limit: 1` (`internal/fabricengine/handover.go:484-495`), which traces to G1.
- **C3.** The `OriginCodeTip` reading kept under the records and origin tip SHAs (`internal/fabricengine/originreads.go:123-171`, with the split into `readCodeTipFromHistory`) traces to G3. It keys on ref SHAs rather than file mtimes. The entry offers mtime or fswatch as an idea, not a requirement, so a SHA key is an acceptable stand-in.
- **C4.** The `HeadContains` answer kept per worktree path (`internal/fabricengine/warpforward.go:58-104`) traces to G3 the same way.
- **C5.** The paragraph added to `doc.go` (`internal/fabricengine/doc.go:155-158`) is forced by C3 and C4.
- **C6.** The two new tests in `codetip_integration_test.go`, the two `Log` rows in `reportreads_integration_test.go` and `gitkit.RemoveLooseObject` are forced by C1, C3 and C4.
- **C7.** Commit `5aaba9a86`, which re-breaks test doc comments, is forced by C6.
- No change traces to nothing, and no unrequested scope was found.

**Goal points and the changes that build them.**
- **G1:** C1, C2, C3 and C4, in part. The board reads, owner reads, pause-record reads and the second act-input read on each frame are left as they were (`_lym/landing/summary.md`, Design decisions, last bullet).
- **G2:** no change, and no recorded profile. The summary infers where the cost sits from the `ps` split between user time and children's time.
- **G3:** C3 and C4 for the two git reads. The other per-frame inputs get no new caching. The shed statuses and orch states already go through `statuspane.StatusCache` and `orchStateCache` (`internal/battencli/overview.go:398,419-420,526-530`).

**Findings**

1. MEDIUM, class `scope`. Location: `_lym/landing/summary.md`, the opening paragraphs and Design decisions.
   - **Summary:** G2's profile was never taken. The hot reads were picked by counting reads, not measured, and there is no after-change figure showing an unchanged poll now costs almost nothing.
   - **Evidence:** `_lym/discussion/decision-record.md:14` asks for a profile. `_lym/landing/summary.md` gives only `ps` user and children CPU seconds, and its last Design-decisions bullet asserts that "what remains is file reads" without a measurement.
   - **Fix:** take a CPU profile of an overview process on the current code under load, and record before-and-after CPU figures or the profile's top entries in the change description. Any remaining hot read that the profile shows is then either cached or named as left alone with its measured cost.

2. LOW, class `scope`. Location: `internal/fabricengine/originreads.go:98-117`, `OriginCodeTip`.
   - **Summary:** G1 and G3 are met only for the git reads. Each call to `OriginCodeTip` still runs `LoadConfig` and `RecordsRepoRoot`, and runs them three times per run per frame. The summary also leaves the board, owner and pause-record reads uncached on every frame.
   - **Evidence:** `originreads.go:102-109` and the summary's final Design-decisions bullet.
   - **Weight:** whether this falls short of "a poll where nothing changed costs almost nothing" hangs on finding 1's measurement, so this is LOW until a profile shows the cost.

Tool calls:
1. `grep` of the frame-building functions in `internal/battencli/overview.go`. My context did not show which per-frame inputs the overview already caches, and I needed that to judge G3's coverage.
