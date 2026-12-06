---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gaterun/prebuild.go#prebuildLym
    summary: The source key is hashed from the files before go build reads them, and the binary is indexed under that key unchecked, so an edit made while the build runs indexes a binary of the new content under the old content's key.
    fix: "In prebuildLym in internal/gaterun/prebuild.go, after storePrebuilt succeeds and before indexSource, compute the key again with build.sourceKey(ctx, spawnTier) and call indexSource only when the second key equals sourceKey; when they differ, log at Info that the source changed during the build so the build is not indexed, and return the stored binary as now. Extend the sourceKey doc comment or the PrebuildLym doc comment with one line saying a build whose source changed while it ran is not indexed. The re-key costs one more go env, go list -deps and file hash per build that misses the index; the go list -deps of ./cmd/lym measured 0.06 s here."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runner.go:208
    summary: On the farm the source key never repeats, since go env -json carries GOMOD under a run directory ramRoot.newRun names at random and the run's HOME is per run too, so the farm stamp reuses nothing and only adds a go env, a go list and a hash of every file to each farm prebuild.
    fix: "Delete the line attempt.Stamp = gaterun.BuildStamp(request.Revision, request.Modified) at internal/farmserve/runner.go:208. Gaterun.Attempt is then built only there, so also delete the Stamp field and its comment from the Attempt struct in internal/gaterun/attempt.go and drop Stamp: attempt.Stamp from the LymBuild literal in RunAttempt. In _lym/landing/summary.md delete the sentence \"The farm stamps with the caller's revision and modified flag, which its build already passes as linker flags.\" and add a design-decisions bullet saying a farm run builds every time, because each run's tree and home lie in a fresh directory whose paths the go env holds. Keying the farm by source would need the go env's per-run paths rebased on the run directory, which is unverified: every go env entry that carries a per-run path was not listed."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/README.md:453
    summary: The study's index outcome, its report preamble and the change description say a call reads git status once, but a farm-routed call still runs a second git status through worktreeTree.Identity's HasUncommittedChanges.
    fix: "In docs/research/README.md:453 and in the outcome of docs/research/speed/test-time-remeasure-2026-12-06/report.md:9, change \"a call reads `git status` once\" to \"a call that runs on this machine reads `git status` once\". In _lym/landing/summary.md change the heading \"**A call reads `git status` once.**\" to \"**A call that runs on this machine reads `git status` once.**\" and add a sentence under it: a call sent to the farm still reads it a second time for the build's VCS stamp."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/test_integration_test.go:1479
    summary: TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild widens its build assertion to drop every go env and go list record, though go list never runs once go env fails, and no commit of the range carries a Loosened-Check trailer.
    fix: "In internal/gatecli/test_integration_test.go:1479-1481 narrow the slices.DeleteFunc predicate to len(record.Args) > 0 && record.Args[0] == \"env\", so a stray go list before the build still fails the test, and add a commit to the range whose message carries the trailer Loosened-Check: TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild drops the source key's go env record; the stand-in prints no go env, so the key is unread and the call still builds. Unverified: that the narrowed test still fails once the build assertion it covers is broken."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfixer.go#rewriteTreeIdentity
    summary: When the write of the fixer's tree identity fails it is only logged, so the re-run takes the front's pre-fixer identity, and with HEAD unchanged and the fixer's edits uncommitted the green record opens as clean and records a pass for content it did not test.
    fix: "In rewriteTreeIdentity in internal/gatecli/detachfixer.go, when the marshal or the fsx.AtomicWriteBytes fails, also remove the run's tree file with os.Remove(d.path(treeFile)), logging a removal error other than os.ErrNotExist, so the re-run's runRequest finds no identity and reads git status itself; extend the function's doc comment with one line saying a failed write removes the old identity."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/pool.go:140
    summary: The docs of the hub's and the farm's prebuilt stores describe them only as keyed by the binary's content, though they now also hold source- index entries that hand back a build without a go build.
    fix: "Extend the PrebuiltDir doc comment at internal/gateslot/pool.go:139-140 and the FarmPrebuiltDirName doc comment at internal/lymdirs/dirs.go:401 with: it also holds an index entry per source key that names the binary built from that source."
---

### [MEDIUM] A build whose source changes while it runs is indexed under the old source's key

**Location:** `internal/gaterun/prebuild.go#prebuildLym`

