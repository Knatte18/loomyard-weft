---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: internal/fabricengine/pull_integration_test.go:1
    summary: "The cut leaves the earlier part's net positive on the measure the entry quotes. The entry's Seen section gives the part's net as +324 over its review range, the figure the open BLOCKING finding was raised on. Adding this diff's measured -192 (44 added, 236 deleted) leaves +132. Only on the +162 commit-only figure does the sum turn negative (-30)."
    fix: "Go on cutting the candidates the entry names but the diff never touches. These are the engine reconcile test files (internal/fabricengine/*reconcile*_test.go) and the fabriccore tables (internal/fabriccore/pull_test.go, replay_test.go, boltpull_test.go, reconcile_test.go, parenttips_test.go). Use the entry's rule: delete a test or row whose rule another test already guards at the same or a lower tier. Stop once the earlier part's review-range net (+324) plus this task's net is below zero, which needs at least 133 more net deleted lines. Then update the table in _lym/landing/summary.md from git diff --numstat be3f23f2937c9c6a520a7242363def84a1a4407f..HEAD. Unverified: whether that many duplicate lines exist. If the whole check finds no further duplicate, summary.md must list each file checked and what each remaining test alone pins, so the parent can rule on the shortfall."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:18
    summary: "summary.md says the cut stops at -193 because every remaining test is the only pin of something. But the diff touches no reconcile test file and no fabriccore test, and nothing records them being checked. The entry names both, and 07b2df8e6's To check by hand list says the reconcile test files were not checked whole for duplicates."
    fix: "Check internal/fabricengine/*reconcile*_test.go and the fabriccore tables named in F1 test by test. Cut each duplicate under F1. In _lym/landing/summary.md, replace the sentence at line 18 with a statement of what was checked, file by file, and why each kept reconcile test is the only pin of its rule."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: _lym/landing/summary.md:27
    summary: "The deleted subtest 'A weft with only commits that replay empty pulls clean' covered a local commit that becomes empty only when replayed onto origin, and Pull then returning WeftPulled with HEAD at origin's tip. The named cover, TestRecordsReplay's first subtest (replay_integration_test.go:75-101), drops a commit made with --allow-empty, which is empty before the replay, beside a non-empty pick. No test at any tier now holds the becomes-empty case, and summary.md claims it is held."
    fix: "In _lym/landing/summary.md, replace the bullet at lines 27-28 with one saying the all-empty replay subtest is deleted and nothing replaces its real-weft check. Also add a bullet under 'Coverage given up by this change': no test replays a local commit that becomes empty on origin's tip, or a weft whose every local commit does, and checks that Pull reports the weft pulled with HEAD at origin's tip. The alternative is a guard. Turn the --allow-empty commit in replay_integration_test.go:80 into a commit of notes/up.md with \"up\\n\", the content f.originCommit adds at :82, so it empties only on replay, and keep its Dropped assertion. Unverified: that the replay lists such a commit in Dropped, and that the test still fails once the drop is broken."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:44
    summary: "'Assertions the earlier part gave up, checked again' misses three parts of 07b2df8e6's To check by hand list. It drops the reconcile item's sub-clause 'no pair result carries a binding detail'. It has no entry for the moved TestBoltReplayByEntry cases, which assert tags, board files and logs in place of the replay outcome's lists. It has no entry for the first item, the net growth and the unchecked reconcile files."
    fix: "In _lym/landing/summary.md, under 'Assertions the earlier part gave up, checked again', add three things. First, the sub-clause 'and no pair result carries a binding detail' under the unbound-hub reconcile bullet, with its guard or 'no guard'. Second, a bullet for the moved TestBoltReplayByEntry cases: say whether anything now asserts a by-entry replay's outcome lists, or that this stays given up. Third, a bullet for the first item, pointing at what F1 and F2 settle."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:13
    summary: "The line-count table is stale against the current HEAD. git diff --numstat be3f23f2937c9c6a520a7242363def84a1a4407f..HEAD gives 44 added, 236 deleted, net -192, but the table says 43, 236 and -193. So 'Both together' is -30, not -31; the review-range sum at line 17 is +132, not +131; and the cut stops at -192 at line 18. The table's intro also says every figure is measured with git show --numstat, but this change is three commits, not one."
    fix: "In _lym/landing/summary.md, set the 'This change' row to 44 | 236 | -192 and 'Both together' to -30. Change '+131' at line 17 to '+132' and '-193' at line 18 to '-192'. Say that this change's row is measured with git diff --numstat over its range. If F1 adds further cuts, re-measure every figure at the final HEAD."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:54
    summary: "The given-up item is the Dropped list, or HEAD at upstream, after dropping a lone conflicting seed commit. The real-board cover summary.md names for it, TestBolt_PullThenCommitWritten's seed-drop case (boltpullfirst_integration_test.go:354-379), drops a seed commit that does not conflict: upstream moves notes/up.md and the seed touches the stencil path. And the conflicting seed case in TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict has a board commit beside the seed, so the seed is not lone."
    fix: "In _lym/landing/summary.md line 55, say that the real-board seed-drop case drops a seed commit that does not conflict with upstream. Then add a bullet under 'Given up still' saying no engine test drops a lone conflicting seed commit and checks HEAD at upstream."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: internal/fabricengine/codetipsettle_integration_test.go:30
    summary: "The cuts remove assertions that no other test holds, with no Loosened-Check trailer on any commit of the range. The pull refusal's directory, 'git -C <records store>', was asserted by the deleted TestPull_RecordsStoreWithNoNamespacedFetchRefspecFails and is no longer asserted for pull. The new Pull row matches only 'config --replace-all remote.origin.fetch', so a pull naming the wrong directory passes. The rubric also wants a trailer for the four engine assertions summary.md lists under 'Coverage given up by this change'."
    fix: "In TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs, drop the const wantErrorHas at line 30. Inside the subtest, after sibling is set at line 56, build want := \"`git -C \" + sibling + \" config --replace-all remote.origin.fetch\", and use it in the check and message at lines 71-72. Unverified: that the FetchPairTips, FetchRecords and ReturnToPreviousTransition rows also name sibling in that form, which the deleted test showed for Pull alone; if one does not, keep the shorter string for that row in a per-row field. Commit the change with one Loosened-Check: trailer per remaining entry under 'Coverage given up by this change'. Each trailer names the removed assertion, with the measured test-line count its removal saved as its cause."
  - id: F8
    severity: NIT
    class: consistency
    origin: handler
    location: internal/fabricengine/pull_integration_test.go:4
    summary: "The diff edits the header block of pull_integration_test.go but leaves line 4, which says the file covers idempotency after a reconcile. No remaining test in the file runs a second pull after a reconcile."
    fix: "In internal/fabricengine/pull_integration_test.go line 4, drop 'idempotency after a reconcile, ' so the line reads: '// It also covers the double-conflict abort and the weft-first partial-failure contract.'"
