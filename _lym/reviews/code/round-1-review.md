---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: docs/research/git-call-census.md:158
    summary: "Ranks 9, 10 and 13 keep an answer across reads and call it 'same answers', but each read exists to see a write another process may make; a kept answer goes stale on that write"
    fix: "In docs/research/git-call-census.md, rewrite the production-behaviour cell of rows 9, 10 and 13 (lines 158, 159, 162) and the matching numbered notes. Row 9 (`HasUnpushed`, internal/gitrepo/push.go:498): an in-process cache sees only this process's writes; a commit by another lym process, a hook or the operator leaves a kept false stale, and the push path at internal/gitrepo/push.go:484-490 then skips a needed push. State that, and either narrow the proposal to a cache keyed on the resolved HEAD and upstream SHAs (read in process, as rank 6) or mark the row as changing behaviour. Row 10 (`ls-remote`, internal/gitrepo/remotelisting.go:58): another machine's push changes the remote at any time, so a listing kept until this process's own push can answer stale; keep the batching half as 'same answers' and mark the keeping half as changing behaviour, or drop it and its share of the 258. Row 13 (`headIdentity`, internal/gatecli/green.go:510): `stillOnTree` (internal/gatecli/green.go:690-695) re-reads HEAD's tree precisely to catch a commit made while the gate ran, so a read kept per gate call would record a pass on a changed tree; drop the proposal, or limit it to reads no tree-change check depends on, naming which of the call sites at internal/gatecli/starttree.go:27, detachfront.go:719 and green.go:693 those are, and recount its saving. Update the total on line 20 if a saving changes."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: docs/research/git-call-census.md:151
    summary: "Rank 2 extends commit-first to `CommitEmpty`, where committing first commits a dirty index that `CommitEmpty` must refuse, so 'same commits' is false for it; its 1,024-call count also holds only `StageAndCommit`'s form"
    fix: "In docs/research/git-call-census.md, row 2 (line 151) and note 2 (lines 172-177): drop `CommitEmpty` from the proposal, since `CommitEmpty` (internal/gitrepo/gitrepo.go:274) returns ErrIndexNotEmpty for a dirty index and never commits it, while `git commit --allow-empty` run first would commit the staged changes. Name `StageAndCommit` alone as the source of the 1,024 checks, since that is the only caller of the `diff --cached --quiet --ignore-submodules=none -- <files>` form (internal/gitrepo/gitrepo.go:226); `StageAllAndCommit` runs the form without `--`, which the busiest-calls table does not count. Either keep `StageAllAndCommit` in the proposal with its own count, or leave it out, and say which."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/research/git-call-census.md:104
    summary: "The board entry's Method asks for a cheaper form for each top call, but several rows of the report's own busiest-calls table get neither a proposal nor a stated reason why none exists"
    fix: "In docs/research/git-call-census.md, after the unranked candidates (around line 230), add one line for each busiest-calls row that no proposal covers: `push <path> <ref>` (630), `for-each-ref --format=… <ref>` (596), `merge-base --is-ancestor` (549), `update-ref -m \"update by push\"` (499) and `status --porcelain -z` (489). For each, name a cheaper form from the Method's list (one `for-each-ref` for many reads, plumbing for porcelain, a call that can be dropped, an in-process read), or state why none applies. Line 121's general remark on fewer pushes does not name a form for the `push` row."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/clihelp/exec.go:205
    summary: "The research task changes production code (`clihelp.Execute` and `ExecuteIn` nil args), which the board entry, a report under docs/research, does not ask for"
    fix: "Leave the change in place and defer this finding to the run's parent, who rules either way. Keep: the fix is correct, touches no production caller (they all pass explicit lists), and the report's Method names commit 528fa1c38 as part of how the census was taken, so reverting it makes the report's method unrepeatable. Revert: drop 528fa1c38 and change the report's Method to a way of taking the census that passes no flag to the test binary, such as the GIT_TRACE environment the board entry names."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: docs/research/git-call-census.md:164
    summary: "Rank 1's single `git fetch --prune origin` fetches only origin, while the first of today's two fetches, a bare `git fetch`, fetches the remote the current branch tracks, so 'same refs fetched' rests on that remote being origin"
    fix: "In docs/research/git-call-census.md, note 1 (lines 164-171), add the second condition the single fetch needs: the checked-out branch tracks origin, or HEAD is detached, since a bare `git fetch` (internal/gitrepo/pull.go:68) fetches the remote set in `branch.<name>.remote` and the prune check reads only origin's refspecs (pull.go:72). Say the two-fetch form stays where that does not hold."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: docs/research/git-call-census.md:161
    summary: "Ranks 8 and 12 count some of the same `rev-list <a>..<b>` calls; in 109 of rank 12's 201 reverse pairs the second call repeats an earlier call over the same SHAs, which rank 8 already counts"
    fix: "In docs/research/git-call-census.md, below the proposals table (line 162), state that ranks 8 and 12 overlap. Taken together they save about 376 calls, not 485: 109 of rank 12's 201 non-equal reverse pairs have a second call that repeats an earlier call over the same two SHAs in the same repository. That figure comes from .scratch/procs.tsv, counting root `rev-list <sha>..<sha>` calls per package and repository in order. Lower the total on line 20 to match (about 6,550), or say it counts the overlap. Ranks 4 and 8 do not overlap, since rank 8's 284 excludes calls with equal ends."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/clihelp/exec_test.go:28
    summary: "No test pins that `Execute` and `ExecuteIn` given nil args run the command with no arguments instead of the test binary's own flags"
    fix: "Only if F4 keeps the change: in internal/clihelp/exec_test.go, add a nil-args row to an existing `Execute` test and to an `ExecuteIn` test, rather than new top-level tests. The leaf command records the args it receives; assert exit 0 and an empty list. Unverified: whether such a row fails without the fix under the flags the gate passes to the test binary, which depends on how cobra treats those `-test.*` flags. If it does not fail, run the row with a flag the command does not know, so that the row fails without the fix."
  - id: F8
    severity: NIT
    class: consistency
    origin: handler
    location: docs/research/git-call-census.md:184
    summary: "Note 4 counts 1,209 `rev-list <a>..<b>` calls, but the busiest-calls table (line 109) and the census both hold 1,200"
    fix: "In docs/research/git-call-census.md line 184, change 1,209 to 1,200, or name the calls the larger figure adds."
