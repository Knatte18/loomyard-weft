---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/snapshotread.go:213
    summary: The new method snapshotReader.branchExists has no caller, so no main package reaches it, which PATTERN-test-only-code forbids.
    fix: "Delete `branchExists` and its two-line doc comment at internal/fabricengine/snapshotread.go:211-216. Keep it only if F2's fix routes a moved verb's branch-existence read through it, such as `addSteps.readBranches` (add.go:415) or `targetWeftTip` (checkout.go:109); then it has a caller and stays."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/remove.go:432
    summary: "The goal asks that the reader open the handles of the verbs it serves and that their ref, HEAD and branch reads fall back to git on non-files ref storage. Many field reads of the moved verbs still open their own gitrepo.New handle or read branches outside the reader: go-git BranchExists, RefSHA and HeadRef, with no fallback, and localBranchTip."
    fix: "Thread the verb's `*snapshotReader` into each read helper that a registered field read calls. Replace `gitrepo.New(dir)` there with `reader.repo(dir)`, a branch-tip read with `reader.branchTip`, and a branch-existence read with `reader.branchExists`. Sites: remove.go:432 and 442 (`readRecordsTip`, reached from `readUnderLock`) and remove.go:447 (`localBranchTip`); add.go:415, 528 and 582 (`readBranches`, `readStores`, `readHead`); checkout.go:88, 109 and 116 (`refuseTargetAnchorChange`, `targetWeftTip`); cleanup.go:324 and 346 (`readPrimaryWeftFacts`, `listWeftBranches`); reconcile.go:258 and 452 (`reconcileWarpBinding`, `readBranch`); remoteteardown.go:301 (`localOrFetchedBranchTip`). Leave runners (actions) such as remove.go:681 `deleteWarpBranch` and the fetch and push runners alone. Unverified: whether each listed helper is reached only from a field read and not also from a runner or from a pre-rule read such as cleanup.go:106 or cleanupremotewarp.go:98. Check each helper's callers first, and give a helper with a non-reader caller a reader parameter only where a reader is in scope."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/broadflows_test.go:170
    summary: The diff moves the task-branch discard's local-tip read in process and makes its ancestry a cursor field. No test drives Topology.DiscardTaskBranch over real repositories, so a break that deletes an unlanded task branch locally and on origin goes unnoticed.
    fix: "Extend `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` (broadflows_test.go:170) on the hub it already builds, adding no builder call where it can. Call `Topology.DiscardTaskBranch` (taskbranchdiscard.go:38) on a pair whose task branch holds a commit its parent lacks, and assert that the branch is kept on both sides. Then call it on a branch that is landed and assert that the local and origin refs are gone. Run `TestEngineTests_StayWithinTheBuilderCallCap` to confirm the cap holds. Unverified: that the test's hub lets a pair's task branch be landed without new builder calls, and the exact `DiscardResult` fields to assert."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/broadmerge_test.go:431
    summary: The takeover landing's branch and retry reads are now cursor fields read on every retry. No test drives a rejected landing push, and the takeover tests assert zero retries, so a regression to a once-a-phase read would leave a retry deciding on a stale tip unnoticed.
    fix: "Extend `TestTakeOverRun_MovesARunToThisMachineOrRefusesWithNothingMoved` (broadmerge_test.go:431) with a step that pushes a commit to the landing's records branch on origin, through `pushCommitToOrigin`, before the landing pushes. Assert that the takeover entry lands on top of the pushed commit and that the result reports at least one retry. Unverified: a hook point between the landing's commit and its push. If the lock-wait seam does not reach it, the fixer needs the seam the landing lock (`takeoverLanding.lock`) would signal through `signalLockWait`."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/remote.go:25
    summary: "LocalConfig fails on a repository whose extensions.refStorage is not files, since go-git's open refuses the unknown extension. The git-run Config it replaces answered there, so RecordsBranchHasUpstream now errors for such a records repository and appendBranchPushed drops the remote."
    fix: "In `LocalConfig`, when the read through `readGoGit` fails with an error that `errors.Is(err, git.ErrUnknownExtension)` matches, return `r.Config(key)` instead. That keeps a git read only for storage go-git cannot open. `LocalConfig` then calls a method, not a runner, so `gitrepoPinnedRunBoundMethods` in cmd/lym/gitrepoboundary_test.go is unchanged. Unverified: that go-git v5.19.1's `git.Open` wraps `verifyExtensions`' error with `%w`; `goGit` wraps with `%w` (gogit.go:50)."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/snapshotread.go:151
    summary: readFields appends a field's joined *fieldReadError list as one element, so two failing fields make a nested join. runRule's recordTransportFailures unwraps one level, so it misclasses the failure; the old reader joined every failure flat. Latent while every reader holds nil stores.
    fix: "In `readFields`, when a field's error implements `Unwrap() []error`, append its parts to `failures` one by one instead of the joined error itself, so `joinReadFailures` returns one flat join."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/remote.go:45
    summary: "LocalConfig reads only the last [branch \"x\"] block, since go-git's Section.Subsection returns the last match. A key set only in an earlier block of the same name reads as unset, where git merges repeated blocks."
    fix: "Replace the `HasSubsection`/`Subsection(subsection).Options` lookup with a walk over `cfg.Raw.Section(section).Subsections`. For each subsection whose `IsName(subsection)` holds and whose `Options.Has(name)` holds, take `Options.Get(name)`, the last match winning, and set `set` true. Read the section only after `cfg.Raw.HasSection(section)`, since `Section` adds a missing one."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/doc.go:758
    summary: The package doc still says the lock tests cover each lock with an exported holder. The new teardown-lock test holds the lock directly, and the diff rewords the same claim in the broadlocks_test.go header but not here.
    fix: "Reword doc.go:758 to \"The other tests cover the destruction gate, the required seams, and each lock a verb waits on.\", matching the broadlocks_test.go header."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description says LocalConfig serves the engine's two reads of a records branch's upstream keys. appendBranchPushed reads the remote of the pushed branch on every side, code and bolt included (pushclassified.go:538-540).
    fix: "In the `## Config reads` section, replace the sentence about the engine's two reads with: \"The engine's read of a records branch's `branch.*.remote` and `branch.*.merge` keys, and its read of a pushed branch's remote for the mutation record, use it.\""
  - id: F10
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/remote.go:28
    summary: "A key with an empty last part, such as branch.x., passes LocalConfig's shape check and reads as unset, where its doc says any other key is an error."
    fix: "Extend the refusal condition at remote.go:28 with `|| dot == len(rest)-1`, so an empty last part is refused with the same error."
