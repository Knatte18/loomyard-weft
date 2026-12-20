---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: cmd/lym/farmjob.go:65
    summary: Written is capped at 200 names but not by bytes, so long paths push the RunResult past the 64 KiB frame cap and sendRunEnd drops the whole result, verdict included
    fix: "In lymnet/farmwire/runmessages.go, add beside MaxWrittenNamed a constant MaxWrittenNamedBytes (for example 16 << 10) that bounds the summed JSON-encoded length of the names in RunResult.Written, and state both bounds in the doc comment of RunResult.Written. In cmd/lym/farmjob.go gateJobs.Run, replace the count-only split with a loop over ran.Written that keeps a name while the kept count stays at most farmwire.MaxWrittenNamed and the summed len(json.Marshal(name))+1 stays at most farmwire.MaxWrittenNamedBytes; set WrittenUnnamed to the number left out. Add a row to TestFarmJobs_TheStandInAnswersAsTheGateDoes or a tier0 test of the split only if a package of cmd/lym already tests gateJobs.Run's result fields; unverified that one does."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmresults.go:236
    summary: copyBack writes any path the farm names that os.Root admits, including .git/hooks/<hook> in a prime checkout and the .git gitdir file of a linked worktree, and ReadFile blocks on a FIFO at a named path
    fix: "In farmWrittenFiles.copyBack, before reading or writing a name, drop it (append to dropped, log once with logger.Warn) when any of strings.Split(name, \"/\") equals \".git\", since git never lists such a path as untracked. Replace the worktree.ReadFile comparison with a worktree.Lstat of path first: when it exists and is not a regular file, drop the name; only then ReadFile and compare. Add rows to TestFarmWrittenFilesCopyBack in internal/gatecli/farmresults_test.go for a name \".git/hooks/pre-commit\" and a name \".git\" that are each dropped and leave the worktree unchanged."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gaterun/strayfiles.go:92
    summary: Writes to ignored paths are neither copied back nor named, though the Goal's Scope covers any write a farm run makes in its tree and says the result names a dropped one
    fix: "Two choices for the run's parent. (a) Accept the bound: a run on this machine leaves ignored writes in the worktree while a farm run drops them unnamed, and naming them would put a dropped line on every run whose tests leave ignored caches such as __pycache__; then state that bound in the gaterun package doc (internal/gaterun/doc.go, beside the stamp bound) and in internal/gatecli/farmdoc.go beside the copy-back lines. (b) Build it: on the farm, also stamp the untracked ignored files (git ls-files --others --ignored --exclude-standard -z) before and after the commands in RunAttempt when ListWritten is set, and count the new or changed ones in the RunResult so copyBackWritten's dropped line counts them."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/farmresults_test.go:351
    summary: No test checks the dropped-files line, the Goal's guard against a silent loss and the bug's own symptom, nor the farm-side bound on the files it sends
    fix: "In internal/gatecli/farmresults_test.go (package gatecli), extend TestFarmWrittenFilesCopyBack, or add a table of rows beside it inside the same test, that calls copyBackWritten with a zero tierResult whose record.Outcome is \"passed\", a bytes.Buffer as stderr, a farmWrittenFiles and a farmwire.RunResult. One row names a file never sent plus WrittenUnnamed 3, and asserts the exact line from a literal: it names the file and \"and 3 more it did not name\", it is in causes and the log, and record.Outcome stays \"passed\". Another row has a whole file and asserts the copied-back line and that causes stay empty. In lymnet/farmserve/results_test.go (package farmserve), add rows to TestResultsFileChunks, or a sibling table in it, for writtenFileChunks: a file over the limit and a symlink each give an error, and a 33 KiB file gives two chunks naming its path and mode."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:62
    summary: The change description's account of what was not run names TestFarmLeaseFlowsOnOneLiveFarm and TestFarmWorktreeFlowsOnOneLiveFarm but leaves out TestFarmListenerLifeCycle, which the gate lists among the changed tier1 tests left unrun
    fix: "In _lym/landing/summary.md under ## To check by hand, add TestFarmListenerLifeCycle to the live-farm flows named, and add the call that runs them: lym gate test --tier 1 ./internal/gatecli -- -run '^(TestFarmLeaseFlowsOnOneLiveFarm|TestFarmListenerLifeCycle|TestFarmWorktreeFlowsOnOneLiveFarm)$'"
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:72
    summary: The Merge danger section calls the door two-way, but the diff changes the farm wire protocol another machine's binary reads (ProtocolVersion 18, frame type 30, new RunResult and SocketMessage fields)
    fix: "In _lym/landing/summary.md under ## Merge danger, set the line to **Door:** one-way, and keep **Blast radius:** farm. The sentence in To check by hand that peers must run this build before they take runs already names the cause."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gaterun/attempt.go:192
    summary: Deletions, new non-regular entries such as symlinks, and every write after a failed post-run listing are neither carried back nor named, so the caller gets no dropped line for them
    fix: "In RunAttempt with ListWritten set, count the files of before that after lacks and the new entries of after that writtenFiles skips as non-regular, and when the after listing fails mark the writes unknown. Carry both in a new RunResult field, for example WrittenUncarried int with json tag written_uncarried,omitempty, set in cmd/lym/farmjob.go and pinned in the frozen-shape rows of lymnet/farmwire/pairing_test.go. In copyBackWritten, name that count in the dropped line beside the unnamed count, and say the writes are unknown when the listing failed."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmresults.go:243
    summary: copyBack never carries a mode change, since os.Root.WriteFile applies the mode only on create and an equal-content file is skipped, so a mode-only write the farm listed is neither copied nor named
    fix: "In farmWrittenFiles.copyBack, after the content comparison or write, Lstat the worktree file and when its Mode().Perm() differs from file.mode call worktree.Chmod(path, file.mode), which os.Root has in the repository's Go 1.26. Count a name whose content or mode changed as copied, and a Chmod failure as dropped with its log line. Add a row to TestFarmWrittenFilesCopyBack with equal content and mode 0o755 that lists the name as copied and asserts the mode."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun.go:230
    summary: The local stray line is skipped only when it equals the farm's line byte for byte, so when a stray file did not come back the caller adds a second, different stray line to stderr and the causes
    fix: "In runTierChecked, return result unchanged when result.strayLine is already set, since that run already failed on its stray files and its line names them; keep the comment above the function in step with that rule."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:778
    summary: The operator's farm doc says what comes back from a farm run but does not say that the files its tests write in the tree now come back, nor what the dropped-files line means and its --host local way forward
    fix: "In docs/gate-farm.md beside the JUnit paragraph at line 778, add sentences that a farm run's new or changed non-ignored files come back to the worktree, that a stderr line names those copied back, and that a file past the 32 MiB bound or past the result's named files is dropped and named in a line whose way forward is --host local."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farmresults.go:282
    summary: The dropped line prints 1 files it did not name for a single unnamed file
    fix: "In copyBackWritten, render the unnamed count with the singular file when result.WrittenUnnamed is 1, in both the case alone and the and-more case."
