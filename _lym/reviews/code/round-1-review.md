---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gitrepo/gogit.go#readGoGit
    summary: "After a release, the next read of a ref or the config decodes the whole pack index again and arms no release, so a waiting process that polls a ref holds the index for the rest of its life."
    fix: "In internal/gitrepo/gogit.go, build the index only when a read looks up an object. Remove the unconditional syncPacks call at the start of readGoGit. Have the first object lookup of each read run it instead: in checkoutStorage's EncodedObject, EncodedObjectSize, HasEncodedObject and IterEncodedObjects, set lookedUp, call syncPacks once per read, keep its error on the store, and return that error from the lookup. Reset the per-read flag and error under mu before read runs. Add the same override for HashesWithPrefix, which go-git's ResolveRevision reaches through a type assertion and which today is promoted from filesystem.ObjectStorage without setting lookedUp. After read returns, return the kept sync error when there is one, so a closure that skips a failed lookup still reports it, as now. Keep the ErrObjectNotFound retry as it is. A ref or config read then decodes nothing, and every read that builds an index arms the release. Extend the IdleStore case of TestObjectStore_ReleaseReturnsPackIndexMemory: pass repo to the case's release function, and after the idle period call repo.HeadDetached() before the live heap is measured; the case must fail on today's code. Update the readGoGit doc, internal/gitrepo/doc.go and pattern/PATTERN-gitrepo-client-boundary.md, which say each read compares the pack set first, to say each read that looks up an object does. Unverified: that no other go-git call made inside a readGoGit closure reaches the index past these five methods."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/detachfront.go:512
    summary: "No test bounds the heap of a gate call waiting on its detached run: deleting the ReleaseObjectMemory call in front.run leaves every test green."
    fix: "Add a tier1 test in internal/gatecli that runs front.run in the test process, over a git repository whose pack holds many objects, with the detachSeams launch function standing in for the runner. While the front waits, poll the live heap until it is back within a fixed slack of the heap read before the call, or a deadline passes, and only then write the run's exit file. Fail when the heap never fell. The live heap must be read without calling runtime.GC, or the index alone be asserted, so that the bound does not pass without the release. Do not call t.Parallel, and say why. TestGateTest_DetachedRun_FrontLifeCycle cannot take the case, since it is parallel and runs each front in a process of its own; name the new test and that area in the change description. Correct the change description's line saying the one gitrepo test bounds every kind. Unverified: that newFrontOver in detachfront_test.go can be pointed at a real repository, and that the package's test-count baseline admits the test without lym gate baseline raise."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/runpusher/run.go:579
    summary: "The growth of the dobby and the board pusher during work, which the board entry names, is not cut: neither drops what a pass loaded before it waits, and the change description says their working peak is not cut."
    fix: "In internal/runpusher/run.go call gitrepo.ReleaseObjectMemory() right before each of the two deps.Wait calls, at lines 533 and 579; the package already imports internal/gitrepo. For the dobby, release before the sleep between ticks when the wait is long enough to be worth decoding the index again. internal/dobbyengine must not import gitrepo, since seam_enforcement_test.go holds its import list, so do it in the Sleep function internal/beamcli/dobbydeps.go line 448 wires, for a wait at or above a named threshold. Then replace the change description's lines 56 to 58 with what each process now drops and when. In docs/research/wait-process-live-after-figures.md and its docs/research/README.md entry, say in the outcome what was done for the dobby and the pusher, and that no live profile has been taken. Unverified: how often the dobby's waits reach the threshold on a busy hub, so state no saving for it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/logger/retention.go:22
    summary: "The heap report a process writes on SIGUSR1 is never deleted: its name ends in .log.heap.json, which the trace retention sweep does not match, so the sweep removes the trace and leaves the report."
    fix: "Declare the suffix .heap.json as one exported constant in internal/logger and use it in cmd/lym/heapsignal_unix.go in place of heapReportFileSuffix. In internal/logger/retention.go have planSweep match a trace file name with that suffix optionally appended, so a report joins its trace's group by trace id and pid and is deleted with it. Leave TraceFilesFor on the present pattern, so a report is never listed as a trace. Extend TestSweep_GrammarScope, or the count-bound test beside it, with a report beside a doomed trace and one beside a kept trace, instead of adding a test. Update the Sweep doc comment, which says files that do not match the trace file name are untouched."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: _lym/landing/summary.md:4
    summary: "The change description claims more than was measured: that most of what the three processes keep live is the pack index, that a decode after an idle spell costs about a tenth of a second, and that go-git's offset map is built on a read through a delta."
    fix: "Line 4: say the pack index is the holder found by reading the code, and that no live profile has confirmed its share. Line 8: go-git builds the offset map on the first read of any packed object, since decodeObjectAt calls FindHash for each one. Lines 6, 17, 18 and 54: the test reads a loose commit, so 30 bytes per object and 7.5 ms leave the offset map out. Have writePackedBlobs end its fast-import stream with a commit and have the test read that packed commit, then quote the figures its log gives; raise packIndexMinBytesPerObject only as far as the new log supports. If the fixture stays as it is, say both figures exclude the map and drop the tenth-of-a-second line. Line 23: say the front's memory is attributed to its git reads from the code, not from a profile. Line 49: the heap before that case's read was about 4.6 MiB, because it still held the first case's index, so quote the figures again once F6 is fixed."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/gogit_test.go#TestObjectStore_ReleaseReturnsPackIndexMemory
    summary: "The ReleaseObjectMemory case measures its starting heap while the IdleStore case's index is still live, which loosens its bound by about 3 MiB against a slack of 1 MiB."
    fix: "Call ReleaseObjectMemory() right before before := liveHeapBytes() in the test's step function, so each case starts with no index live. Run the test and check in its log that both cases report about the same live heap before the read."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gitrepo/gogit.go:217
    summary: "Three comments still describe the index as it was before the change: the objectStore doc says a decode costs seconds of CPU, and the gogit.go header and doc.go say a process decodes an index once per pack set."
    fix: "In internal/gitrepo/gogit.go line 217 drop the words seconds of, matching the edit made in pattern/PATTERN-gitrepo-client-boundary.md. In gogit.go line 3 and internal/gitrepo/doc.go line 61 say the index is decoded once per pack set while the process keeps reading, not once per handle, as the PATTERN file now does."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/clihelp/annotations.go:18
    summary: "The WaitingProcessAnnotation doc names only the smaller heap growth, while the annotation now also decides whether SIGUSR1 writes a heap report or ends the process."
    fix: "Add one sentence to the constant's doc: such a process writes its heap report on SIGUSR1, where the system has that signal."