---

### [BLOCKING] An unreachable reader method lands

**Location:** internal/fabricengine/snapshotread.go:213

**Issue:** `snapshotReader.branchExists` has no caller in production or tests: a grep for `.branchExists(` over `internal/` finds only its definition. PATTERN-test-only-code requires every non-test function to be reachable from a `main` package, so this listed-constraint violation blocks. The code-scope lens raised the same defect.

### [MEDIUM] Moved verbs keep private handles and branch reads outside the reader

**Location:** internal/fabricengine/remove.go:432

**Issue:** The goal's Delivers line asks for `gitrepo.New` called in the reader for the verbs it serves, and for in-process branch and `HEAD` reads with a git fallback on non-files ref storage. Only cleanup's orphan read, the remote teardown's local side, takeover, task-branch discard, `ReadDetachState` and the origin judge's lock callback go through `reader.repo` or `reader.branchTip`. The field reads of add, checkout, remove, reconcile and the cleanup's primary-weft read still open their own handles, and several call go-git `BranchExists`, `RefSHA` or `HeadRef`, which have no fallback. This merges the code-scope lens's F2 and F3.

### [MEDIUM] Task-branch discard has no real-repository test

**Location:** internal/fabricengine/broadflows_test.go:170

**Issue:** `DiscardTaskBranch` deletes a task branch locally and on origin. The diff changes how it reads the local tip and marks its ancestry a cursor. No `_test.go` calls it; battencli stubs it.