---

### [BLOCKING] The earlier part's net stays positive on the entry's own measure

**Location:** `internal/fabricengine/pull_integration_test.go:1`, and the change as a whole

**Issue:**
The entry's `Seen` section measures the part over its review range: +1928, -1604, net +324.
That is the figure the open `fabric-test-code-net-growth` finding was raised on.
It then quotes the commit's own change description separately (+162).
"That part's net" most plausibly means the first.
This diff's measured net is -192, which leaves the review-range net at +132.
`summary.md` admits the sum is still positive.
The diff touches only six engine files.
It leaves the reconcile tests and the fabriccore tables the entry names as candidates unchecked (see F2).
So the goal stays unmet, and the stated reason for stopping has nothing behind it.

### [MEDIUM] The reconcile tests and fabriccore tables were never checked

**Location:** `_lym/landing/summary.md:18`

**Issue:**
The entry names reconcile tests and `internal/fabriccore` tests among those to cut.
`07b2df8e6`'s own description says the engine's reconcile test files were not checked whole for duplicates.
The diff changes neither group, and `summary.md` says nothing about checking them,
yet it claims that every remaining test is the only pin of something.

### [MEDIUM] All-empty replay cover misclaimed

**Location:** `_lym/landing/summary.md:27`

**Issue:**
The deleted subtest committed `same.txt`/`same` on both sides.
The local commit therefore became empty only on replay, and `Pull` reported the weft pulled with HEAD at origin's tip.
`TestRecordsReplay`'s first subtest drops an `--allow-empty` commit beside a non-empty pick (`replay_integration_test.go:80`).
That commit is empty before the replay, and HEAD ends one commit past upstream, not at it.
So the becomes-empty case is no longer guarded, and `summary.md` states no drop for it.

### [MEDIUM] Given-up list of the earlier part not answered whole

**Location:** `_lym/landing/summary.md:44`

**Issue:**
The entry asks that each "To check by hand" item keep a guard at the lowest tier or stay stated as dropped.
Three are missing:
- the binding-detail sub-clause of the unbound-hub reconcile item;
- the moved `TestBoltReplayByEntry` cases asserting tags, board files and logs in place of the outcome lists;
- the first item, the net growth and the unchecked reconcile files.

### [LOW] Line-count table stale against HEAD

**Location:** `_lym/landing/summary.md:13`

**Issue:**
The table says 43 added, 236 deleted, net -193, but `git diff --numstat be3f23f2..HEAD` gives 44, 236 and -192.
The two doc-comment fix commits after the main cuts added the extra line.
The derived sums (-31, +131) and the stopping figure (-193) are each off by one.

### [LOW] The real-board cover for the lone conflicting seed drops a seed that does not conflict

**Location:** `_lym/landing/summary.md:54`

**Issue:**
In the cited seed-drop case, the seed touches the stencil path and upstream moves `notes/up.md`, so the seed does not conflict.
The conflicting-seed case of `TestBolt_PushRecorded_DropsSeedCommitsOnRebaseConflict` carries a board commit beside the seed.
No engine test drops a lone conflicting seed and checks HEAD at upstream.

### [LOW] Removed assertions with no Loosened-Check trailer, and a pull refusal no longer checked for its directory

**Location:** `internal/fabricengine/codetipsettle_integration_test.go:30`

**Issue:**
The new `Pull` row checks only the refspec command, not the `git -C <records store>` prefix the deleted test asserted.
The Bolt (`boltpullfirst_integration_test.go:674`) and push (`pushclasses_integration_test.go:360`) refusals still pin their directory, but no pull does.
No commit of the range carries a `Loosened-Check:` trailer for this.
Nor is there one for the engine assertions `summary.md` lists as given up.
`WeftPulled` false and the records HEAD left in place are held by `TestPullFlow`'s `NamespaceUnread` and `Verdict_NamespaceFailure` rows, so those two are not counted here.

### [NIT] Stale idempotency claim in the pull file header

**Location:** `internal/fabricengine/pull_integration_test.go:4`

**Issue:**
The header still lists idempotency after a reconcile, and no test in the file pins it.
The line was stale at the review base, but this diff rewrites the line above it.

## Rejected

- Nothing rejected. The code-correctness and code-affected-set lenses reported no findings, and every lens finding is kept above.
  Lens findings that describe the same defect are merged.
  Code-scope's F1 is raised to BLOCKING as F1, because the entry's Seen section names the review-range figure as the measure of the finding this task exists to clear.
  Code-tests' LOW on the refspec directory is merged into F7.
