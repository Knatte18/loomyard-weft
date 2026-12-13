---
verdict: BLOCKING
findings:
  - id: F18
    carries: F1
    severity: BLOCKING
    class: scope
    location: _lym/plan/08-fabricengine-host-merge-steps.md:92
    summary: "The sites F1 named are closed, but one host-merge write to a tent-writable records file still follows links. The merge flow's guard read runs resolveMergeSources (internal/fabricengine/mergeguards.go:30), whose records fetch (line 43) runs unconfined in the records worktree and writes FETCH_HEAD into the records git dir, which the agent policy grants read and write. A FETCH_HEAD the tent made a symlink has the host truncate and write its target. Card 8 changes only the HEAD attachment and the source commit of readGuards and never says the fetch is gone."
    fix: "In card 8's `readGuards` in host mode sentence, state that host mode does not call `resolveMergeSources`: it sets `CodeSource` from the parent branch's tip, leaves `RecordsSource` empty (that function's comment says the records SHA may be empty) and runs no fetch in either worktree. Name the parent ref that tip is read from, and use the same one for `HostMergeRecordRefusal`'s `ParentTip`. If the parent must be fetched for freshness, run it on the HostGit store handle, whose git dir is the common dir, never in the records or task worktree. Add to the card's symlink row: with the records git dir's `FETCH_HEAD` a symlink to a file outside the worktree, a host merge-in leaves that file unchanged. git writing FETCH_HEAD through a link is from git's source, not run here."
  - id: F19
    carries: F2
    severity: BLOCKING
    class: scope
    location: _lym/plan/12-webster-reset-host-run.md:109
    summary: "The host reset still reaches tent-writable files outside the confinement without the no-follow rule. (1) RemoteOnlyCommitsOf takes over the FetchWithArgs fetch that RemoteOnlyCommits runs in the task worktree (internal/fabricengine/remoteonly.go), which writes FETCH_HEAD into the tent-writable admin dir. (2) Card 12 says every NewWrappedGit method starts git through the wrap with gitrepo.NewConfined, but HeadSHA and SHAExists use gitrepo.CurrentSHA and SHAExists, which are in-process go-git reads (internal/gitrepo/gitrepo.go:146 and :326) that no wrap reaches. The records commit's readWarpHead reads HEAD the same way through its own reader handle (internal/fabricengine/commit.go:269), so UseHostRecords does not confine it. (3) The records push, stated as a bound at line 137, and the records commit's reflog append follow links in the records worktree and its git dir, with no added entry excepting them from D7."
    fix: "(1) In card 12, have `RemoteOnlyCommitsOf` pass `--no-write-fetch-head` among `FetchWithArgs`' arguments, and add a row: with the admin dir's `FETCH_HEAD` a symlink to a file outside the worktree, the reset leaves that file unchanged. (2) In card 12, state that `NewWrappedGit` answers `HeadSHA`, `SHAExists` and every other method that `gitrepo` reads through go-git by running git through `gitexec.RunWrapped`. In card 8, add the Edit target `internal/fabricengine#commitRead.readWarpHead`, which in host mode reads the own branch's ref with `RefSHA` on the HostGit store handle (the added target passes validate-plan --overlay). (3) Two choices for the records push and records commit: have the cards open every file those two touch in the records worktree and its git dir without following a link, or accept that they follow links, which departs from D7 and needs the parent's recorded exception."
  - id: F20
    severity: BLOCKING
    class: scope
    location: _lym/plan/12-webster-reset-host-run.md:130
    summary: "The records-only push takes its branch from the records worktree's HEAD, which the tent writes: pushClassified reads repo.CurrentBranch() (internal/fabricengine/pushclassified.go:254) and pushCheckout sends that branch. A tent that points the records HEAD at another task's records branch, or at the board branch, has the host push it to origin. D10 says no gated run moves another branch and neither gated kind takes a branch from HEAD, and the declared PATTERN-tent-exits allows only the caller's webster-reset push."
    fix: "In card 12's records push paragraph, have `ResetForTent` tell the push the pair's records branch, `fabriclayout.RecordsBranchName(own.Name)`, through the `PairPush` and `RunPush` change the card already makes. In `RecordsOnly` mode the push sends that branch by name, and reports `push_error` with nothing pushed when the records HEAD names any other. The check alone is not enough, since `pushClassified` reads HEAD again. Add a row: with the records HEAD switched to another records branch through `hostResetMovedHook`, that branch's origin ref is unchanged. Unverified: whether `PushRebaseFree`, the form `pushCheckout` takes with no ceiling, can name a branch; the ceiling form `PushCommit` does."
  - id: F21
    severity: BLOCKING
    class: design
    location: _lym/plan/12-webster-reset-host-run.md:120
    summary: "PATTERN-fabric-core puts a fabric verb's rules only in fabriccore, tested at tier0. Card 12 has HostResetOwnBranch refuse a non-ancestor target and origin-only commits, and HostHeadOnOwn refuse a foreign HEAD, inside fabricengine, with no fabriccore rule on card 6 or 12 and only tier1 rows. The in-process form of the origin check is already a core rule, fabriccore.DecideRemoteReset. Card 7's gitlink refusal in HostGit.Stage is placed the same way."
    fix: "In card 6, add the Create targets `plan:internal/fabriccore#HostResetFacts` -> `type HostResetFacts struct` and `plan:internal/fabriccore#HostResetRefusal` -> `func HostResetRefusal(facts HostResetFacts) string`, covering the HEAD-on-own-branch, ancestor and origin-only refusals, with their rows in `TestHostRunRules`. Card 6 also states where the stage's gitlink refusal is decided, as a core rule over the listed gitlinks. In card 12, list `plan:internal/fabriccore#HostResetRefusal` under Uses and state that `HostResetOwnBranch` and `HostHeadOnOwn` only read facts and return the rule's refusal; card 7's `Stage` does the same for gitlinks. The added targets on cards 6 and 12 pass validate-plan --overlay."
  - id: F22
    severity: BLOCKING
    class: consistency
    location: _lym/plan/05-tenting-host-git-policy.md:55
    summary: "TestForHostGit is planned at tier0 over a linked worktree made with gitkit. PATTERN-test-speed bars every gitkit spawn from a file of tier0 tests, and cmd/lym/tierpurity_test.go enforces it, so the card cannot land as written."
    fix: "In card 5, have the test write the linked-worktree layout by hand, with no git process: the worktree's `.git` file with its gitdir line, and the admin dir with `commondir` and `HEAD`, which `dotgit.Read` reads as files. Say the same for the linked worktree and sandbox repository of card 11's tier0 `TestInCodeStore`, whose card names no builder."
  - id: F23
    severity: BLOCKING
    class: scope
    location: _lym/plan/17-tented-merge-task-e2e.md:31
    summary: "The end-to-end test never reaches the broker. Its tented calls go through brokerHub.startTented, which prefixes env with LYM_TENTED, TMUX_TMPDIR, HOME and XDG_STATE_HOME alone (internal/creelcli/smoke_broker_test.go:364) and runs no tentConfinement, so LYM_CODE_STORE is unset. Cards 12 and 14 key on InCodeStore, so lym fabric merge-in, merge-stage, merge --continue, merge --abort and lym webster reset all run in-process. The ref assertions then pass without a fabric-merge or webster-reset run, and D10's tier2 criterion is not held."
    fix: "In card 17, have every tented call pass `tenting.CodeStoreEnv` set to the pair's code common dir and `tenting.WorktreeEnv` set to its worktree, as an `env` prefix in the argv given to `startTented`. Have each subtest that expects a gated run also assert that a broker run of the kind was recorded, read with `strandbroker.ReadRunRequest` over `strandbroker.RunDir`, so an in-process fallback fails the test."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-12-13): Wrapped host-git runs stay under the freeze'; card 2 runs the wrapper under the freeze verb."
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
    answer: "Settled by the added entries 'Added after Discussion (parent, 2026-12-13): ResetMoving takes its floor from the caller' and 'Added after Discussion (parent, 2026-12-13): The host runner logs each operation'."
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
---