---

### [MEDIUM] The written names have no byte bound, so a result can overflow its frame

**Location:** `cmd/lym/farmjob.go:65`

**Issue:** `MaxWrittenNamed` caps the count at 200.
`sendRunEnd` (`lymnet/farmserve/connection.go:818-822`) drops any result whose JSON is over `MaxFrameBytes` (64 KiB, `lymnet/farmwire/conn.go:21`).
200 paths averaging about 320 bytes reach that size.
The run then ends with no result: the farm verdict is lost and the tier reruns elsewhere.
On a hub that keeps the row off, the peer rerun overflows the same way.

### [MEDIUM] Paths the farm names can write into `.git`

**Location:** `internal/gatecli/farmresults.go:236`

**Issue:** Before writing a name, the caller checks only that `os.Root` admits it.
The farm is another machine.
A name like `.git/hooks/pre-commit` in a prime checkout runs code on the caller.
`.git` in a linked worktree replaces its `gitdir:` file.
`git ls-files --others` never lists such a path, so dropping it costs a legitimate run nothing.
A FIFO at a named path blocks `ReadFile` for good.

### [MEDIUM] Ignored writes are neither copied back nor named

**Location:** `internal/gaterun/strayfiles.go:92`

**Issue:** The listing is `ls-files --others --exclude-standard`, so a write to an ignored path is never seen.
The Goal's Scope says "Cover any farm run whose tests write files in the tree" and "Until a write is copied back, the result says the farm dropped it."
Naming ignored writes would put a dropped line on every run that leaves ignored caches.
The choice between the bound and the cost belongs to the parent.