---

### [BLOCKING] A ref read after a release brings the index back for good

**Location:** `internal/gitrepo/gogit.go`, `readGoGit` (lines 460-468) with `syncPacks` and `dropHeld`

**Issue:** `readGoGit` calls `syncPacks` before every read, whatever the read needs.
`dropHeld` sets `indexed` to false, so the first read after a release decodes every pack index again.
`syncPacks` builds through `s.objects`, not through `checkoutStorage`, so the build does not set `lookedUp`.
When the read is of a ref or the config, `lookedUp` stays false, the deferred `armIdleRelease` does not run, and the timer has already fired.
The index then stays until some later read looks up an object and the store goes idle again.

Such polls exist.
`fabricengine.HeadContains` reads HEAD alone while its kept answer holds, and `codeTipAt` "reads two refs and no history" for an unchanged run.
Both exist so that a polling caller reads no objects.
The existing idle test names the same case: "A waiter that polls a ref reads no object, so its polls must not hold the drop off."
That test polls before the release and checks only the object cache, and the new heap test never polls after a release, so neither catches this.
I established this by reading the code; I did not drive it with a test, since this round may not add one.

### [MEDIUM] The gate front's release has no test that holds it

**Location:** `internal/gatecli/detachfront.go:512`

**Issue:** The board entry asks for a heap bound per long-lived kind, in a test that fails if it grows back.
The new test calls `ReleaseObjectMemory` itself and never runs a front.
The change description's line that one shared test bounds every kind is therefore untrue for this kind, whose cut is a call at the wait and not in the store.
For the step, the dobby and the pusher the shared store test is the form the added entry allows, once F1 is fixed.

