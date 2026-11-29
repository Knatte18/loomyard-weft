---
verdict: BLOCKING
findings:
  - id: F15
    severity: BLOCKING
    class: scope
    location: _lym/plan/01-takeover-status-bytes-test.md:21
    summary: "Card 1 puts a hubforge test into internal/shedengine and says the package's existing TestMain covers it, but that TestMain calls only tmuxkit.Main (internal/shedengine/testmain_test.go) and no card adds gitkit.HermeticGitEnv, which breaks PATTERN-test-isolation; its guard TestHermeticGitEnv_GitSpawningPackagesHaveTestMain carries `//lym:only parent-align finalize`, so the task would first fail at landing"
    fix: "In card 1 add an **Edit:** group holding `internal/shedengine#TestMain`, and an **ImpactSummary:** line such as: One test binary's entry point also makes git hermetic. Replace the words at line 20, `the package's existing TestMain covers it`, with a sentence saying the package's TestMain now calls `gitkit.HermeticGitEnv()` before `tmuxkit.Main`, since the package spawns git through `internal/hubforge`. `validate-plan --overlay` with this Edit group, sentence and ImpactSummary answers ok, as the baseline does."
  - id: F16
    severity: BLOCKING
    class: scope
    location: _lym/plan/05-takeover-write-rule.md:99
    summary: "After a takeover replay card 5 rereads only the base and lists the entry commit again, dropping the status-file read commitEntry makes on every attempt (takeoverwrite.go:210-220, 236-257); a replayed origin tip that no longer holds the record would get a new status file holding only the takeover key (state.WriteJSON creates it) instead of today's stop, and an anchor read at the old HEAD would stay in use, against D3 and D5"
    fix: "In card 5 say that after the replay the rule rereads the base and the status file as commitEntry does today: the wired names, the tree anchor at the new HEAD and the record's presence, with the path, relative path and lock taken from that reread. The namespace is not read again. A replayed tip holding no record of the run stops with today's `holds no status record` text and lists no entry drop, since rewriteOverOrigin returns commitEntry's error alone (takeoverwrite.go:287). Add that stop to the TestTakeOverFlows land rows, and extend the row `the reread base before the second commit` to name the reread status file."
  - id: F17
    severity: BLOCKING
    class: consistency
    location: _lym/plan/06-handover-rule.md:78
    summary: "Card 6's own-merge rule holds when no commit beyond the upstream is foreign to the pair, which is also true of a parent branch with nothing beyond its upstream; today parentAheadByOwnMergeOnly returns false there, and for no upstream or a tip equal to it (handover.go:432-443), so the stated rule would tag the parent and run the reset on a level or merely behind parent branch"
    fix: "In card 6 state the rule as today's function judges it. It is false when the parent branch has no local tip, no upstream, a tip equal to the upstream, or no commit beyond the upstream. Only past those does it hold, when no commit beyond the upstream is foreign to the pair, or exactly one is and that one is the branch tip with more than one parent. Say at line 65 that the parent step runs only when the request names both a pair and a parent (handover.go:90, 101). Replace the ambiguous `none` in the TestHandOverFlows own-merge rows with two named cases: nothing beyond the upstream (no tag, no reset) and only the pair's own commits beyond it (tag, then reset), and add rows for no upstream and a tip equal to the upstream."
  - id: F18
    severity: BLOCKING
    class: consistency
    location: _lym/plan/06-handover-rule.md:113
    summary: "Card 6 says TestHandOverTips' first row asserts the parent's phase facts, but that row's request names no parent and no row of the test does (handover_integration_test.go:55-57, 59-96), so the seam test never reads the parent phase and the new ActionParentReset kind, a destroy.go reset, has no tier1 test in internal/fabricengine, against D6 and the seam-test criterion"
    fix: "In card 6 say the first TestHandOverTips row gains a parent. Before the hand-over it merges the pair's code branch into the prime's code worktree with `git merge --no-ff`, and its request sets `Parent: d.hub.Location`. The row asserts the parent facts in the snapshot, a third owner tag at the merge commit on the code origin, a tag-push count and tag list of three, and the prime's code branch reset level with its upstream. internal/pairteardown/handover_integration_test.go builds this shape in mergeIntoPrime. Unverified: that the prime code branch of newPairFixture's hub has an upstream level with it; I did not read newPairFixture."
prior:
  - id: F1
    status: resolved
    answer: "Settled by the added entry 'TakeOverRun, HandOverTips and DiscardTaskBranch carry D3 as core rules'; cards 5, 6 and 8 now run the three verbs through runRule with a flow table and a seam test each."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: "Settled by the added entry 'Origin record readers return the tree path so the printed parse error stays'; card 4's readers return the record's place and its callers print today's text."
---

### [BLOCKING] The shed package's new hub test runs without hermetic git

**Location:** `_lym/plan/01-takeover-status-bytes-test.md:21`, the claim at line 20 of the same diff hunk

**Issue:** `internal/shedengine/testmain_test.go` is `os.Exit(tmuxkit.Main(m))` and nothing else, and no test file of the package names `HermeticGitEnv`.
Card 1 adds a test that builds a hub through `hubforge.CopyHub`, and card 4 moves more git tests beside it.
`PATTERN-test-isolation` asks for `gitkit.HermeticGitEnv()` before `m.Run()`.
`cmd/lym/hermeticenv_test.go` fails a package that holds `hubforge.CopyHub` and no such call.