### [MEDIUM] The dropped-files line has no test

**Location:** `internal/gatecli/farmresults_test.go:351`

**Issue:** `TestFarmWrittenFilesCopyBack` covers `ReceiveWritten` and `copyBack`, but nothing calls `copyBackWritten`.
So no test checks the line that names dropped files, the unnamed count, its place among the causes, or that a pass stays a pass.
The original bug was exactly a loss nothing reported.
On the farm side, `writtenFileChunks` and its refusals have no row, though `TestResultsFileChunks` covers the same reader for the JUnit file.

### [MEDIUM] A changed tier1 test is left out of the account of what was not run

**Location:** `_lym/landing/summary.md:62`

**Issue:** The gate lists `TestFarmListenerLifeCycle` with the two live-farm flows as changed tier1 tests that were not run.
The change description's To check by hand section names only the other two.

### [MEDIUM] The merge-danger door is called two-way across a protocol change

**Location:** `_lym/landing/summary.md:72`

**Issue:** The diff raises `farmwire.ProtocolVersion` to 18 and adds frame type 30 and new `RunResult` and `SocketMessage` fields.
Every peer's binary reads that format.
A peer on either side of the change gets no lease from the other until both are rebuilt, and so does a revert.

### [LOW] Deletions, non-regular writes and a failed listing go unnamed

**Location:** `internal/gaterun/attempt.go:192`

**Issue:** `writtenFiles` skips non-regular entries and never sees a deletion.
When the post-run `UntrackedFiles` call fails, `RunAttempt` returns before setting `Written`.
In each case `copyBackWritten` returns early and the caller learns nothing.
The summary states that deletions are not carried, but the result never says so.

### [LOW] A mode change never comes back

**Location:** `internal/gatecli/farmresults.go:243`

**Issue:** The stamp includes the mode, so a `chmod` lists the file as written.
`copyBack` then skips it because its content is equal.
For a new content, `WriteFile` keeps the worktree file's old mode and the file is reported as copied back.

### [LOW] The stray line is deduplicated by byte equality alone

**Location:** `internal/gatecli/tierrun.go:230`

**Issue:** A stray file that is dropped, unnamed or non-regular does not come back.
The caller's listing then names fewer files, and a second, different stray line joins the causes and replaces `strayLine`.
A farm build whose stray-line wording differs does the same.

### [LOW] The operator doc does not describe copy-back

**Location:** `docs/gate-farm.md:778`

**Issue:** The doc describes the JUnit file's return and its bound, but not the written files, the two new stderr lines or the dropped line's way forward.

### [NIT] Plural for one unnamed file

**Location:** `internal/gatecli/farmresults.go:282`

**Issue:** For one unnamed file the line reads `1 files it did not name`.

## Rejected

- Unfinished farm runs say nothing about writes (code-scope 1, code-correctness F5).
  An end with no result is a no-verdict end: `runFarm` reruns it once here or on a peer, and the rerun redoes the writes.
  A cancelled call or a peer rerun with no result ends with no pass, so no pass hides a lost write.
  The overflow cause is kept as F1.
- The job stand-in lists no written files (code-affected-set F1).
  The stand-in never set `StrayFiles` either, and no `lymnet` test needs `Written`.
  The contract test compares what its rows run.
  The gap in tests of the new paths is kept as F4.
- A worktree file edited while the run was queued or running is overwritten by copy-back.
  A gate call blocks the agent that made it, and a local run's test writes the same file over any such edit.
  This is no defect in the diff.

## Focus departures

- "lymnet farmserve, farmlisten and farmwire: the shared chunk buffer bound against the worst case …": the chunk-buffer bound holds, at about 88 MiB of a 128 MiB bound.
  The frame bound that breaks is the result frame's, not the chunk buffer's, so the finding (F1) sits in `cmd/lym/farmjob.go`.
  The older-peer case is settled by the existing version check, which gives such a farm no lease.
