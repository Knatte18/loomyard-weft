```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked test seams and tier tags, doc text the card makes false, and whether the card can pass its own gate given the cards before it.

**Per card, each invariant checked**

- **Card 1**
  - Seams: held. Stopclass has no reflective seam test, and the leaf invariant is untouched.
  - Doc: held. The card edits `docs/overview.md`'s block, which `TestOverviewAutonomyTable_MatchesTheRenderer` compares.
  - Order: held.
- **Card 2**
  - Tier: held. `TestTickRecord_FreshUntilStaleAfter` is tier0 and spawns no git, so the hermetic TestMain guard (`cmd/lym/hermeticenv_test.go:71`) does not apply.
  - Doc: held. The card adds the new `doc.go` and extends the cache list in `PATTERN-lym-files.md`.
  - Order: held.
- **Card 3**
  - Seams: held. No reflective field-coverage test exists over `record`, `Request` or `Message`; the reflect uses in `journal_test.go` and `server_test.go` are DeepEqual only.
  - Doc: **broken**. Two doc comments become false and are not in the card's Edit list (finding 2).
  - File-length: **broken** (finding 1).
  - Order: held.
- **Card 4**
  - Tier: held. Both new tests are tier0. The file for `TestDaemonOptions_FallBackAfterTheModulesStaleBound` is unnamed, but `goclient_test.go` is a tier0 file in package `creelcli`.
  - Doc: held. `sweepNeeded`, `sweepOnce` and `doc.go` are edited.
  - File-length: **broken** (finding 1).
  - Order: held. It uses card 2's `StaleAfter` and card 3's `Fallback`.
- **Card 5**
  - Tier: held. The test is tier1, and orchroute already has `testmain_integration_test.go`.
  - Doc: held. `orchroute/doc.go` is edited.
  - Order: held. It uses card 1's row and card 2's tick record.
- **Card 6**
  - Compile: held. No test file calls `NotifyAsker(` or `NotifyFrom(` apart from the source-text scan, which still matches.
  - Doc: held. The file comment of `notify.go` is covered.
  - Order: held. It uses cards 2, 3 and 5.
- **Card 7**
  - File-length: held. `contracts/stencils/stencils.go` is outside `internal/` and `cmd/`, so it is not counted.
  - Doc: held.
  - Order: held. `orchcli` importing `autonomyengine` creates no cycle.
- **Card 8**
  - Tier and doc: held. The test is tier0 and the card extends `doc.go`.
  - Order: held.
- **Card 9**
  - Tier: held. The test is tier0 with no git and no spawn.
  - Doc: held.
  - Order: held. It uses cards 2, 3, 4, 7 and 8.
- **Card 10**
  - Tier: held. Both new tests are tier1.
  - Doc: **partly broken** (finding 3).
  - File-length: **broken** (finding 1).
  - Order: held.

**Findings**

1. **BLOCKING, design.** Cards 3, 4 and 10 grow Go files that sit exactly at their file-length ratchet entries, and no card cuts them back or moves the new code into another file.
   - `cmd/lym/filelength_test.go` lists these entries, each equal to today's line count:
     - `internal/beamcli/dobbydeps.go`: 1481 (line 31)
     - `internal/creelengine/fold.go`: 1004 (line 36)
     - `internal/creelengine/verbs.go`: 1599 (line 37)
   - Card 3 adds fields and branches in `verbs.go` (`PostTags`, `Store.storePost`) and `fold.go` (`Message`, `applyPosted`, `applyCarried`, `carryRecords`).
   - Card 4 adds to `fold.go` (`Message.Marked`, two new events in `pool.apply`, `carryRecords`).
   - Card 10 adds seam wrapping in `dobbydeps.go` (`hubDobbyDepsStarting`, `knockOffDeps`).
   - Under `PATTERN-file-length`, any growth fails the guard: the "ListedGrew" row at `filelength_test.go:135` shows it.
   - `internal/creelcli/cli.go` is at 980 lines, and card 6's `parentReceiver` and `postCmd` changes risk crossing the 1000-line cap.
   - Fix: each card names the new file that takes its added code, or a cut that keeps the listed file at or under its entry.
2. **MEDIUM, consistency.** Card 3 makes two doc comments in `internal/creelengine/verbs.go` false but does not list their symbols for editing.
   - `verbs.go:1055`, on `Store.AwaitsReply`: "A question a program holds is never chased, so it is not counted."
   - `verbs.go:1088`, on `Store.OpenQuestions`: "A question a program holds is not listed."
   - Card 3 widens `isOpenQuestion` so a rerouted question a program holds counts in both. Its Edit list names `isOpenQuestion` and `doc.go` only.
   - Fix: add `internal/creelengine#Store.AwaitsReply` and `internal/creelengine#Store.OpenQuestions` to card 3's Edit list, with the doc change.
3. **LOW, consistency.** Card 10 rewrites seven dobbyengine seam comments to say the line goes to the autonomy module, but leaves out `GateHoldDeps.Post`.
   - `internal/dobbyengine/gatehold.go:58` still says it "posts one line about the run slug to the nearest live orch", although card 10 wraps `GateHolds.Post`.
   - `internal/dobbyengine/doc.go:361`, `:423` and `:655` still describe `Deps.Notice` and `Triage.Post` posting straight to the orch. Card 10 lists that doc under Uses only.
   - Fix: add `internal/dobbyengine#GateHoldDeps` and `internal/dobbyengine/doc.go` to card 10's Edit list.

I created no throwaway repositories.

**Tool calls**

1. Test callers of `NotifyAsker`/`NotifyFrom`, reflect use in tests, the TestMain guards, and stale "program holds" doc text: the manifest had no caller list or invariant tests.
2. `cmd/lym/testmain_test.go` and reflective field-coverage lines: to check for a seam test over the new struct fields.
3. The scope of `hermeticenv_test.go`, reflect use in `journal_test.go`, and stencil directory registries: to settle the TestMain requirement for the new package.
4. `journal_test.go` carry tests, docs on open questions, `beamcli/doc.go` Tick text and `dobbyengine/doc.go` Tick text: to check doc text the cards change.
5. `docs/overview.md` creel text and per-verb tables: to see whether new verbs must join a table.
