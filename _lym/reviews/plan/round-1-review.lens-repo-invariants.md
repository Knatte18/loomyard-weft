```yaml
lens: repo-invariants
outcome: reported
```

Task: repo-invariants lens. For each card, check test seams, tier tags, doc text the card falsifies, and card order.

**Per-card invariants**

- **Card 1**
  - Test seams: held. There is no reflective seam test in tenting.
  - Tier tag: held. `TestGitShimDirs` is tier0 and not parallel.
  - Doc text: `lymdirs/doc.go` and `PATTERN-lym-files.md` are listed, so held. Broken: the `internal/tenting` tree line in `docs/overview.md:428` doesn't name the shim paths, and no card lists it (F1).
  - Order: held.
- **Card 2**
  - Tier tags: held. The tier0 and tier1 tests are distinct.
  - Doc text: held. `gitexec/doc.go:116` ("runs git itself") is listed.
  - Order: held, after card 1.
- **Card 3**
  - Test seams: held. There is no reflective test over `strandbroker.Facts` or `fabricengine` structs, and `gitrepoPinnedRunBoundMethods` is listed.
  - Doc text: held. Both doc.go files are listed.
  - Order: held. It builds on the ahead dependency.
- **Card 4**
  - Test seams: held. No reflective test exists over `Request`, `Answer`, `Facts` or `Action`.
  - Doc text: `PATTERN.md:67`, `pattern/PATTERN-strand-broker.md:4` and `:18`, and `strandbroker/doc.go` are listed, so held. Broken: `docs/overview.md:432` names "the four requests (start, list, end, relaunch)" and no card lists it (F1).
  - Order: held, after card 3.
- **Card 5**
  - Doc text: held. `creelengine/doc.go:308` and `:330` are listed.
  - The "Creel's client retry" section of `PATTERN-strand-broker` stays true: it states the retry, not the drop text. Held.
  - `docs/overview.md:765` describes a strand call's cap with `lym shuttle join`, which is still true for strand verbs. Held.
  - Order: held.
- **Card 6**
  - Tier tag: held. `TestRead` is tier0.
  - Doc text: held. The new package's `doc.go` is created.
- **Card 7**
  - Tier tags: held. `testmain_test.go` is untagged, as `TestMain` must be, and `TestRun_…` is tier1.
  - CLI tree test: held. `TestCLITree_EveryCommand` (`cmd/lym/clitree_test.go:103`) asks a command only for a Short. A hidden verb is skipped in the Available-modules check (`clitree_test.go:39`), and audience `internal` is required for hidden verbs (`:221`), which the card sets.
  - Doc text: `PATTERN.md` and `PATTERN-gitrepo-client-boundary.md:93` are listed, so held. Broken: the `docs/overview.md` package tree (around `:400`–`:432`) gains no entries for `internal/gitshim` and `internal/gitshimcli` (F1).
- **Card 8**
  - Tier tag: held. The new test is tier0 and not parallel.
  - Doc text: broken. `docs/overview.md:789`–`:791` lists the placeholders the shipped policy declares and omits the new `git_shim_dir` (F1).
  - Order: the `go.mod` bump needs a tenter tag that doesn't exist yet. tenter v0.4.0's `cli/testdata/lym-agent/grants.yaml` has no `git_shim_dir`. The decision record's added entry "The shim grant comes through tenter's lym-agent test data" covers this, so held as a recorded open.
- **Card 9**
  - Seams: held. The `tenterSeams` fields are seam-only and have no reflective test.
  - Doc text: both doc.go files are extended, so held. `claudeengine/settings_test.go:1046` compares against the derived `envFileContentFor`, so it is unaffected. Held.
  - Order: held, after card 8.
- **Card 10**
  - Tier tag: held (tier2). Doc text: held. Order: held, after cards 5, 7 and 8.

**Findings**

F1 — MEDIUM, consistency.
- **Location:** `_lym/plan/04-strandbroker-git-rules.md`, `_lym/plan/07-gitshim-run.md` and `_lym/plan/08-tenter-shim-grant.md`.
- **Summary:** `docs/overview.md` describes behaviour these cards change, and no card lists it:
  - line 432 names the broker's "four requests (start, list, end, relaunch)", which card 4 makes five with `git`;
  - lines 789–791 list the placeholders the shipped agent policy declares, which card 8 extends with `git_shim_dir`;
  - the internal package tree (lines 401–432) gains no entry for card 7's new `internal/gitshim` and `internal/gitshimcli`.
- **Evidence:** `docs/overview.md:432`, `:789`–`:791`, `:401`–`:432`.
- **Fix:** card 4 gains `docs/overview.md` under Edit for the request set, card 8 for the placeholder list, and card 7 for the two tree lines.

Throwaway repositories created: none.

**Tool calls**
1. Grepped for reflective (`reflect`/`NumField`) tests in strandbroker, creelengine, shuttleengine and tenting, and for root-tree tests in `cmd/lym`: needed for the seam check; not in the manifest.
2. Read the check lines of `cmd/lym/clitree_test.go` and `stencilseedgate_test.go`: to learn what a hidden verb must satisfy.
3. Grepped docs, patterns, `PATTERN.md` and doc.go files for text the cards change: needed for the doc-falsification check.
4. Grepped `docs/overview.md` for its placeholder, env-file and package-tree lines: to confirm the falsified passages.
5. Read `docs/overview.md:785-800` and checked whether any test reads overview.md: to read the placeholder passage word for word.
6. Read `cmd/lym/clitree_test.go:30-45,103-135`: to confirm a hidden verb passes the CLI tree test.