### [MEDIUM] The dobby's and the pusher's working memory is left as it was

**Location:** `internal/runpusher/run.go:533` and `:579`, `internal/beamcli/dobbydeps.go:448`

**Issue:** The entry names their growth to 210-220 MiB within two minutes of work.
It asks to drop what the next pass does not need before waiting, or to load it per pass.
The added entry repeats it for the pusher: "Cut the pusher's work wherever it runs".
The diff gives them only the 30 s idle drop.
The pusher's base interval is one minute, so it holds a pass's index for at least the first half of each wait.
No added entry or ruling accepts the gap.
The study is marked `acted-on` with an outcome that does not say its third finding, on their working peak, still stands.

### [MEDIUM] Heap reports outlive their traces

**Location:** `internal/logger/retention.go:22`, `cmd/lym/heapsignal_unix.go:45`

**Issue:** `traceFilePattern` ends in `\.log$` and `planSweep` skips every other name.
The report therefore stays in the logs directory after the sweep has deleted the trace it belongs to.
Each profiled process leaves one file, with no age or count bound.

### [MEDIUM] The change description states attributions and costs nobody measured

**Location:** `_lym/landing/summary.md`, lines 4-9, 17-18, 23, 49 and 54

**Issue:** The index is put at about 40 MiB, against 134-187 MiB for a step and 329 MiB for the dobby.
The rest is assigned to the offset map and collector headroom, and neither was measured.
The fixture's commit is loose, so its read never builds the offset map, and the size and time figures both leave it out.
The figure for the second case is presented as close to its starting heap.
My run of the test logged 4638 KiB before the read and 1617 KiB after the release.

### [LOW] The second heap case starts with the first case's index live

**Location:** `internal/gitrepo/gogit_test.go`, `TestObjectStore_ReleaseReturnsPackIndexMemory`

**Issue:** The `IdleStore` case ends with a read that decodes its index again, and its timer belongs to a synctest bubble that has ended.
My run logged 1609 KiB before the read in the first case and 4638 KiB in the second.
A release that dropped the old store but not the case's own would still pass.
The test otherwise fits its tier: it passed in 2.95 s, and it is serial, so the package's parallel tests do not run beside it.

### [LOW] Comments still describe the old lifetime and cost of the index

**Location:** `internal/gitrepo/gogit.go:3` and `:217`, `internal/gitrepo/doc.go:61`

**Issue:** Each contradicts a line the diff added in the same file or in the PATTERN background.

### [NIT] The annotation's doc omits the signal

**Location:** `internal/clihelp/annotations.go:18`

**Issue:** Setting the annotation now also changes what SIGUSR1 does to the process, and the doc does not say so.

## Rejected

- The scope lens's separate finding that the holders are named for one shared store only: its measurable part is F5, and the live profiles are the operator's by the added entry.
- A missing test for the SIGUSR1 hook: the case neither broke before nor guards something critical, and the change description says it is untested.
- A release that meets an armed or fired timer: `mu` covers both, and the worst case is one spare collection.
- Descriptors or packfiles left open by `Reindex`: `KeepDescriptors` and `MaxOpenDescriptors` are at their defaults, so each packfile is closed after its read, and the offset map goes with the index.
- Waits in the front ahead of the release: waiting for the key directory's lock happens before the tree identity read that loads the repository.
