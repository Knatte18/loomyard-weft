---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/08-fabricengine-host-merge-steps.md:76
    summary: "Card 8 routes only loadMergeState through ReadTentFile. The host merge run's other writes to tent-writable records-side files still follow symlinks, against D7's no-follow rule, which names fabric-merge.json itself. saveMergeState calls state.WriteJSON, which reads the old file with os.ReadFile and merges its unknown JSON keys into the new record, and flocks path.lock. deleteMergeState calls os.Remove. runCorrespondenceWrite calls state.UpdateJSON on the corr index in the records git dir. mergeRun.lock goes through ensureWeftLockDir into mutateGitExclude, which rewrites the records repo's info/exclude."
    fix: "In card 8, add Edit targets internal/fabricengine#Fabric.saveMergeState, internal/fabricengine#Fabric.deleteMergeState, internal/fabricengine#mergeRun.lock and internal/fabricengine#runCorrespondenceWrite. State in the Intent that in host mode each one opens its file from a directory the host resolved, with O_NOFOLLOW, and refuses anything but a regular file. The merge record is written with card 7's WriteTentFile and keeps no keys from a file it did not open that way. The record is deleted by a new no-follow remove primitive in destroy.go, which needs its own destructiveGuardRecordingExecutors row in card 7. The weft write lock and the corr index use the same no-follow open. Host mode skips the info/exclude seeding, or does it through WriteTentFile. Add a card 8 test row: with fabric-merge.json replaced by a symlink to a file outside the worktree, a host merge-in refuses and the target file is unchanged. Unverified: whether gofrs/flock can open a lock file with O_NOFOLLOW. If it cannot, the card names a lock opened from a no-follow descriptor."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/12-webster-reset-host-run.md:71
    summary: "Card 12's host reset makes the two D7 changes only for state.json and the batch report. PlanReset and the steps after the reset still run unconfined git children that read the worktree and index. dirtyTrackedPaths runs git diff --name-only HEAD through gitexec.Run. refuseMidMerge, HeadSHA, IsAncestor, SHAExists and TrackedRel go through geom.git() on WorktreeRoot. PlanReset also opens tent-writable files without no-follow: the run.lock probe under ScratchDir, the run plan files RunEvidenceBases reads, and the transcripts loadRunWrites reads. D7 requires the confinement for every such child and the no-follow open for every such file."
    fix: "In card 12, add the Edit target internal/websterengine#dirtyTrackedPaths and state in the Intent that the host run sets Geometry.Git to a Git whose worktree reads run through HostGit's confined handle. dirtyTrackedPaths takes that Git rather than calling gitexec.Run. List each file PlanReset and the later steps open: the run.lock probe, the run plan and evidence files, the transcripts, and the state lease locks. For each, either read it with fabricengine.ReadTentFile when NoFollow is set, or record why it is exempt. Add a test row: with a transcript or plan file replaced by a symlink, the host reset refuses or ignores it, and the symlink's target is never read."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/12-webster-reset-host-run.md:75
    summary: "Card 12 lets the steps after the reset run as today, including the records sync and push. pushResetRecords calls pairteardown.PushRun, which calls fabricengine.PushPairAnchored. That function pushes the worktree's code side too, taking its branch from HEAD (pushanchored.go:231-305). A tent that switches HEAD to another task's branch after the reset has the host push that branch. D10 says no gated run moves another branch, and never one taken from HEAD."
    fix: "In card 12, add the Edit target internal/webstercli#websterCLI.pushResetRecords and state that with hostReset set it pushes the records side alone. D10's leased push has already moved the own branch on origin. Add a test row to TestResetForTent_MovesOnlyTheOwnBranch: HEAD is switched to another branch with an unpushed commit after the plan, and that branch's origin ref stays unchanged. Unverified: whether PairPush or RunPush already has a records-only option. The code read shows the code side skipped only for the prime, so the card may need a new option, named in its Intent."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/07-fabricengine-host-git-verbs.md:161
    summary: "Card 7's new kit internal/testkit/tenterkit breaks PATTERN-test-isolation's kit import rule, so TestEnforcement_TestkitInvariant fails once the card lands. Install imports lymbin, which kitDeniedImports bans, and Approve starts a tenter process, which needs os/exec. Only lymbin, tmuxkit and llmkit may import os/exec. Cards 8, 12 and 17 build on this kit."
    fix: "In card 7, replace the Create targets plan:internal/testkit/tenterkit#Install and #Approve with plan:internal/testkit/lymbin#InstallTenter (func InstallTenter(t *testing.T) string) and plan:internal/testkit/lymbin#ApproveTenter (func ApproveTenter(t *testing.T, tenter, configDir string)). Move the Test support paragraph to lymbin, which may import os/exec. In cards 8 and 12, change the Uses entries to plan:internal/testkit/lymbin#InstallTenter and #ApproveTenter, and in card 17 to #ApproveTenter. Validated with validate-plan --overlay. Unverified: whether lymbin may import ptykit. The deny list read names no ptykit ban."
  - id: F5
    severity: BLOCKING
    class: decision
    origin: lens:repo-invariants
    location: _lym/plan/02-gitexec-wrapped-run.md:27
    summary: "Card 2's RunWrapped deliberately runs no lym tenter freeze. PATTERN-gitrepo-client-boundary, a (test) entry that is not among the declared changes, says every git child that takes lym's hooks runs under lym tenter freeze. That applies outside a tent while a git_check start is registered. gitexec doc.go:107 says the same. The decision record's rationale only covers the host-git policy's own lack of a git_check section. The freeze is keyed on any registered agent start, so the constraint wins over the plan here."
    fix: "Two choices for the parent. (a) Declare a PATTERN-gitrepo-client-boundary change that names the wrapped host-git run as a child exempt from the freeze, with its reason. Card 2 then moves internal/gitexec/doc.go from Extends to Edit and adds pattern/PATTERN-gitrepo-client-boundary.md and PATTERN.md under Edit. (b) Keep the entry. Card 2 then runs the wrapped child under the freeze verb, as every other local git child runs, and states how the freeze wraps a tenter run. The doc.go move from Extends to Edit was validated with validate-plan --overlay."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:affected-set
    location: _lym/plan/10-strandbroker-host-kinds.md:52
    summary: "Card 10 carries Step, Paths and Batch to the runner, but a gated start still joins a live run by kind and target alone. liveRunToJoin compares only a loom-step's attempt and a loom-arbiter's envelope, and brokeredRuns copies only Kind, Worktree, Attempt, Starter and Envelope into BrokeredRun. A merge-stage, continue or abort sent while another fabric-merge run is live joins that run and prints its result as its own without running. A webster-reset of one batch joins another batch's run."
    fix: "In card 10, add the Edit targets internal/strandbroker#callerScope.liveRunToJoin, internal/strandbroker#Handler.brokeredRuns and internal/strandbroker#BrokeredRun. BrokeredRun gains Step, Paths and Batch, brokeredRuns copies them from the request, and liveRunToJoin joins a fabric-merge only on an equal step and paths, and a webster-reset only on an equal batch. Add a TestDecide row: a live fabric-merge run of merge-in is not joined by a continue start. Validated with validate-plan --overlay."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/08-fabricengine-host-merge-steps.md:74
    summary: "Card 8 sends readRecorded to hostConcludeAnswer, which answers only the head, merge-head and head-parents asks. JudgeRecordedMergeGone also asks MergeAskMergeHeads, MergeAskSourceInHead and MergeAskTrackedDirty. After a tented reset --hard during a conflicted merge, the guard behind the record's no-commit criterion is reached only through an unknown-read error, not through its own judgement."
    fix: "In card 8's Reads in host mode, name a host answer for every ask JudgeRecordedMergeGone and ConcludeMayHaveLanded make. MergeAskMergeHeads comes from the MERGE_HEAD file read with ReadTentFile. MergeAskHead is the own ref's tip, re-read by name. MergeAskSourceInHead uses IsAncestor on the store handle. MergeAskTrackedDirty reads status through the confined handle. Card 8's reset --hard test row then asserts the continue refuses with the recorded-merge-gone reason."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/08-fabricengine-host-merge-steps.md:72
    summary: "Card 8 has readStarts, readUpToDate and readHeads read the code head as own.Tip, which is the OwnBranch struct read when the entry opens. readHeads runs in finishAnswer after a fast-forward or a conclude has moved the own ref. If it reads own.Tip, CorrespondenceWrite records the pre-merge tip against the new records head. The card's wording, own.Tip read by the own ref's name, does not say which."
    fix: "In card 8, state that readStarts takes own.Tip, while readHeads and the conclude re-read after an action read the own branch's ref anew by its full name, with RefSHA on the store handle. Add an assertion to TestHostMerge_StepsActOnTheOwnBranchOnly: after a fast-forward and after a concluded merge, the correspondence index maps the new own tip."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/14-fabriccli-in-tent-code-store.md:50
    summary: "Card 14 prints a merged field naming the parent branch from the host's answer, but no card produces it. Card 8's HostMergeIn returns fabriclayout.MergeResult, which has no such field, and card 13's answer lists only conflicts, committed, already_up_to_date and staged."
    fix: "Make cards 8, 13 and 14 agree. Either drop the merged sentence from card 14 and have the help text name the parent branch a tented merge-in merges, or have card 8's HostMergeIn also return the parent branch name and card 13's runBrokeredFabricMerge answer it as merged. The first changes one card and no signature."
  - id: F10
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/plan/00-overview.md:38
    summary: "Two Shared Decisions depart from the decision record, and the record has no Added after Discussion entry for either. (1) The floor: D7 has the host re-read D6's floor and origin's tip and refuse a target lacking either. The overview cites a parent ruling that ResetMoving takes the floor from its caller and that webster-reset passes none. As a result no production caller in this part reaches the floor branches of ResetFloorRefusal (from lens guard-reach). (2) The log line: D7 says the daemon logs one line per operation served. The overview moves that line into the host runner (card 13)."
    fix: "Ask the parent to record both rulings as Added after Discussion entries: the floor that ResetMoving takes from its caller, with webster-reset passing none, and the per-operation log line written by lym loom broker-run instead of the daemon. Each entry names its reason, so cards 6, 7, 12 and 13 rest on the answer key. Otherwise card 13 makes the daemon log the line and cards 7 and 12 apply D7's floor and origin read to webster-reset."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/11-tent-code-store-env.md:24
    summary: "Card 11 puts CodeStoreEnv, WorktreeEnv and InCodeStore in internal/tenting/hostgit.go, which card 5 creates. Card 11 has no After entry for card 5, so the two can be scheduled together and both create the file."
    fix: "Add an After section to card 11 that lists 5-tenting-host-git-policy. Validated with validate-plan --overlay."
  - id: F12
    severity: LOW
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/10-strandbroker-host-kinds.md:32
    summary: "Cards 7 and 10 both rewrite an entry line of PATTERN.md, and neither lists the other under After, so they can be scheduled together on the same file."
    fix: "Add 7-fabricengine-host-git-verbs to card 10's After list. Validated with validate-plan --overlay."
  - id: F13
    severity: LOW
    class: scope
    origin: lens:affected-set
    location: _lym/plan/14-fabriccli-in-tent-code-store.md:7
    summary: "Card 14 makes a tented darn writer's bench-pair lym fabric add refuse. contracts/orchrole/role-benches.md:6-7 still says a bench's worktree is made with lym fabric add from the task's worktree and that the task's agent runs the bench there, and no card lists that doc."
    fix: "Add contracts/orchrole/role-benches.md under card 14's Edit targets. State in the Intent that inside a tent the bench pair's add and remove refuse, and the operator runs them from a host shell. Validated with validate-plan --overlay."
  - id: F14
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/03-gitrepo-own-branch-plumbing.md:58
    summary: "StageIntoIndex runs add -A -- <pathspecs> and IndexGitlinks runs ls-files with no literal pathspecs. A conflicted path whose name holds glob or magic characters, such as app/[id]/page.tsx, then stages every path it matches. The package's existing index-copy helpers set GIT_LITERAL_PATHSPECS (indexbuild.go:13), but the host-git policy's env.keep would strip that variable."
    fix: "In card 3, have StageIntoIndex and IndexGitlinks pass --literal-pathspecs on git's command line, which needs no environment key. Add a TestOwnBranchPlumbing row: staging a path whose name holds a bracket stages that path alone."
  - id: F15
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/05-tenting-host-git-policy.md:45
    summary: "ForHostGit's refusal of an empty tenter path cannot be reached in production. runBrokered already returns a failed run when tenting.Look() is empty, before either new kind dispatches, so only card 5's direct test row reaches it."
    fix: "In card 5, either drop the empty-path refusal and its test row, leaving the runner's check as the one refusal, or state that it is a fail-loud wiring guard with no way-forward text and no test row."
  - id: F16
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/08-fabricengine-host-merge-steps.md:88
    summary: "Card 8's host runMergeConclude calls HostGit.Commit with the action's Message, which concludeAnswer leaves empty for a merge-in or for a continue told no message. In-process, git's prepared MERGE_MSG fills that in. commit-tree takes no prepared message, and card 8 does not say where the host takes the message from."
    fix: "In card 8, state the conclude message source: the action's Message, else the record's Message, else MERGE_MSG read with ReadTentFile from the admin dir, else a fixed message naming the parent branch. Assert the clean non-fast-forward merge-in row's commit message."
  - id: F17
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/14-fabriccli-in-tent-code-store.md:38
    summary: "Card 14 admits the reader verbs and commit inside the code store as write-free, but its Intent names no search behind that claim. D10's rule rests on a search from gitrepo's write methods to the verbs that reach them. The refusal side is default-deny, so the open question is only whether each admitted verb is write-free."
    fix: "In card 14's Intent, name the search: from gitrepo's methods that write a common dir's objects, refs or logs, the callers reached from list, pairs, status, diff, shortname, prune and cleanup without --apply (including cleanup's --remote dry run), and commit. Give the result, and move any admitted verb the search finds writing to the refused list."