### [MEDIUM] Takeover landing retry is untested

**Location:** internal/fabricengine/broadmerge_test.go:431

**Issue:** `FieldTakeoverBranch` and `FieldTakeoverRetry` are cursor fields, read on every retry of a rejected landing push. No test rejects that push, so the cursor marking, which keeps the retry off a stale tip, is pinned by nothing.

### [LOW] LocalConfig has no path for non-files ref storage

**Location:** internal/gitrepo/remote.go:25

**Issue:** go-git v5.19.1's `verifyExtensions` refuses `extensions.refStorage`. The old `git config` read answered there, so `RecordsBranchHasUpstream` regresses for such a records repository. Other go-git reads such as `RemoteURL` already fail there, which limits the reach.

### [LOW] Nested join of read failures

**Location:** internal/fabricengine/snapshotread.go:151

**Issue:** A multi-store field's joined failures sit nested inside the reader's join. `recordTransportFailures` unwraps one level only, so it classes the read by the first store's failure alone. The defect is latent until a reader holds stores.

### [LOW] Repeated config blocks read as unset

**Location:** internal/gitrepo/remote.go:45

**Issue:** `Section.Subsection` returns the last block of a name, so an option set in an earlier `[branch "x"]` block reads as unset.

### [LOW] Package doc's lock-test sentence is stale

**Location:** internal/fabricengine/doc.go:758

**Issue:** The new teardown-lock test holds a lock with no exported holder, which the package doc's test-layout paragraph does not allow for.

### [NIT] Change description narrows LocalConfig's callers

**Location:** _lym/landing/summary.md

**Issue:** `appendBranchPushed` reads the pushed branch's remote on the code, records and bolt sides, not only a records branch's.

### [NIT] Empty last key part is not refused

**Location:** internal/gitrepo/remote.go:28

**Issue:** `branch.x.` reads as unset rather than as the refused shape the doc promises.

## Rejected

- code-tests lens, LOW: fold `TestTeardownLock_TakeOverMovesOntoTheTipPushedWhileItWaited` into the takeover subtest. Rejected: broadlocks_test.go holds one interleaving test per lock a verb waits on, by its own header and the package doc's test layout. This test is the teardown lock's entry there, not a narrow copy of the takeover flow test, which asserts a refusal under a short wait rather than a wait-and-move.
- code-scope lens F1, `branchExists` unreachable: a duplicate of F1, merged.

## Focus notes

- Once-a-phase and cursors: every non-cursor field of the moved verbs is asked once a phase by its rule. The re-asked fields (sweep pairs, remote-warp candidate, teardown origin and tags, takeover branch and retry, discard ancestry) are all cursors. The origin judge's backoff rereads through `Reread`. No defect.
- Hooks path: `gitrepo.Repo.HooksDir` already runs `git rev-parse --git-path hooks`, so no new read is needed and `cmd/lym/gitrepoboundary_test.go` needs no change. Not a defect.
- `LocalConfig` matches the section and key case-insensitively and the subsection exactly, and refuses other sections. Both engine callers pass `branch.<name>.<key>` keys.
- The D7 lock-interleaving criterion: no moved verb's rule asks one field both before and under its lock. The new takeover test asks `FieldSeams` before and `FieldTakeoverFetch` under the lock, and it asserts what its name says. No finding.
- Exported signatures of `internal/fabricengine` are unchanged, and nothing outside fabric and gitrepo changes. The builder-call cap is the verify gate's to decide.
- Merge danger: `two-way` with blast radius `fabric` holds. The diff changes no record format or config meaning, deletes no data, and adds no outward push.
