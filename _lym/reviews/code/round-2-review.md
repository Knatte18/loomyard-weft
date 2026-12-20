---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/gaterun/doc.go:40
    summary: The ruled bound on git-ignored writes is stated in none of the three places the ruling names, so a caller cannot learn that a farm run drops such writes unnamed while a run on this machine leaves them
    fix: "Ruling arbiter-r1-9d4a99 narrows this to docs only: \"Accept the bound: a farm run's writes to git-ignored paths are neither copied back nor named. The fixer states that bound in three places, saying that a run on this machine leaves such writes in the worktree\". Add one Bound sentence to each place. (1) internal/gaterun/doc.go, Stray files section, after line 40 (the size/modification-time/mode bound): a sentence that the written files leave out git-ignored ones, which the attempt neither lists nor counts, so a farm run's writes to ignored paths are neither copied back nor named, while a run on this machine leaves them in its worktree. (2) internal/gatecli/farmdoc.go, after the copy-back lines at 221-227 (before the memory_mb line): the same bound in the farm doc's words. (3) docs/gate-farm.md, in the copy-back paragraph at lines 779-785, after the sentence on deletions and non-regular entries: a sentence that a write to a git-ignored path neither comes back nor shows in the dropped line, while a run with --host local leaves it in the worktree. No code change."
  - id: F2
    carries: F5
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:69
    summary: The change description says the three changed tier1 live-farm flows passed, but the latest passing verify call ran none of them (its run failed on the cmd/lym CPU cost baseline), so they belong among what was not run
    fix: "In _lym/landing/summary.md under ## To check by hand, replace the first bullet's claim that the tier1 tests passed with the three flows among them. Name TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle and TestFarmWorktreeFlowsOnOneLiveFarm as not run by a passing call, and give the call that runs them: lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm)$'. You may keep the sentence that a run which failed on the cmd/lym CPU cost baseline ran them, if you also say it was no passing call."
prior:
  - id: F1
    status: resolved
    answer: "countNamedWritten in cmd/lym/farmjob.go now caps the names at farmwire.MaxWrittenNamed and at MaxWrittenNamedBytes, counting each name's JSON encoding plus a comma, and RunResult.Written's doc states both bounds. The test row the fix asked for depended on a condition. TestFarmJobs_TheStandInAnswersAsTheGateDoes compares the whole result against farmstart.Jobs, which lists no written files, so a row there could not compare the two. The defect itself is fixed."
  - id: F2
    status: resolved
    answer: copyBack drops any path that has a .git component, compared case-insensitively, before it reads or writes. writeBackFile runs Lstat first and refuses a non-regular entry without opening it, so a FIFO cannot block. Rows for .git/hooks/pre-commit and .git cover this.
  - id: F3
    status: open
    answer: Narrowed by ruling arbiter-r1-9d4a99 to stating the bound in three places. None of internal/gaterun/doc.go, internal/gatecli/farmdoc.go or docs/gate-farm.md says it. Carried as F1 of this round.
  - id: F4
    status: resolved
    answer: "TestFarmWrittenFilesCopyBack's reports table asserts the exact dropped line from literals: the unnamed count, the counted kinds, the copied line that is no cause, and that the outcome stays passed. TestResultsFileChunks covers writtenFileChunks: over the limit, a link, and two chunks with path and mode."
  - id: F5
    status: open
    answer: The fixer cites a tier1 run that ran the flows. By the change description's own account that run failed on the cmd/lym CPU cost baseline, and the gate's record of the latest passing verify call lists the three flows as not run. Carried as F2 of this round.
  - id: F6
    status: resolved
    answer: The Merge danger door now reads one-way. That fits the ProtocolVersion 18 wire change, which another machine's binary reads.
  - id: F7
    status: resolved
    answer: writtenFiles counts deletions (only files gone from the root) and new or changed non-regular entries in WrittenUncarried. A failed listing before or after the commands sets WrittenUnknown. copyBackWritten names both.
  - id: F8
    status: resolved
    answer: writeBackFile carries the executable bits through Chmod, and the AnExecutableBitAloneIsCopied row covers this. The fixer's reason for leaving the umask-governed bits alone holds, and docs and farmdoc say only content and executable bits are compared.
  - id: F9
    status: withdrawn
    answer: Rebuttal accepted. runFarm calls runFarmAttempt and reports its result without going through runTierChecked (farmroute.go:336), and rerunAfterFarm takes a fresh listing with its slots held (farmroute.go:821-823), after any copy-back. So no farm result gets a second stray line.
  - id: F10
    status: resolved
    answer: docs/gate-farm.md now says what comes back, the copied-back line, the dropped cases, the unknown line and the --host local way forward. The ignored-path bound is carried separately as F3.
  - id: F11
    status: resolved
    answer: lostWrites renders "1 file it did not name" for the lone case, and the TheCountedOnesAreNamedAsDropped row pins it.
