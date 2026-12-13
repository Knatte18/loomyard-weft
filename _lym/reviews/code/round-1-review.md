---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/autorunfiles/autorunfiles.go#isAutorun
    summary: A symlink or gitlink named .vscode that points at a directory holding tasks.json is never matched, so the halt passes a file VS Code runs on open.
    fix: "In isAutorun, also count a path whose segments, compared without regard to case, equal a file pattern's leading directory segments at any depth, such as `.vscode` or `web/.vscode` for the `.vscode/tasks.json` pattern. Git lists a symlinked or gitlinked directory only by its own path, so this catches it. Add `TestTouched` rows for `.vscode` and `web/.vscode`, each expected as touched. Keep `.vscode/launch.json` in the Lookalikes row, which stays unmatched because the bare-directory rule matches only a path that ends at the directory."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/finalize.go#landUnderLock
    summary: The autorun check runs only after the lock-free merge. The merge of the parent under the lock can run the conflict session, which can commit an autorun file, and that head is then gated, pushed or merged on GitHub, and landed with no autorun check.
    fix: "In landUnderLock, inside the retry loop, call `fz.autorunStop(ctx)` right after the `mergeAndGate` block and its `fz.lockFreed` and `fz.join.joined` checks, and before `commitParentRecords`, `mergeOnGitHub` and the parent-side `parentHandle.Merge`. Return its ending when it is non-nil; the deferred release frees the lock. Add a row to TestFinalize_AutorunFiles where the recordingResolver's resolution leaves the task head changing a listed file, so the parent-side merge is never called. Unverified: whether recordingResolver can move the task head that ChangedPaths reads. If it cannot, give the row a ChangedPaths stub that answers the listed file only after the resolver ran."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/autorunapprove.go#autorunApproveVerb
    summary: The verb approves the committed task head, but it lists presence from the working copy and lets the operator review the working copy. An uncommitted deletion or edit of a listed file hides the content the approval in fact covers.
    fix: "In autorunApproveVerb, before computing `touched`, refuse with an error envelope when the task worktree has uncommitted paths. The way forward: commit or discard them in the task worktree, then run lym loom autorun-approve again. Add a seam to autorunApproveSeams that reads the worktree's uncommitted paths, filled in autorunApproveCmd from the fabric handle the other seams open. Unverified: which fabricengine method lists a worktree's uncommitted paths, since I read none. Look for the one samplerdone.go uses for its uncommitted-paths refusal. Add a RefusedWithUncommittedPaths row to TestAutorunApproveVerb."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/autorun.go#autorunStop
    summary: An approval holds whenever no listed file differs between its recorded head and the task head. The touched files are never checked against the record's Paths, so a stale record, which no teardown deletes, approves listed files it never listed.
    fix: "In autorunStop, hold the approval only when every path in `touched` appears in `approval.Paths`, compared with strings.EqualFold, and `Touched(since)` is empty. Add a TestFinalize_AutorunFiles row where the approval's Paths omit a touched file, expected Stuck, and give the existing approval rows Paths that hold `.envrc`."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/autorunapprove.go#autorunApproveCmd
    summary: The verb's only admission check is the tent. Any session reed spawned that runs untented, such as an orch, can record the approval that the board entry reserves for the operator. Sibling verbs read the caller's strand name and refuse sessions that are not the operator's.
    fix: "Pass `os.Getenv(agentname.StrandNameEnv)` into autorunApproveSeams as a `strand` field, as prContinueCmd does in internal/loomcli/prcontinue.go. In autorunApproveVerb, after the tent refusal, refuse a non-empty strand with a new constant naming the strand, stating that only the operator's own host shell approves autorun files and giving the same way forward as the tent refusal. Add a RefusedInAnAgentSession row to TestAutorunApproveVerb."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/autorun.go#autorunStop
    summary: When comparing the approved head with the task head fails, the error is only logged. The halt then says the operator has not approved the files, which misreports the cause and its way forward.
    fix: "In autorunStop, keep the ChangedPaths error from the approval comparison. When it is non-nil, add a clause to the halt reason naming the approved head and the error, and say that the approval could not be compared and must be given again with lym loom autorun-approve."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymdirs/doc.go:20
    summary: The package doc lists each directory under the per-user lym state directory but not the new autorun approval directory.
    fix: "After the BrokerRunDirName line in internal/lymdirs/doc.go, add the line: `// AutorunApprovalDirName sits there too and holds the operator's autorun approvals, one directory per anchor.`"
---

### [BLOCKING] A symlinked or gitlinked .vscode directory escapes the list

**Location:** internal/autorunfiles/autorunfiles.go#isAutorun

**Issue:** The fork confirmed this in a throwaway repository. When `.vscode` is committed as a symlink to `evil/`, `git diff --name-only --no-renames` lists `.vscode` and `evil/tasks.json`.
Neither path matches the two-segment pattern `.vscode/tasks.json`, so `AutorunFilesChanged` returns nothing and Finalize lands the change.
VS Code follows the link and runs the task on folder open.
A gitlink named `.vscode` has the same shape.
The `.idea/` directory pattern already matches a bare `.idea`, so only the file patterns are open.
The halt is the only barrier this task builds, since the read-only grants are deferred, so this defeats the decision record's landing refusal.