**Issue:** `prebuildLym` takes `sourceKey := build.sourceKey(ctx, spawnTier)` before it starts `go build`, and after the build it calls `indexSource(build.StoreDir, sourceKey, ...)` without checking the key again.
A compiled or embedded file edited while the build runs, as an agent does beside a detached gate call, yields a binary of the new content indexed under the old content's key.
A later call on the old content gets that binary without a build, and the index refresh in `storedBySource` keeps it alive while calls go on.
Its tests then run against code that is not the tree's, which the green record can record as a pass for that tree.
This is the focus question "an unchanged key never returns a stale binary", and it does not hold in this window.

### [MEDIUM] The farm's source key is new on every run

**Location:** `internal/farmserve/runner.go:208`

**Issue:** `lymSourceKey` hashes all of `go env -json` but `GOGCCFLAGS`.
On the farm the build root is `opts.RunDir/<tree>` (`runner.go:134`, `:205`), and `ramRoot.newRun` names every run directory at random (`ramroot.go:137-154`).
So `GOMOD` differs on every run, and the per-run home directory (`ramroot.go:163-170`) feeds other entries too.
The stamp therefore never finds an index entry on the farm, while each farm prebuild pays the key's `go env`, `go list -deps` and hash of every file.
The change description says the farm stamp turns the index on, which the code does not bear out.
The focus question on the farm stamp itself has a clean answer: `BuildStamp(request.Revision, request.Modified)` matches the `-ldflags` stamp `buildvcs.StampFlags` puts in the same build.

### [LOW] "A call reads git status once" does not hold for a farm-routed call

**Location:** `docs/research/README.md:453`

**Issue:** `worktreeTree.Identity` (`internal/gatecli/farmattempt.go:112-122`, called at `:485`) still runs `gitrepo.HasUncommittedChanges`, a `git status --porcelain`, after `readStartTree` read the dirty paths.
The goal's item 2 named the two runs the study measured with `--host local`, and both are gone, so the goal is met.
The claim in the index outcome, the report preamble (`report.md:9`) and the change description is wider than that.

### [LOW] The prebuild scenario test drops more records than the change needs, with no Loosened-Check trailer

**Location:** `internal/gatecli/test_integration_test.go:1479`

**Issue:** The filter drops every `env` and `list` record before asserting one build and one tier invocation.
`lymSourceKey` returns at the failed decode of the stand-in's empty `go env` (`sourcekey.go:949-956`), so `go list` never runs here, and dropping it hides a stray `go list` a later change might add.
The rubric treats a widened assertion of a test at the review base as a finding without a `Loosened-Check:` trailer, and commit 6d17372de gives the cause in prose only.

### [LOW] A failed rewrite of the fixer's tree identity leaves the re-run on the pre-fixer identity

**Location:** `internal/gatecli/detachfixer.go#rewriteTreeIdentity`

**Issue:** `rewriteTreeIdentity` logs a failed write and returns, and the re-run's `runRequest` reads `tree.json` again (`detachrun.go:402`).
`readStartTree` takes the recorded `Dirty` whenever HEAD's tree matches it.
If the fixer left uncommitted edits on an unchanged HEAD, the re-run opens the green record as clean and can record a pass for HEAD's tree over content it did not test.
Before this change the runner read `git status` itself, so the failed write cost nothing.

### [NIT] The prebuilt stores' docs name the content hash only

**Location:** `internal/gateslot/pool.go:140`

**Issue:** `PrebuiltDir`'s doc (`pool.go:139-140`) and `FarmPrebuiltDirName`'s doc (`lymdirs/dirs.go:401`) describe the store as keyed by content alone.
Both stores now also hold `source-` index entries, which a reader of those docs does not learn of.

## Rejected

- The code-correctness lens's claim that the documented bound misses an edit made between the front's read and the runner's start: the front starts the call, so "the worktree is not read again after the call starts" in `gatecli/doc.go` covers that window; only the failed-rewrite path, kept as F5, falls outside it.
- The code-affected-set lens rated the `git status` claim MEDIUM and the code-scope lens LOW; kept once as F3 at LOW, since goal item 2's two measured runs are gone and only the wording overreaches.
- The repeated `.partial-` staging suffix in `indexSource` and `copyIntoPlace`: no code depends on the two literals matching, so it is not a name that can go stale under PATTERN-code-conventions.
- A claim-of-improvement finding against the change description for having no after figures: the record's added entry "No after figures in this task" rules them out, and the description gives the baseline, the removed build step and the tests that show it is skipped, as that entry asks.