### [BLOCKING] Records fetch writes FETCH_HEAD through a tent-planted link

**Location:** `_lym/plan/08-fabricengine-host-merge-steps.md:92`

**Issue:** F1's named sites are now opened without following links.
The records fetch of the merge guard read is one more write to the tent-writable records git dir.
D10 lets the records side run as today because that grants the tent nothing;
a file truncated and written outside the tent is a grant.

### [BLOCKING] The host reset still follows links outside the confinement

**Location:** `_lym/plan/12-webster-reset-host-run.md:109`

**Issue:** The code fetch writes FETCH_HEAD into the admin dir, the go-git reads of HEAD bypass the wrap,
and the records push and commit follow links.
The claims that every wrapped `Git` method and the commit's probes run confined are disproved by `internal/gitrepo/gitrepo.go`
and `internal/fabricengine/commit.go`.

### [BLOCKING] The records push sends whatever branch the records HEAD names

**Location:** `_lym/plan/12-webster-reset-host-run.md:130`

**Issue:** The fix for F3 closed the code side only.
The records side still takes its branch from a HEAD the tent writes.

### [BLOCKING] Host reset refusals are decided outside fabriccore

**Location:** `_lym/plan/12-webster-reset-host-run.md:120`

**Issue:** This breaks `PATTERN-fabric-core`.
The plan puts the merge, own-branch and floor rules in `fabriccore` (card 6) and leaves the reset's own refusals in the engine.

### [BLOCKING] A tier0 test is planned over a gitkit worktree

**Location:** `_lym/plan/05-tenting-host-git-policy.md:55`

**Issue:** This breaks `PATTERN-test-speed`'s rule that `tier0` tests spawn nothing.
The fix round edited this test's row list.

### [BLOCKING] The end-to-end test runs every verb in-process

**Location:** `_lym/plan/17-tented-merge-task-e2e.md:31`

**Issue:** The rig's tented shell sets no code-store variable, so no verb takes the brokered branch
and the test passes without one.
The line sits in the setup paragraph the fix round edited.

## Rejected

- Not raised, below this incremental round's bar: card 10's new `PATTERN.md` line for `PATTERN-strand-broker` is the declared
  text verbatim, and it drops the entry's trigger and its tmux-socket rule, which no decision asks for.
- Not raised, below the bar: cards 3 and 8 run `read-tree -m -u` with no index refresh, so a file rewritten with the same
  content can refuse a merge that `git merge` accepts (from git's behaviour, not run here).
- Not raised, below the bar: card 7's `ApproveTenter` names no skip for an unwritable tenter approval store, which a tier1
  gate run inside a tent would meet; `brokerHub.approveTenter` has that skip.
- Not raised, below the bar: card 13's failed `continue` result carries the error text alone, so the `unresolved` path list
  the in-process verb prints is lost in a tent.
- Not raised, below the bar: card 7's `<stage dir>.lock` files are never removed from `lym-host`.
- Not a defect: card 2's freeze-around-the-wrapper satisfies `PATTERN-gitrepo-client-boundary`.
- Not a defect: card 10's join conditions cover another step, other paths and another batch.
- Not a defect: `lymbin`, with `ptykit`, passes `kitDeniedImports`, and cards 7, 8, 12 and 17 name the same refs.
- Not a defect: the cards that write one file are ordered by `After` or by a `Uses` edge.