---

### [BLOCKING] Host merge run writes records-side files through symlinks

**Location:** `_lym/plan/08-fabricengine-host-merge-steps.md:76`

**Issue:**
D7 requires every tent-writable path a gated run reads or writes outside the confinement to be opened without following a symlink, and names `fabric-merge.json` itself.
Card 8 changes only the read of that file.
The runners the host merge flow still reaches on the records side follow links:
- `runMergeRecordWrite` calls `saveMergeState`, which goes through `state.WriteJSON`. It `os.ReadFile`s the replaced file and keeps its unknown JSON keys (`internal/state/state.go:30-95`), and creates `path.lock` through flock.
- `runMergeRecordDelete` calls `deleteMergeState`, which uses `os.Remove` (`internal/fabricengine/mergestate.go:78-87`).
- `runCorrespondenceWrite` calls `RecordCorrespondence`, which goes through `state.UpdateJSON` on the corr index in the records git dir (`internal/fabricengine/index.go:60-76`, `corrindex.go:43-62`).
- `mergeRun.lock` goes through `ensureWeftLockDir` and `seedWeftArtifactExcludes`, which rewrites the records repo's exclude file (`internal/fabricengine/recordsgit.go:34-79`).

The agent policy grants the tent `[read, write]` on `${records}`, so it can plant a link at each of these paths.

