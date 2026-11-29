---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/codetip_integration_test.go#TestOriginCodeTipAnswersUnmovedRefsWithoutReadingHistory
    summary: No test shows a kept code-tip reading is replaced once the records tip or origin's code tip moves, so a cache that ignored both tips would pass every test.
    fix: "In internal/fabricengine/codetip_integration_test.go, add a tier-1 table-driven test beside TestOriginCodeTipAnswersUnmovedRefsWithoutReadingHistory. Each row builds a newPairFixture and reads OriginCodeTip once, then moves one ref and reads again. Row MovedRecordsTip plants a second transition with plantRunTransition naming a new tip and expects the second reading's Tip to be that new tip. Row MovedOriginCodeTip starts from a transition naming an unpushed commit, so it reads Missing true. It then pushes that commit to origin's code branch and fetches it into the prime, and expects Missing false. Take both expected values from the fixture's literal SHAs."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/codetip_integration_test.go#TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory
    summary: No test shows a kept HeadContains answer is replaced once HEAD moves or another sha is asked, so a cache keyed on the worktree path alone would pass.
    fix: "In internal/fabricengine/codetip_integration_test.go, add a tier-1 test that asks fabricengine.HeadContains(p.warpPath, x) for a commit x made on a side branch (want false). It then merges or cherry-picks x into HEAD so HEAD moves, and asks again (want true). It also asks for HEAD's parent commit after asking for HEAD, so the sha changes (want true). The existing callers in battencli and pairteardown fake HeadContains, so this is the only place the invalidation can be pinned."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The board entry asks for a profile of the overview under load and for an unchanged poll that costs almost nothing. No profile was taken and no after-change figure is given. The claim that what remains per frame is file reads is unmeasured, though OriginCodeTip still runs LoadConfig, RecordsRepoRoot and go-git ref opens three times per run per frame.
    fix: "Take a CPU profile of `lym batten overview` (pprof, or a profile written on a signal) on the current code with several runs in flight, before and after this change. In _lym/landing/summary.md, replace the unmeasured sentence ending \"what remains is file reads\" with the measured before and after CPU figures and the profile's top remaining entries. Any remaining hot read the profile shows, such as the per-call LoadConfig in OriginCodeTip, is either cached in this diff or named in the summary as left alone, with its measured share."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gitrepo/reportreads_integration_test.go#TestReportReads
    summary: The query production uses, FirstParent with MessageFilter and Limit 1, has no row. Nothing pins the doc's claim that the walk ends at the kept commit and reads no further back.
    fix: "In the Log table of TestReportReads, add the row {\"first parent through a message filter with a limit\", gitrepo.LogQuery{FirstParent: true, MessageFilter: plainCommit, Limit: 1}, []string{shaB}}. For the early end, add one row-level case that deletes shaA's loose object with gitkit.RemoveLooseObject in a fresh copy of the fixture repository and expects Log to return [shaB] with no error. Unverified: whether the fixture's objects are loose; if they are packed, drop the early-end case and keep the row."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/warpforward.go#HeadContains
    summary: The before-and-after CurrentSHA check misses a HEAD that moves and moves back during the walk. gitrepo's HeadContains reads HEAD again itself, so an answer for the commit in between can be kept under the original HEAD for the life of the process.
    fix: "In internal/gitrepo/blobread.go, split HeadContains into an exported `CommitContains(head, sha string) (bool, error)` that walks from the given head commit, and keep HeadContains as a call of it with HEAD's hash. In internal/fabricengine/warpforward.go, make HeadContains read head once with CurrentSHA, call repo.CommitContains(head, sha), keep the answer under that head, and drop the second CurrentSHA read and its comment."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/originreads.go#OriginCodeTip
    summary: The exported OriginCodeTip doc comment does not state that it keeps its newest reading per slug for the process and gives it again while both tips stay put. HeadContains states this in its own doc comment.
    fix: "Append one line to the OriginCodeTip doc comment in internal/fabricengine/originreads.go: \"It keeps its newest reading per slug for the process and gives it again, with no history read, while origin's records branch and code branch tips stay where they were.\""
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/originreads.go#keptCodeTips
    summary: The kept reading's Machine comes from the status record at a path built from RepoWiredNames(prime) and prime.AnchorRel. Neither is in codeTipKey, so the doc's claim that a reading is a function of the two tips' commits does not hold across a config change in a long-lived process.
    fix: "Add the anchor the status path is built under to codeTipKey in internal/fabricengine/originreads.go, read in readCodeTipAt before the lookup, so a changed anchor misses the kept reading. Unverified: the type RepoWiredNames returns, which this review did not read. If the anchor cannot be resolved cheaply before the lookup, instead change the keptCodeTips doc comment to name the config-derived anchor as an input the key leaves out."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/codetip_integration_test.go#TestOriginCodeTip
    summary: The refactored branch where origin has no remote-tracking ref for the code branch (originTip empty, read as Missing) has no row.
    fix: "Add a TestOriginCodeTip row that plants a transition naming the code branch's tip and then deletes the prime's refs/remotes/origin/<warpBranch> with `git update-ref -d`. It wants that tip with Missing true."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/originreads.go#readCodeTipAt
    summary: The origin code ref is now read before the records history. A slug whose records name no transition now fails on an unreadable code ref where it used to read the zero reading, and the summary does not name this new failure.
    fix: "In _lym/landing/summary.md, extend the Design decisions bullet on reading origin's code branch tip first. Add that an unreadable code ref now fails the read even for a run whose records name no tip."