---

### [MEDIUM] The ruled bound on git-ignored writes is not stated

**Location:** internal/gaterun/doc.go:40

**Issue:** Ruling arbiter-r1-9d4a99 accepts that a farm run's writes to git-ignored paths are neither copied back nor named, on the condition that the bound is stated in internal/gaterun/doc.go, internal/gatecli/farmdoc.go and docs/gate-farm.md, each saying that a run on this machine leaves such writes in the worktree.
None of the fix commits touches this.
The gaterun doc's new paragraph and the farmdoc and gate-farm.md lines each say "not ignored" only as part of what comes back.
None says that ignored writes are dropped with no line, and none says that a local run keeps them.
Carries round-1 F3, ruled in scope, so its class is design.

### [MEDIUM] The change description counts the live-farm flows as passed

**Location:** _lym/landing/summary.md:69

**Issue:** The gate's record of changed tests left unrun names TestFarmLeaseFlowsOnOneLiveFarm, TestFarmListenerLifeCycle and TestFarmWorktreeFlowsOnOneLiveFarm as not run by the latest passing verify call.
The change description lists them as having passed, in a run it says failed on the cmd/lym CPU cost baseline.
That run is no passing call, and production code in internal/gatecli (farmresults.go) changed in later commits of the range.
Carries round-1 F5.

## Rejected

- Frame bound (focus 1): countNamedWritten keeps Written under 16 KiB of JSON, and sendRunEnd drops only a result over farmwire.MaxFrameBytes (64 KiB).
  StrayFiles names at most 10 paths with no byte bound, so a few pathological paths could still crowd the frame.
  That was already true before this branch, the fallback is no verdict rather than a false pass, and it is not BLOCKING, so this incremental round does not raise it.
- copyBack (focus 2): a path through `.git`, `..` or an absolute path is dropped or refused by os.Root.
  A FIFO or symlink at the target fails Lstat's regular check before any open, so the call cannot block.
  A worktree symlink pointing inside the root at `.git` would let a hostile farm reach git's files through another name.
  That needs such a symlink to be tracked, and the threat is not BLOCKING here.
- Unnamed writes (focus 3): ignored paths are F1 above.
  Permission bits other than the executable ones and empty directories are not carried and not named.
  Per round-1 F8's accepted reason and the docs' "content or executable bits" wording, this is a stated design choice.
- Tests (focus 4): the dropped line, the unnamed count, the unchanged outcome and the farm-side refusals of a link and an oversize file each have a failing assertion.
  Not pinned: the dropped line's place after other causes, writtenFileChunks refusing a path that leaves the tree, and sendWrittenFiles's running budget across files.
  None of these is BLOCKING.
- runTierChecked (focus 5): no. The farm route never reaches it, and a local rerun after a farm attempt takes a fresh listing after any copy-back.
- Merge danger (focus 6): one-way is right for the protocol version 18 change, and "farm" covers what the diff can break.
- countNamedWritten has no test of its own. A row in TestFarmJobs_TheStandInAnswersAsTheGateDoes cannot exercise it without the stand-in also listing written files. This is below BLOCKING, so it is not raised in an incremental round.