### [BLOCKING] Host webster reset runs unconfined git children and follows tent-written files

**Location:** `_lym/plan/12-webster-reset-host-run.md:71`

**Issue:**
`PlanReset` runs on the host and reaches several git children and files:
- `dirtyTrackedPaths` calls `gitexec.Run` with `diff --name-only -z HEAD` in the worktree (`internal/websterengine/gitwrap.go:557-570`).
- `refuseMidMerge`, `HeadSHA`, `IsAncestor`, `SHAExists` and `runplan.TrackedRel` go through `geom.git()` on `WorktreeRoot` (`internal/websterengine/reset.go:135-260`).
- It also opens `run.lock` under `ScratchDir` (`runlevel.go:57`), the run plan's evidence files, and the transcripts `ownTrackedPaths` loads.

These are host git children that read the worktree and its index, and tent-writable files read outside the confinement.
D7 confines the former and requires no-follow opens for the latter.
Card 12 covers only `state.json` and the report.

### [BLOCKING] The reset's records push pushes whatever branch HEAD names

**Location:** `_lym/plan/12-webster-reset-host-run.md:75`

**Issue:**
After the reset, `pushResetRecords` runs `pairteardown.PushRun`, which calls `fabricengine.PushPairAnchored` (`internal/pairteardown/handover.go:104-129`).
For a non-prime pair, `PushPairAnchored` adds the code side and reads its head from the worktree's HEAD (`internal/fabricengine/pushanchored.go:231-305`).
The host check of HEAD runs only before planning, so the tent can move HEAD afterwards and have the host push another task's branch.
D10 bounds the gated runs to the own branch.