### [BLOCKING] The takeover retry no longer reads the status file it writes

**Location:** `_lym/plan/05-takeover-write-rule.md:99`

**Issue:** The card's `FieldTakeoverBranch` read, in `PhaseUnderLock`, holds the base and the status file.
After a replay the card rereads "the base" alone.
Today `rewriteOverOrigin` ends in `commitEntry`, which resolves the anchor at the new HEAD, checks the record is present, and stops if it is not.
D3 makes every mid-flow re-read a boundary or a phase.

### [BLOCKING] The own-merge condition holds for a parent with nothing to reset

**Location:** `_lym/plan/06-handover-rule.md:78`

**Issue:** With no commit beyond the upstream, "no commit beyond the upstream is foreign to the pair" is true.
The card deletes `parentAheadByOwnMergeOnly`, whose `len(ahead) == 0` and `upstream == tip` returns are not restated.
A level parent would get an owner tag pushed, and a parent behind its upstream would be moved forward.
D5 allows neither, and no tier1 test in fabric reaches the parent step to catch it (F18).

### [BLOCKING] The hand-over seam test never reaches the parent

**Location:** `_lym/plan/06-handover-rule.md:113`

**Issue:** The first row calls `HandOverTips` with `{Slug, Pair, Entry}`.
The rows the card keeps set no `Parent` either, and neither does the `HandOverTips` call in `codetipsettle_integration_test.go`.
The parent tag and reset over git are asserted only in `internal/pairteardown`.
D6 asks for one tier1 test per action kind in `internal/fabricengine`.

## Rejected

These are not raised as findings: the round is incremental, so each is either below BLOCKING or on text the last fix left unchanged.

- `_lym/plan/11-merge-lifecycle-rule.md:15`, unchanged text: `MergeLifecycleSnapshotForTest` returns only a snapshot and an error, yet `TestMergeLifecycle_Snapshot` (lines 132-134) is to assert each verb's exact `Mutations` entries through it. The helper needs to return the results too.
- `_lym/plan/04-takeover-shed-cut.md:94`, unchanged text: `originStatusAtTip` is deleted, and it supplies the `parse <path> at <tip> in <root>` wrap of `ReadUpstreamTakeover`'s parse error today (`handover.go:231-233`, `takeover.go:95`). The card restates that wrap for the two status readers' callers only.
- `_lym/plan/05-takeover-write-rule.md:68-70` and `_lym/plan/06-handover-rule.md:95`, below BLOCKING: today's pair-archive error reads `... pair <slug>: archive the <side> tip: <cause>` (`ownerarchive.go:84-86`). The new runners call `archiveOwnerTip`, which adds no side text, so the printed message loses it unless the runner adds it. Card 6's `ActionParentReset` runner likewise does not name the `reset the parent branch <branch> to its upstream` wrap.
- `_lym/plan/10-merge-in-rule.md:111`, unchanged sentence: it orders the under-lock reads as record, probes, dirt, then starts, for both verbs. `Merge` reads its starts after the sync's fast-forward today (`merge.go:429-447`), and a start read earlier would let a conflict reset undo the sync.
- `_lym/plan/10-merge-in-rule.md`, below BLOCKING: dropping the unmappable arm removes the only construction of `*ErrUnmergeableState` (`merge.go:284`). The type, `mergeresolve`'s match and the sentence at `internal/fabricengine/doc.go:555` stay.
- Card 6 drops `archiveParentMerge`'s second read of the parent's branch, tip and upstream. It follows the judgement directly, and dropping it starts no extra process.

## Verdicts on the focus entries

- Cards 5, 6 and 8 against D3: the added entry licenses the core rules. The phases and action order match today's: the pair's archives before the parent's, every archive before the entry commit, the pair's land before the parent's, the hand-over mark last, and every discard tag push before the delete on origin. The departures found are F16, F17, F18 and the error-text bullet above. Each of `TestTakeOverRun` and `TestDiscardTaskBranch` has a planned snapshot assertion; the hand-over's is F18.
- Card 6's owed-tip order: the asks, the push, the reread and the give-up arms match `pushOwedCodeTip`'s whole body. The pair archives and prime-records archive follow in today's order. The parent judgement is F17.
- Cards 10 and 11 against `MergeBlocked` and `readForeignProbes`: not a defect. `foreignMergeStatePresent` keeps its signature for its other callers, the probe struct's fields are read only in `mergestate.go` and `midmerge.go`, which the cards edit, and both callers of `mergeStateOrForeignErr` are rewritten.
- Card 4's parse error: the callers of `OriginBattenStatus` and `OriginParentRunStatus` print today's text and keep their outer wraps, which is consistent with D5 and D13. `at` carries the tip and root beside the entry's "tree path", which the entry's own quoted message needs; not a defect. `ReadUpstreamTakeover` is the bullet above.
- Cards 1, 2 and 4, test files: `takeoverrun_integration_test.go` holds the tier1 tests and `takeoverentry_test.go` the tier0 one, so each file names one tier. The package's `TestMain` is F15.
- Cards 4 and 11, deleted tests: not a defect. The parent's records-commit row is kept, `MergeAbort` over an empty records outcome has its flow row, and every row of `TestRejectedRecordsPush_ReadsTheTakeover` is moved, kept or held by a named successor.