---

The change keeps two answers in process-wide maps keyed by commit SHAs, and narrows the transition lookup to stop at the newest match.
I traced every input of a kept reading.
History, tree, status record and ancestry are all determined by the two tips' commits, except the config-derived anchor (F7).
A negative answer from an absent object stays true while the refs stay put, barring shallow history.
Worktree re-creation and slug reuse cannot make a kept answer false, because the key's SHAs name immutable commits.
No finding is BLOCKING.

### [MEDIUM] Moved records or origin tip is never shown to replace a kept reading

**Location:** `internal/fabricengine/codetip_integration_test.go#TestOriginCodeTipAnswersUnmovedRefsWithoutReadingHistory`
**Issue:** The new test reads twice with both refs unmoved.
`TestOriginCodeTip` reads once per fresh fixture, and every other caller's test fakes `OriginCodeTip`.
Nothing fails if the comparison at `originreads.go` `if found && kept.recordsTip == recordsTip && kept.originTip == originTip` is dropped.

### [MEDIUM] Moved HEAD or a different sha is never shown to replace a kept HeadContains answer

**Location:** `internal/fabricengine/codetip_integration_test.go#TestHeadContainsAnswersAnUnmovedHeadWithoutWalkingHistory`
**Issue:** The only fabricengine `HeadContains` test asks twice with the same sha and HEAD.
`internal/battencli/codetipsettle_test.go` and the pairteardown tests fake it, so the `kept.head == head && kept.sha == sha` comparison is unpinned.

### [MEDIUM] The profile the board entry asks for was not taken, and no after figure backs the improvement

**Location:** `_lym/landing/summary.md`
**Issue:** The entry's Idea asks to profile one overview process under load to find the hot reads.
The summary derives the cost split from `ps` user and children seconds, picks the hot reads by counting calls, and gives no figure after the change.
Its claim that what remains is file reads skips `LoadConfig(ConfigDirs(prime))` and `RecordsRepoRoot(prime)`.
`OriginCodeTip` still runs both on every call, three times per run per frame, along with fresh go-git opens for each `RefSHA`.

### [LOW] Production's FirstParent + MessageFilter + Limit query has no row

**Location:** `internal/gitrepo/reportreads_integration_test.go#TestReportReads`
**Issue:** The new rows pair the filter with `FirstParent` without a limit, and with a limit only on the full walk.
The `lastTransitionCommit` query and the walk ending early are not exercised at the `gitrepo` surface.

### [LOW] HEAD that moves and moves back during the walk can leave a wrong kept answer

**Location:** `internal/fabricengine/warpforward.go#HeadContains`
**Issue:** `gitrepo.(*Repo).HeadContains` resolves HEAD inside its own `readGoGit` call (`blobread.go`, `repo.Head()`).
The before-and-after equality cannot tell H→X→H from an unmoved H, so the answer for X is kept under H.

### [LOW] OriginCodeTip's doc comment omits the kept reading

**Location:** `internal/fabricengine/originreads.go#OriginCodeTip`
**Issue:** A caller judging fitness, `pairteardown` among them, learns about the kept reading only from the package doc or the unexported `readCodeTipAt`.

### [LOW] The config-derived anchor of the status path is outside the key

**Location:** `internal/fabricengine/originreads.go#keptCodeTips`
**Issue:** `originStatusBytesAtTip` builds the status path from `RepoWiredNames(prime)` and `prime.AnchorRel`.
The key holds the records root, code dir and slug only, so `Machine` can outlive a config change that does not move a ref.

### [LOW] The empty-originTip branch has no row

**Location:** `internal/fabricengine/codetip_integration_test.go#TestOriginCodeTip`
**Issue:** The `originTip == ""` path in `readCodeTipFromHistory` was rewritten, and no row deletes the code branch's remote-tracking ref.

### [NIT] Reading the code ref first adds a failure for a run with no tip

**Location:** `internal/fabricengine/originreads.go#readCodeTipAt`
**Issue:** The summary names the extra read's cost but not the new error it can return.

## Rejected

- The code-tests lens raised that HeadContains's ErrNoCommits pass-through has no row. That branch calls the unchanged `gitrepo.HeadContains`, whose unborn-HEAD behaviour predates the diff, so this is no gap the diff opens.
- The code-scope lens raised a LOW about the per-call LoadConfig and RecordsRepoRoot in OriginCodeTip. It is folded into F3, whose measurement decides whether those reads matter.
- The code-affected-set lens checked whether the new tests should skip t.Parallel because they touch the process-global caches. Each fixture's temp paths give the tests distinct keys, so they share no entry. Not a finding.
- Displacement between callers that ask HeadContains for different shas of one worktree path: `settleCodeTip` and pairteardown ask a pair's worktree for its code tip, and `StencilSource` asks its own worktree for the build revision at most once per Source. The single entry costs at most one extra walk and never gives a wrong answer.
- Blast radius `fabric`: every changed production function sits in fabricengine, or in gitrepo behind a field only fabricengine sets. The callers read the same answers as before, so the word covers what the diff can break.

## Focus departures

- "Measure the diff against the board entry's expectation that a poll where nothing changed costs almost nothing: which per-frame reads in the overview still walk history or open git handles on unmoved refs, and was the profiling the entry asks for done and borne out?" I did not list every per-frame read in `internal/battencli/overview.go` beyond those the summary and the code-scope lens named. Without a profile, a full list would be a guess at cost. F3 asks for the measurement that settles it.