### [BLOCKING] tenterkit breaks the testkit import invariant

**Location:** `_lym/plan/07-fabricengine-host-git-verbs.md:161`

**Issue:**
`kitDeniedImports` bans `lymbin` and `os/exec` in every kit except `lymbin`, `tmuxkit` and `llmkit` (`internal/testkit/enforcement_test.go:22-63`).
Card 7's kit builds with `lymbin.Build` and starts `tenter`, so `TestEnforcement_TestkitInvariant` fails once card 7 lands.

### [BLOCKING] RunWrapped skips the tenter freeze the gitrepo-client entry requires

**Location:** `_lym/plan/02-gitexec-wrapped-run.md:27`

**Issue:**
`pattern/PATTERN-gitrepo-client-boundary.md:68` requires a freeze for every child that takes lym's hooks and overrides. That applies outside a tent while any `git_check` start is registered.
`internal/gitexec/doc.go`'s Tented starts section says the same.
The wrapped host child takes the hooks and overrides, so it falls under the rule.
The record's rationale concerns the host-git policy's own lack of a `git_check` section, not an agent start's registration.
No PATTERN change declares the exemption, so the parent must decide.

### [MEDIUM] A gated start joins a live run of another step or batch

**Location:** `_lym/plan/10-strandbroker-host-kinds.md:52`

