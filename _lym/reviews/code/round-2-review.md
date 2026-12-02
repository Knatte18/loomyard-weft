---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "snapshotReader.branchExists now has two callers, addSteps.readBranches (add.go:415) and targetWeftTip (checkout.go:108), both reached from the exported Add and Checkout verbs."
  - id: F2
    status: open
    answer: "The listed sites read through the reader now, and leaving the cleanup helpers out is justified. Other field reads of moved verbs still bypass it: inspectPair and weftBranchExists in remove, settle and add, and the origin judge's ref reads. The reader's HEAD reads go through go-git's HeadRef, which has no fallback for non-files ref storage. Carried as F1."
  - id: F3
    status: resolved
    answer: "The rebuttal holds: taskbranchdiscard.go:17-18 says the discard archives and deletes whether or not the work is landed. The new subtest drives DiscardTaskBranch over real repositories. It asserts the tip kept after Remove, the archive tag on origin, and both refs deleted. TestEngineTests_StayWithinTheBuilderCallCap passes at tier0 on this tree."
  - id: F4
    status: resolved
    answer: "TestTakeOverRun_LandsTheEntryOnATipPushedWhileItsPushWasRejected rejects the landing pushes through the new push hook. It asserts each branch's parent is the last pushed commit and the retry count is 3."
  - id: F5
    status: resolved
    answer: "LocalConfig returns r.Config(key) when the go-git read fails with git.ErrUnknownExtension. goGit wraps with %w (gogit.go:50), and go-git v5.19.1 wraps the extension check's error with %w (repository_extensions.go:116)."
  - id: F6
    status: resolved
    answer: "readFields appends errorParts(err), so a field's joined failures land flat in joinReadFailures' join. A lone failure is returned unjoined, and recordTransportFailures classifies both shapes."
  - id: F7
    status: withdrawn
    answer: "Rebuttal accepted. go-git's decoder merges repeated blocks, and the two split rows of TestLocalConfig pass at tier1 on this tree."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: "The shape check now refuses dot == len(rest)-1, and the branch.task. row asserts the error."
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: scope
    location: internal/fabricengine/remove.go:335
    summary: "Field reads of moved verbs still open their own handles, with no non-files fallback. These are inspectPair (remove.go:649, 654) from remove's FieldPair and the settle's FieldSettle (pendingteardown.go:95), weftBranchExists from remove's FieldRemovedPair (remove.go:311) and add's readBranches (add.go:419), and origin reconcile's RefSHA reads (originreconcile.go:244, 340). The reader's HEAD reads use go-git HeadRef, which also lacks the fallback."
    fix: "(1) Give `inspectPair` (remove.go:636) a first parameter `reader *snapshotReader`. Replace `localBranchExists(l.WorktreePath(), warpBranch)` there with `reader.branchExists(l.WorktreePath(), warpBranch)`, keeping the `look up branch %s` wrap. Callers: remove.go:335 `readPair` passes the removal's reader, which means threading it from the FieldPair closure in `removeRun.reader`. pendingteardown.go:95 passes the `reader` in scope, and pairparts.go:16 passes `newSnapshotReader(l.HubPath, nil)`. (2) Give `weftBranchExists` (weftwiring.go:79) a first parameter `reader *snapshotReader` and read through `reader.branchExists(weftRepoRoot, branch)`. Keep its contract that an unresolvable root or a failed read reports false. Pass the verb's reader at remove.go:311, remove.go:654 and add.go:419. Pass `newSnapshotReader(l.HubPath, nil)` at the callers with none in scope: addparent.go:70, pairbranch.go:141 and 179, remoteleftover.go:89, weftbranch.go:27 and originreconcileended.go:112. (3) In snapshotread.go, generalize `branchTip` into `refTip(dir, ref string)`, which reads `RefSHA` on files storage and `RefObject` otherwise, with a missing ref as an empty SHA. Keep `branchTip` as `refTip(dir, \"refs/heads/\"+branch)`. Thread the origin judge's reader into `originTargets` (originreconcile.go:340, tracking refs) and `judgeBranch` (originreconcile.go:243-244, local tip). Keep judgeBranch failing on an absent local branch, as RefSHA's ErrRefNotFound does today. originjudge.go:40 and 114 pass the reader built in `reconcileReader.reader`, and destroy.go:2282 passes `newSnapshotReader(l.HubPath, nil)`. (4) Add `snapshotReader.headRef(dir string) (branch string, detached bool, err error)`. On files storage it returns `r.repo(dir).HeadRef()`. Otherwise it calls `r.repo(dir).SymbolicRef(\"HEAD\")` and strips `refs/heads/`, reading a git failure that HEAD is not symbolic as detached. Use it in add.go:583 (`readHead`), checkout.go `readBranches` and reconcile.go `readNextPair`, making `readBranchFrom` take `(reader, dir)`, and in detach.go:147 (`ReadDetachState`). Unverified: the exit code and message git gives for `symbolic-ref HEAD` on a detached HEAD, since gitrepo.SymbolicRef passes no `-q`. The fixer must tell that case from other git failures, for example by adding a typed gitrepo read for it, which then joins `gitrepoPinnedRunBoundMethods` in cmd/lym/gitrepoboundary_test.go. Also unverified: whether `takeoverLanding.readBranch`'s `reader.repo(weft).CurrentSHA()` (takeoverwrite.go:340) needs the same fallback, since CurrentSHA is go-git only (gitrepo.go:136)."
