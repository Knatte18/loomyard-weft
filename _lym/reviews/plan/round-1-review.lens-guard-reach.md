```yaml
lens: guard-reach
outcome: reported
```

guard-reach: whether each guard, refusal or branch a card adds can be reached.

**Per guard: reachable or not**

- **Card 11, `gitQueryError`, branch 1 (set `GitFailure` outranks quarry's answer):** reachable. A git that removes itself or dies by a signal leaves `quarryGit.failure` set (`internal/planglyph/repo.go:80-81`), and card 12's hostile-git test drives it under both `Delta` and `EncloseAt`. Only `Delta` (`delta.go:32`) and `EncloseAt` (`repo.go:200`) read `git.failure`, so the decision does not recur unguarded. `openRepo` (`repo.go:48`) throws the runner away.
- **Card 11, branch 2 (`QuarryErr` → `ErrQuarryUnavailable`):** reachable through a bad revision, today's `TestRealGitDelta` and `TestEncloseAt` subtests.
- **Card 11, branch 3 (`CountedAs` set and length mismatch):** reachable only from `EncloseAt`, by design, and the same as today's check at `repo.go:211-212`. `resolveTargets` keeps its own coverage guard at `repo.go:102-109`; that is a separate, already guarded site.
- **Card 11, branch 4 (nil):** reachable.
- **Card 28, `concludeHalf`, seat not stopped outranks not started:** reachable. `seatengine` joins a start error with stop errors (`internal/seatengine/engine.go:314-317`), so both classes can be set at once, and a failed stop is always wrapped in `ErrSeatNotStopped` (`engine.go:399`).
- **Card 28, not started without a setup screen:** reachable through a start error wrapping `ErrNotStarted` (`fix_test.go` row "a provider that never came up").
- **Card 28, requirements unmet under a fix fan:** reachable only for the fix half, as today (`fix.go:362`). For a review, or a single fixer, it falls to the generic wrap (`fix_test.go:315` row).
- **Card 28, any other run error:** reachable, a setup screen included.
- **Card 28, review not done with `keepAssistReports` still due:** reachable; it matches `review.go:291-295`.
- **Card 28, fork audit for a done fixer under a fix fan (violation, count warning, nil audit):** reachable. `auditFixRound` returns each one (`cluster.go:940-969`). The `ErrSeatNotStopped` check at `internal/burlerengine/resume.go:44` (`probeHalf`) is a probe's decision, not the conclusion, so the site does not recur outside the card's scope.
- **Card 28, review gate failed (reason, or findings alone), fix gate failed, acceptance due:** reachable; they match `review.go:296-303` and `fix.go:383-390`.
- **Card 29, run-error rows driven through the engine:** reachable. `fakeShuttle.stopErr` and `stopErrGuid` make a handle's `Stop` fail (`engine_test.go:165-215`), which real `seatengine` wraps in `ErrSeatNotStopped`. `halfScript.startErr` reaches the not-started, setup-screen, requirements-unmet and generic branches (`engine_test.go:375-387`).
- **Card 7, origin-record heal step:** reachable. `lym loom step` runs `seedAndCommitBootstrap(slug, c.parentFlag)` before `reed.Up` (`arm.go:720-733`). The tapestry seed and the existing status file pass the stored-record check and `ErrSeedExists`, and step 3 commits on every call (`sharedbootstrap.go:178`).
- **Card 7, stencil-pin step, re-entry side (`seedErr` is `ErrSeedExists`, so no write):** reachable. The first entry leaves the status file in place, so the second entry is a re-entry.
- **Card 7, stencil-pin step, first-seed side (`seedErr == nil` writes the pins):** the branch is reached, but its effect cannot be observed in the state the step inherits. See finding 1.

**Findings**

1. **MEDIUM, class design, `_lym/plan/07-loomcli-badreed-steps.md` (step 2, the first-seed-only stencil pins).**
   - **Summary:** the step cannot tell whether its own first seed wrote the pins. Earlier steps of `TestLoomVerbsOverABadReedPair` already seeded the status file on a first start, which wrote a pins file. Dropping the status file removes neither that file nor the seed, and `writeStencilPins` fails silently.
   - **Effect:** "pins equal the first seed's" can pass on pins an earlier step left. Today's test starts from a bare temp dir with no pins file.
   - **Evidence:** `requireStartRefusedAtReedUp` asserts the status file is seeded on start (`internal/loomcli/smoke_prebootstrap_integration_test.go:114-125`). The pins are written on every first seed (`internal/loomcli/sharedbootstrap.go:170-176`). A hash or write failure only logs a warning and returns (`internal/loomcli/stencilpins.go:22-31`). `dropStatus` removes only the status file (`smoke_prebootstrap_integration_test.go:82-87`). The old test begins with no pins at all (`stencilpins_integration_test.go:30-64`).
   - **Fix:** the step removes `shedrun.StencilPinsFile(loc, shedrun.SelfRunID)` along with the status file before its first `lym loom step`. It then asserts the pins exist and equal `stencilpins` computed over the hub's stencils directory before the edit, and still equal that after the edit.

No other guard or branch a card adds is unreachable, and no guarded site recurs unguarded.

**Tool calls**

1. `loomcli` `writeStencilPins`, `refuseMissingStoredRecord` and shedrun's pins functions: the manifest held the guard around the write but not the write's failure handling or the stored-record check on the step's path.
2. Grep for the run-error classes in burlerengine, the `openRepoWithGit` and `.failure` callers in planglyph, and `ErrSeatNotStopped` in seatengine: to find any guarded site that recurs outside the cards' targets.
3. `burlerengine/resume.go:30-60` and `seatengine/engine.go:295-330`: whether the resume site is the same decision, and whether "not stopped" and "not started" can occur together.

I created no throwaway repository.