**Issue:**
`liveRunToJoin` (`internal/strandbroker/decidestart.go`) matches on kind and target, plus attempt or envelope for the loom kinds.
`brokeredRuns` (`handlerfacts.go:144-168`) records no step, paths or batch.
A second `fabric-merge` or `webster-reset` start for the worktree therefore joins whatever such run is live, and returns that run's result as its own.

### [MEDIUM] Host answers are missing for the recorded-merge-gone asks

**Location:** `_lym/plan/08-fabricengine-host-merge-steps.md:74`

**Issue:**
`readRecordedMergeAnswer` answers `MergeAskMergeHeads`, `MergeAskHead`, `MergeAskSourceInHead` and `MergeAskTrackedDirty` (`internal/fabricengine/mergeguards.go:192-223`).
Card 8's `hostConcludeAnswer` covers only the head, merge-head and head-parents asks, so the continue guard behind the record's reset-hard criterion has no specified reads.

### [MEDIUM] readHeads after a move may record the stale own tip

**Location:** `_lym/plan/08-fabricengine-host-merge-steps.md:72`

**Issue:**
`finishAnswer` reads `FieldMergeHeads` after the fast-forward or the conclude, and writes the correspondence from it (`internal/fabriccore/mergeflow.go:334-346`).
`own.Tip` is the tip read when the entry opened.
The card does not say whether the head is re-read after the ref moves.

### [MEDIUM] The merged field has no producer

**Location:** `_lym/plan/14-fabriccli-in-tent-code-store.md:50`

