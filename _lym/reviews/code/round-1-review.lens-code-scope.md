```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each goal point and carried test edit against the diff's changes.

**Decisions and the changes that build them**
- **Goal item 1** (cut the shared hub builder's git calls: template builds and the reconcile hub fixtures): built by change C. The template copy no longer pushes. Template builds themselves are unchanged. The reconcile fixtures gain only indirectly, from changes A and B, because they are built through fabric verbs. Partial, and the record's wording accepts the copy as the shared builder's cost.
- **Goal item 2** (batch or move in process the git calls boardengine itself runs): built only indirectly, by A and B in the shared git layer. The diff changes nothing under `internal/boardengine` (empty `git diff --stat` there). The change description says boardengine reaches git only through gitrepo.
- **"Measure with `lym gate report`'s package_costs row"**: built by no change. See finding 1.
- **Goal item 3** (git calls of the landing code, `internal/landingshed` and `internal/runpusher`, under loomcli's three landing flows): built only indirectly, by A. Nothing under `internal/landingshed`, `internal/runpusher` or `internal/loomcli` changes, and the effect is not measured.
- **Goal item 4** (battencli's pair builds): built indirectly, by C (template copies) and B (pair add's auto-gc writes). Not measured.
- **Operator line** (hand each area to its own subagent): a process instruction that no diff can show. No finding.
- **Carried edit, `originreconcile_integration_test.go`**: already true at the base. Every subtest installs `boardkit.InstallReplay(t)` right after it takes its hub (lines 227, 382, 420 and on). No change is needed, and the diff makes none.
- **Carried edit, `ownerset_integration_test.go`**: already true at the base. `ownerTemplate.fixture` holds the `*ownerFixture`, and `newOwnerFixture` derives bare, boardDir and otherDir through `inCopy`, which uses `filepath.Rel` (lines 109-119). No change is needed, and the diff makes none.
- **Added after Discussion entries**: the record has none.

**Changes and what they trace to**
- **A. Git-layer reads and fetch** (commits 9e3094ab and fc3417f9): ancestry equal-end answers, `MergeHeadPresent` from the file, `HasUnpushed`/`HasUnpulled` short-cut, `StageAndCommit` commit-first, `ConfigEntries` in process plus `gitexec.RepositoryConfig`, and the one-run `Fetch`. Traces to items 2 and 3, and to item 1's fixtures. Forced by A: `gitrepo`/`gitexec` doc.go and refscan.go headers, the `gitreads_integration_test.go` row, the `MergeHeadPresent` removal in `cmd/lym/gitrepoboundary_test.go`, and the `pattern/PATTERN-gitrepo-client-boundary.md` line.
- **B. `fabricengine/housekeeping.go`**, the auto-gc write skip: traces to items 2 and 4 and to item 1's fixtures, since every pair add runs it.
- **C. `hubforge` template copy** written in process (commit 05144fb4), with `doc.go` and the `template_test.go` reflog-subject assertion: traces to items 1 and 4.
- **D. `docs/research` README, git-call-census and test-git-call-sources preambles** (commit 291a2f71): forced by A–C under PATTERN-research-preamble.
- **E. `cmd/lym/main_integration_test.go` pusher cleanup** (commit 9ab9c143): traces to nothing evident. See finding 2.

**Findings**
1. **MEDIUM**, class `scope`
   - Location: `_lym/landing/summary.md:993-995`, with the record's `## Goal` line "Measure with `lym gate report`'s package_costs row".
   - Summary: the goal point asking for the effect to be measured through package_costs is built by no change.
   - Evidence: the change description says "No before-and-after run was made in this change." Items 2 and 3 are claimed only through the shared git layer, so nothing shows that boardengine's, loomcli's, battencli's or landingshed's counts fell.
   - Fix: run the named packages' tier1 (and loomcli's tier2) gate and record their package_costs git counts against 4,090, 7,157/8,281 and 5,464, plus the landingshed row, in the change description.
2. **LOW**, class `scope`
   - Location: `cmd/lym/main_integration_test.go:338-345`.
   - Summary: the added `testmain.KillPushersOnCleanup` in `TestBinary_RunsFabricVerbsWithTheSeamsInstalled` traces to no goal item, and no traced change visibly forces it.
   - Evidence: the new comment blames the stencil seed pass's commit and detached pusher, but the diff leaves `fabricengine/stencilcommit.go` untouched. Commit 9ab9c143 has no body tying the change to this diff and no `Pattern-Departure:` trailer.
   - Fix: state in the commit or the change description which change of this diff made the pusher start. Otherwise drop the edit and file it as a board note.

**Tool calls**
- `git show --stat` of commits 9ab9c143, fc3417f9 and 291a2f71, plus `git log` of `cmd/lym/main_integration_test.go` at the base: my context lacked the commit bodies and the file's history for tracing change E.

No throwaway repository created.
