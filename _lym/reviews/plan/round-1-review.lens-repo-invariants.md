```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. I checked seam tests, tier tags and test-isolation, the docs each card falsifies, and card order. The list per card comes first, then the findings.

**Per card: each invariant checked, held or broken**

- **01:** no seam struct. `TestConfig_PushTiming` is tier0, so a tier0 file is needed. Doc: the template comments are edited. Order: held.
- **02:** the `sheddriver.Deps` value fields sit in no reflective walk, so seams hold. Doc: `sheddriver/doc.go` is listed, but the hand-back row at `doc.go:42` is not named in the Intent (LOW, F5). Order: held.
- **03:** `RunView` and `WatchReading` sit in no reflective test, so seams hold. Doc: `dobbyengine/doc.go` is falsified with no card editing it (F4). Order: held, since card 2 runs first.
- **04:** broken. The new package `internal/pushledger` gets a test file and no `TestMain` (F1). Doc: the `lymdirs` doc and `docs/overview.md` are extended, held.
- **05:** the re-signed `NewDeps` has one production caller, `loomcli/pusher.go:85`, which the card lists, so that holds. Doc: `loomcli/doc.go` is listed only under Uses (F3). Order: held, since card 4 runs first.
- **06:** doc broken. The pusher verb's usage line at `loomcli/doc.go:225` is falsified by the new `--board`, `--landing` and `--push-now` flags, and the doc is only under Uses (F3). Tiers: held. Order: held.
- **07:** `fabricengine/doc.go` and `boardengine/doc.go` are edited, held. Order: held.
- **08:** `fabricengine/doc.go:140` stays true, held.
- **09:** doc broken. `pairteardown/doc.go:168` is falsified, and the doc is only under Uses (F2).
- **10:** held.
- **11:** held. It extends card 6's symbols, so order holds.
- **12:** seams held: `nilLegal` is edited for `landingshed.Deps` and the wiring tests stay. Reachability is broken: `fabricengine.ArchiveParentMerge` becomes test-only (F6). Doc: `loomcli/doc.go:242` is falsified (F3), and so is `fabricengine/doc.go:162` (F6).
- **13:** held, since card 12 runs first.
- **14:** seams held: `nilLegal` lists the seam and the path is a string. Doc: `lymdirs` doc is extended, held.
- **15:** held.
- **16:** held: `LandDeps` keeps its fields.
- **17:** held.
- **18:** `fabricengine/doc.go:351` stays true, held.
- **19:** tiers held: the new tier1 test fits `teardownpush_integration_test.go`, which is tier1. Doc: `battenshed/doc.go` and `runpusher/doc.go` are edited, held. `pairteardown/doc.go` is broken (F2).
- **20:** no reflective test covers `dobbyengine.Deps`, held. Doc: `dobbyengine/doc.go` is broken (F4).
- **21:** `TestSyncStatus` lands in `pushledger`, which has no `TestMain` (F1). The `reedengine` doc is not falsified; the card edits the `bar.go` file comment.
- **22, 23:** prose only, held.

**Findings**

- **F1.** BLOCKING, class design.
  - Location: `_lym/plan/04-push-ledger.md`
  - Summary: the new package `internal/pushledger` gets `ledger_test.go`, plus `TestSyncStatus` from card 21, but no card creates a `TestMain` support file. PATTERN-test-isolation requires a `TestMain` that calls `gitkit.HermeticGitEnv()` and `tmuxkit.Main`, and its scan enforces it, so card 4 cannot pass its own gate.
  - Evidence: `pattern/PATTERN-test-isolation.md:7` and `:16-17`; every existing package carries such a file, for example `internal/runpusher/testmain_test.go`.
  - Fix: card 4 creates `internal/pushledger/testmain_test.go`, with no tier, holding a `TestMain` that calls `gitkit.HermeticGitEnv` and then `tmuxkit.Main`.
- **F6.** BLOCKING, class consistency.
  - Location: `_lym/plan/12-finalize-local-landing.md`
  - Summary: card 12 deletes `loomcli#parentMergeArchiver`, the only production caller of `fabricengine.ArchiveParentMerge`. The function is left reachable only from `archiveparent_integration_test.go`, which breaks PATTERN-test-only-code, and `fabricengine/doc.go:162` still names it as a hand-over git step. No card deletes the function, its test or the doc clause.
  - Evidence: `internal/loomcli/landingdeps.go:928`; grep finds no other non-test caller; `internal/fabricengine/archiveparent_integration_test.go:18`; `internal/fabricengine/doc.go:162`.
  - Fix: card 12 also deletes `internal/fabricengine#ArchiveParentMerge` and `internal/fabricengine_test#TestArchiveParentMerge`, and edits the `fabricengine/doc.go` clause.