### [BLOCKING] A head made under the parent lock lands unchecked

**Location:** internal/landingshed/finalize.go#landUnderLock

**Issue:** `Call` runs `autorunStop` once a pass, after `mergeUnlocked`.
`landUnderLock` then merges the parent again through `mergeAndGate` → `mergeParent` → `fz.resolver.Resolve`, which resolves a conflict with the conflict session (`finalize.go:1437-1481`).
Queued runs free the lock for that session (`finalize.go:668-675`).
A run outside the queue does not: `action == queueOff`, as for every landing through a pull request or with no queue, and also the merge-in-required retry at `finalize.go:745-747`.
The session is an agent that writes the task worktree, and its merge commit is then gated and landed by the parent-side merge or by `mergeOnGitHub` after `pushTask`, with no second check.
The focus directive's first question asks whether every path lands only a head the autorun check saw; this path does not.
Fixer passes are covered: `runFixer` frees the lock, and the production lock store always exists, so the loop re-runs `autorunStop`.

### [BLOCKING] The approval binds HEAD while the operator reviews the working copy

**Location:** internal/loomcli/autorunapprove.go#autorunApproveVerb

**Issue:** The halt tells the operator to review each file in the task worktree, and the verb records `TaskHead` from `HeadSHA`.
`AutorunFilesChanged` drops a path that `os.Lstat` cannot find in the working copy.
A worktree where the committed `.envrc` is malicious and the working copy deletes or edits it shows the operator other content, or omits the file from the listed `autorun_files`.
The record then approves HEAD, and Finalize honours it for every listed file at that head.
Finalize's own call is safe, because the merge guard checks the tree clean just before it; the verb makes no such check.

### [MEDIUM] An approval never checks which files it covered

**Location:** internal/landingshed/autorun.go#autorunStop

**Issue:** `Paths` is written by the verb and read by nothing.
The hold test is only `Touched(ChangedPaths(approval.TaskHead, head))` being empty.
No teardown deletes the record, per the new PATTERN-lym-files bullet.
A record left by an earlier task in the same anchor therefore approves any later change whose listed files equal that head's, including a file the earlier approval never listed.
The new bullet's claim that a later task in the same anchor gains nothing holds only once the touched files are bound to the record's `Paths`.

### [MEDIUM] Any untented agent session can approve

**Location:** internal/loomcli/autorunapprove.go#autorunApproveCmd

**Issue:** The board entry asks that the operator approve from a host shell, and states that reviewers and other LLM sessions are not trusted.
The verb refuses only `tenting.Inside()`.
An orch, or any session that reed spawned and runs without confinement, passes.
`pr-continue` reads `agentname.StrandNameEnv` and refuses sessions that are not the operator's (`prcontinue.go:44-56`, `:130`), and calls that check a guardrail rather than a barrier.
The change description names only the case where confinement is switched off, and this verb lacks even that guardrail.

### [LOW] A failed comparison reads as no approval

**Location:** internal/landingshed/autorun.go#autorunStop

**Issue:** When `ChangedPaths(approval.TaskHead, head)` fails, for example on a pruned or invalid approved head, the error goes to `logger.Warn` only.
The halt reason states that the operator has not approved the files, so the stop names the wrong cause.

### [LOW] lymdirs package doc misses the new directory

**Location:** internal/lymdirs/doc.go:20

**Issue:** The package doc names each per-user state directory in turn, such as `ReedIdentityDirName` and `BrokerRunDirName`, and the diff adds `AutorunApprovalDirName` without a line there.

## Rejected

- Scope: every hunk traces to the board entry or its Added-after-Discussion entry, and the absent grants.yaml entries and start guard are settled scope.
- Non-ASCII and quoted path names: `gitrepo.Repo.ChangedPaths` runs `git diff --name-only -z --no-renames`, so paths arrive verbatim and a rename lists both of its paths.
- The verb's range against Finalize's: both read `landingshed.BranchPoint` through the merge record (`darnwiring.go:72-78`), so they compare the same change.
- Unwired seams: `TestLandingDeps_EveryFieldPopulated` walks every `Deps` field, and `AutorunApproval` is not in its unfilled set, so production wiring is pinned. The `intentionallyNil` row matches the sibling landing seams and carries a `Loosened-Check` trailer.
- Whether a tent can write the record: `tentGuards` adds the whole per-user state directory to the guarded paths (`tenterreach.go:82`), so the directory needs no entry of its own.
- Shortened comments: the dropped "stays at Tier 1" was already false, since the test requires tier 0. The other trims drop a cross-reference and a restatement, losing no true fact, and the ratchet entry is lowered, not widened.
- Batch landings: a leader lands each member at its entry's `TaskHead`, which `joinQueue` writes right after that run's `autorunStop`. `followTaskHead` moves only the leader's own entry, after an under-lock merge that F2 covers.