**Issue:**
`fabriclayout.MergeResult` holds only `already_up_to_date`, `conflicts` and `committed` (`internal/fabriclayout/verbresults.go:212-217`).
Card 13's answer adds `staged`.
Nothing yields the `merged` field card 14 prints.

### [MEDIUM] Shared Decisions rest on rulings the record does not carry

**Location:** `_lym/plan/00-overview.md:38`

**Issue:**
The record's only Added after Discussion entry concerns `PATTERN-strand-broker`.
Two Shared Decisions depart from D7 with no such entry:
- the floor taken from the caller, with webster-reset passing none;
- the per-operation log line moved from the daemon to `lym loom broker-run`.

The floor branches of `ResetFloorRefusal` then have no production caller in this part, as lens guard-reach found.

### [MEDIUM] Card 11 adds to a file card 5 creates without waiting on it

**Location:** `_lym/plan/11-tent-code-store-env.md:24`

**Issue:**
Both cards place code in `internal/tenting/hostgit.go`.
Only card 5 creates the file, and card 11 has no After list.

### [LOW] Cards 7 and 10 both edit PATTERN.md unordered

**Location:** `_lym/plan/10-strandbroker-host-kinds.md:32`

**Issue:**
Each card rewrites a different entry line of `PATTERN.md`, and neither waits on the other.

### [LOW] role-benches.md still prescribes a tented bench add

**Location:** `_lym/plan/14-fabriccli-in-tent-code-store.md:7`

**Issue:**
`contracts/orchrole/role-benches.md:6-7` tells the task's agent to make the bench with `lym fabric add`, which card 14 refuses inside a tent.

### [LOW] The stage treats conflicted paths as pathspec patterns

**Location:** `_lym/plan/03-gitrepo-own-branch-plumbing.md:58`

**Issue:**
`StageIntoIndex` and `IndexGitlinks` pass the paths as pathspecs without literal matching, unlike `indexFileEnv` (`internal/gitrepo/indexbuild.go:11-13`).
The policy's `env.keep` would also drop `GIT_LITERAL_PATHSPECS`.

### [LOW] ForHostGit's empty-tenter refusal is unreachable in production

**Location:** `_lym/plan/05-tenting-host-git-policy.md:45`

**Issue:**
`runBrokered` refuses on `tenting.Look() == ""` before dispatching any kind (`internal/loomcli/brokerrun.go:103-106`).

### [LOW] The host conclude's commit message source is unstated

**Location:** `_lym/plan/08-fabricengine-host-merge-steps.md:88`

**Issue:**
`concludeAnswer` passes an empty message for a merge-in, so git's prepared message fills it in (`internal/fabriccore/mergeflow.go:309-331`).
`commit-tree` needs the message explicitly, and the card does not name its source.

### [LOW] Card 14 names no search behind its admitted verbs

**Location:** `_lym/plan/14-fabriccli-in-tent-code-store.md:38`

**Issue:**
The card asserts that the reader verbs and `commit` write no code store, but names no trace from `gitrepo`'s write methods, which is the search D10's rule rests on.

## Rejected

- Lens guard-reach finding 3, the live-run join: merged into F6 as a duplicate of lens affected-set finding 1.
- Lens guard-reach finding 5, the floor branches unreached in production: merged into F10, which records the floor ruling as a decision for the parent.
- Lens repo-invariants finding 4, cards 7 and 10 on `PATTERN.md`: kept as F12, lowered to LOW. The two cards edit different lines, so a merge of the two takes both edits. Cards 5 and 11 would both create the same file, which is why F11 stays MEDIUM.

## Focus departures

- "Cards 5 and 7, the shipped host-git policy and tenterkit: … does each claim about tenter hold at the version go.mod requires?"
  I confirmed that `tenter.ParsePolicy`, `CheckEnv` and `CheckNetwork` exist at the pinned version.
  I did not trace whether each confined git command (`merge-tree`, `read-tree -u`, `add`, `update-index`, filters, hooks directory) runs under exactly the policy's grants, because that needs a tenter run.
  Card 7's tier1 test is the check that settles it.