- **F2.** MEDIUM, class consistency.
  - Location: `_lym/plan/19-teardown-hands-to-dobby.md` (also cards 9 and 5)
  - Summary: `pairteardown/doc.go:168-169` says `PushRun` is "the push the background pusher, the teardown and the catch-up run", but card 19 ends the teardown's push. The doc's `RemovePair` and `EndForCancel` paragraphs (`:47-140`) do not mention the new `ErrLandingStands` refusal or the ledger entry's removal. Card 9's records hold is not described either. Every card lists `pairteardown/doc.go` only under Uses.
  - Evidence: `internal/pairteardown/doc.go:130`, `:140`, `:168-180`.
  - Fix: card 19 moves `internal/pairteardown/doc.go` to Edit and names those paragraphs.
- **F3.** MEDIUM, class consistency.
  - Location: `_lym/plan/06-pusher-target-kinds.md` (also cards 5 and 12)
  - Summary: two passages of `loomcli/doc.go` go stale with no card editing them.
    - Line 225 gives the pusher verb's usage as `--worktree &lt;code worktree&gt; [--slug &lt;slug&gt;]`, which card 6's new flags falsify.
    - Lines 241-242 say the landing's commits and pushes pass the pre-push reconcile, but card 12 removes the landing's pushes.
  - Cards 5, 6 and 12 list `loomcli/doc.go` only under Uses. Card 2 has it under Edit, but its Intent names only the `AnomalyTransientStop` paragraph.
  - Evidence: `internal/loomcli/doc.go:225-244`.
- **F4.** LOW, class consistency.
  - Location: `_lym/plan/20-dobby-push-summary.md` (also card 3)
  - Summary: `dobbyengine/doc.go` lists the tick's notices: run notices, the landing notice and the anchor-change silence. It gets neither the prime's push summary and all-clear from card 20, nor card 3's waiting run that owes no line. Both cards list the doc only under Uses.
  - Evidence: `internal/dobbyengine/doc.go:39`, `:114-126`.
- **F5.** LOW, class consistency.
  - Location: `_lym/plan/02-driver-network-wait.md`
  - Summary: `sheddriver/doc.go:42` keeps the rule row "such a failure past that cap: hand back with a notice naming the failing remote operation". Card 2's Intent rewrites only the paragraph at `:50-52` and leaves that row standing against the removed hand-back.
  - Evidence: `internal/sheddriver/doc.go:42`, `:50-52`.

Tool calls:
1. Grepped nine package `doc.go` files for push, teardown and notice text: my context held the docs' names but not their contents.
2. Grepped the reflective seam tests and the `envkit` `NilSeams`/`nilLegal` walk: needed to know which structs a reflective test covers.
3. Grepped the PATTERN-test-isolation, test-speed, lym-files and cli-cobra backgrounds: needed the `TestMain` and tier-file rules.
4. Located each edited test's file and tier: needed for the per-file tier invariant.
5. Grepped callers of the removed landing seams, `NewDeps` callers, and the `fabriccli` and `reedengine` docs: needed to check reachability after the deletions.
6. Read the `landingdeps.go` seam wiring, `pusherDeps`, and the `fabricengine/doc.go` clauses: needed to confirm `ArchiveParentMerge`'s only caller and the doc text.

I created no throwaway repositories.