---

The diff adds a census report of git calls with its index entry, and a nil-args fix in `clihelp`.
The totals, fixture/code/children splits and subcommand counts match `.scratch/procs.tsv` exactly.
So do the busiest shapes, the 500 second fetches with their 1,000 children, rank 4's equal-end calls (674 by my count against the report's 675), rank 8's 284 repeats and rank 12's 201 pairs, the 74 `cat-file` and 124 `show` calls, and the 2,300 low end of the range (`internal/gatecli` tier 1, 2,315 in `package_costs`).
The ranked savings add to 6,667, which the report rounds to about 6,600.
The preamble and index entry follow PATTERN-research-preamble.
The clihelp change is correct for nil, empty and non-empty args, and no production caller passes nil.

### [MEDIUM] Kept answers called unchanged where another process can write

**Location:** docs/research/git-call-census.md:158

**Issue:** The census counts a repeat only where no git write fell between, which holds in a `-parallel 1` test run.
In production, the reads in ranks 9, 10 and 13 exist to see writes that another process makes.
`HasUnpushed` decides whether a push runs.
`ls-remote` reads a remote that other machines push to.
`headIdentity` is re-read by `stillOnTree` before a pass is recorded, to catch a commit made during the gate.
Under "same answers", the operator would take three proposals as safe that can skip a push, act on a stale listing, or record a pass on a changed tree.

### [MEDIUM] Commit-first applied to CommitEmpty changes what it commits

**Location:** docs/research/git-call-census.md:151

**Issue:** `CommitEmpty` checks the index first because it must refuse a dirty index with `ErrIndexNotEmpty`.
Running `git commit --allow-empty` first would commit whatever is staged, which cannot be undone from the check that follows.
The 1,024 count also covers only `StageAndCommit`'s pathspec form.

### [MEDIUM] Top calls with no cheaper form named

**Location:** docs/research/git-call-census.md:104

**Issue:** The Method's third bullet asks for a cheaper form for each top call.
`push`, `for-each-ref`, `merge-base --is-ancestor`, the push's `update-ref` and `status --porcelain` sit in the report's busiest table, and the report neither proposes a form for them nor says why it proposes none.

### [MEDIUM] Production code change in a research task

**Location:** internal/clihelp/exec.go:205

**Issue:** The board entry asks for a report under `docs/research/`.
Commit `528fa1c38` changes `clihelp.Execute` and `ExecuteIn`, and no trailer or record entry licenses that.
The writer needed it only because the census flags they chose in place of `GIT_TRACE` are test-binary flags.
The report's method depends on it, so whether to keep it is the parent's call.

### [LOW] Single fetch assumes the tracked remote is origin

**Location:** docs/research/git-call-census.md:164

**Issue:** A bare `git fetch` fetches the current branch's configured remote, while the proposed single fetch fetches origin by name.

### [LOW] Ranks 8 and 12 overlap

**Location:** docs/research/git-call-census.md:161

**Issue:** 109 of rank 12's pairs end in a call that rank 8's cache would already answer, so the two ranks' savings do not add.
The headline total still rounds to about 6,600, but the table invites summing rows that share calls.

### [LOW] No test pins the nil-args behaviour

**Location:** internal/clihelp/exec_test.go:28

**Issue:** The fix repairs a failure that hit every nil-args in-process run under test-binary flags.
No row in `exec_test.go` passes nil, so a regression would show again only under the census flags.

### [NIT] Two counts for one call shape

**Location:** docs/research/git-call-census.md:184

**Issue:** Note 4 counts 1,209 `rev-list <a>..<b>` calls; the busiest-calls table and the census hold 1,200.

## Rejected

- lens:code-affected-set finding 2, the nil-args defect left on the direct `SetArgs(nil)` paths in `internal/loomcli/validateprogress_test.go` and `internal/reedcli/removedetach_test.go`:
  the commit message describes the failure, not how far the fix reaches, and the report names the one remaining path that affects the census.
  Changing those test files would widen a scope that F4 already questions.

## Focus departures

None. On the focus's question about the range, the report states 2,300 to 9,500 where the board entry says 5000.
The figure is grounded in `package_costs` (`internal/gatecli` tier 1, 2,315), so I raised no finding.