---

### [MEDIUM] Moved verbs' field reads still bypass the reader, and its HEAD reads have no non-files fallback

**Location:** internal/fabricengine/remove.go:335

**Issue:**
The amended entry asks that the moved verbs read through the reader, with `gitrepo.New` called in the reader for the verbs it serves.
It also asks that ref, `HEAD`, upstream and branch reads fall back to git when `extensions.refStorage` is not `files`.
The record's Constraints repeat that every in-process ref read of the reader keeps that fallback.
Round 1's fixer threaded the reader through every site F2 listed.
Field reads it did not list still reach `gitrepo.New(...).BranchExists` or `RefSHA` directly:

- `inspectPair` (remove.go:649, 654), reached from remove's `FieldPair` through `readPair` (remove.go:335) and from the settle's `FieldSettle` (pendingteardown.go:95);
- `weftBranchExists`, called from remove's `FieldRemovedPair` (remove.go:311) and from add's `readBranches` (add.go:419), on the line after the read this round fixed;
- origin reconcile's `readTargets` through `originTargets` (originreconcile.go:340) and its `readBranches` through `judgeBranch` (originreconcile.go:244).

go-git refuses a repository with an unknown extension, which `refStorage` is in v5.19.1 (`builtinExtensions` in repository_extensions.go).
On such a repository these reads fail, and `weftBranchExists` turns the failure into "absent".
The HEAD reads the round moved onto the reader, `reader.repo(dir).HeadRef()` in add's `readHead`, checkout's and reconcile's `readBranchFrom`, and `ReadDetachState`, are go-git reads with no fallback either.
Routing them through `reader.repo` opens the handle in the reader but does not add the fallback the entry asks for.
Severity stays MEDIUM, as carried: a `files` repository, the default, reads correctly.

## Rejected

- Focus 1 (PATTERN-test-only-code): no defect.
  Every function the diff adds has a production caller: the hub-wide field reads are registered in `newSnapshotReader`, and `branchExists` is called from `addSteps.readBranches` and `targetWeftTip`.
- Focus 4 (`LocalConfig`): no defect.
  On a repository go-git refuses for an unknown extension it returns `git config --get`'s answer, global and system included, as its doc comment says.
  On a path that is no repository it returns the open error.
  Repeated `[branch "x"]` blocks are merged by go-git's decoder, and the test rows pass.
  `branch.x.` is an error, as the doc says.
  `git config --get` would answer an invalid key with exit 1, which `Config` reports as unset, but no caller builds such a key.
- Focus 5 (`readFields` flattening): no defect; see the F6 prior entry.
- The change description says that no package outside fabric changes, while `internal/gitrepo` gains `LocalConfig`.
  This is a NIT on a file the changes file does not list, so this incremental round does not raise it.
