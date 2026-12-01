---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:33
    summary: "The round-1 fix set D1's engine target at 17,500 lines, but the record's own estimates cut the engine only to 18,084 to 20,084 lines, which puts fabric at about 39,785 to 42,285 lines. The Open risk hands the missing 0.6k to 2.6k lines to the plan with no source named, and it says a short landing fails the criterion. The entry asked for reachable targets sized before the run, and neither line target is shown reachable."
    fix: "Raise to the run's parent for a decision. The bar is the engine's production lines, 34,584 at 0e4f21e36, against the target of at most 17,500 (decision-record.md:33 and the D1 criterion at :275). Fabric's lines are 54,685 at 0e4f21e36, against the target of below 40,000 (:32 and :275); the entry's own figure is 40,442. The verified candidates do not reach the bar. 7,714 engine comment lines (counted at 0e4f21e36), of which the Notes (:303) expect about 4.5k to go. 2,603 blank lines. internal/fabricengine/doc.go at 757 lines. The record's estimates for runners, reads, dead helpers and D5's rules (:303), unverified per file. The Open risk (:265-268) puts the cut at 14.5k to 16.5k, so the engine lands at 18,084 to 20,084 lines. Fabric is that plus 20,101 other fabric lines, about 0.6k of core growth and 1k to 1.5k of client growth (:304-309), so 39,785 to 42,285 lines. Choice (a): accept the reachable figures. Set the engine target to at most 20,100 and the fabric target to at most 42,300 in D1's table (:32-33) and the D1 criterion (:275). State that this misses the entry's 40,442, and replace the Open risk's sentences about the unnamed gap (:266-268) with that statement. Choice (b): keep 17,500 and below 40,000. Name, in D1's rationale (:53) and the Notes (:303), the further engine cuts worth 0.6k to 2.6k lines and the files they come from. If no such cuts can be named, name what the design must give up to reach the bar, such as more of the engine's comment and doc.go lines than D6's contract-and-reason rule keeps. Either way, the Open risk no longer leaves the gap's source to the plan."
prior:
  - id: F1
    status: resolved
    answer: D4's first bullet now limits destroy.go and housekeeping.go to running git, moves every read either file parses into internal/gitrepo, and the D4 criterion matches, so the declared PATTERN line holds.
  - id: F2
    status: resolved
    answer: D2 names remote.* and branch.* as the in-process keys and pins go-git v5.19.1 Repository.Config against ConfigScoped. It keeps the hooks path as a new gitrepo git read. D1 drops the hooks path from pull, and D7's add test sets core.hooksPath through GIT_CONFIG_GLOBAL.
  - id: F3
    status: resolved
    answer: The Notes now carry the client-growth estimate, the engine target is derived from it, and the Open risk covers both targets and says a short landing fails. The resulting targets are not shown reachable, which is the new finding F1.
  - id: F4
    status: resolved
    answer: D1's row and criteria give each verb call its own trace2 directory in a one-test-at-a-time counting run, with detached children counted toward the call.
  - id: F5
    status: resolved
    answer: D3 drops tokens from actions and keeps them in a new engine-private store keyed by the creation, stating that Mutations holds none today.
  - id: F6
    status: resolved
    answer: D3 puts every destructive runner in destroy.go, D4 reaches ResetHard only from destroy.go, and the D4 Review criterion covers any receiver name.
  - id: F7
    status: resolved
    answer: D7 names the three locks with exported holders and orders each test through the lock-wait hook, and a criterion pins each lock test and the unsupplied-seam test at tier1.
  - id: F8
    status: resolved
    answer: The D8, D9 criterion allows the cmd/lym allowlist and pinned-method updates, and a Constraint adds new gitrepo reads to gitrepoPinnedRunBoundMethods.
  - id: F9
    status: resolved
    answer: D4 limits a moved read to removing a temp directory it created itself through internal/lymtemp.
  - id: F10
    status: resolved
    answer: D4's reader serves the lock callbacks' handles and pull's second handle on the code checkout. The fixer's correction is right, since primeAheadByOwedTips opens the pull's own code location.
  - id: F11
    status: resolved
    answer: The assumption and the rejected alternative now give a margin below 40,442 against counting drift.
  - id: F12
    status: resolved
    answer: The PATTERN line and D10 read once a phase unless reread or asked again.
  - id: F13
    status: resolved
    answer: The unpinned go-git status claim left D4's rationale; the support log's rejected alternative states only that no timing exists.
  - id: F14
    status: resolved
    answer: The refStorage Constraint now covers every in-process ref read of D2's reader.
  - id: F15
    status: resolved
    answer: The Auto-mode assumption names D1, D4, D7, D8, D9 and D10 as the Q1 to Q8 picks.
  - id: F16
    status: resolved
    answer: The reanchor commit moved to the records-side list as the fix asked. That the fast-forward path runs no reanchor commit at all is below this round's bar; see Rejected.
---

### [BLOCKING] D1's line targets are not reachable by the record's own sizing

**Location:** `_lym/discussion/decision-record.md:33`, with the Open risk at `:265-269` and the Notes at `:303-309`

**Issue:** The round-1 fix lowered the engine target from 19,000 to 17,500 lines so that the Notes' sum comes out at about 39,700, below 40,000.
In the same change, the Open risk now says the engine estimates cut 14.5k to 16.5k lines. That falls short of the 17,084-line cut the target needs, and the record says the plan will name the missing cuts.
Applied to the measured figures at `0e4f21e36` (engine 34,584 and other fabric 20,101, both of which I recounted), those estimates put the engine at 18,084 to 20,084 lines and fabric at 39,785 to 42,285.
In all but the most favourable corner, fabric lands above 40,000, and in the worst case above the entry's own 40,442.
The entry says to "size the result before any run ... so the task states reachable targets".
Instead, the record states targets its own sizing misses, leaves the source of the gap to the plan (a deferred research question under the rubric), and says a short landing fails the criterion, so the run would be built to fail its own acceptance.
Whether to accept the reachable figure, above the entry's 40,442, or keep the bar and give something up for it, is a choice about what the task is for, so it goes to the parent.
The walkthrough lens raised the same defect (W2), as did the interactions lens (F-c, at MEDIUM). I reached the same arithmetic independently.

## Rejected

This round is incremental: a new finding must be BLOCKING and sit on a changed hunk.
The items below are below that bar, and none is raised.
The first two are real defects at MEDIUM that the record still carries.

- Pull's 10-process list for the fast-forward case (interactions F-a, existing-paths 1, bound-breaker 1, walkthrough W1).
  The list counts a reanchor commit that the fast-forward path never runs (`internal/fabriccore/pull.go:356-360` against `:397`), and it omits the destruction gate's live `git status` before the code-side reset (`internal/fabricengine/destroy.go:2187-2190`, `internal/fabricengine/dirtiness.go:44-54`), which also contradicts D2's one status per side and phase.
  The cap of 10 is still reachable: without the reanchor commit and with the gate's probe, the count is 10. So this is MEDIUM, not BLOCKING.
- How a detached child's processes are assigned to a verb call (bound-breaker 2).
  Closing the count once every git process in the call's trace2 directory has exited can close it before a `lym` pusher child starts its first git.
  This is a real gap in F4's fix, at MEDIUM.
- The records-side `ActionWeftPull` fetching again through `git pull --ff-only` (interactions F-b).
  The bound-breaker lens holds that this fetch is a child of one top-level `git pull`, and D8 lets the runner's commands change, so this is MEDIUM at most.
- The in-process remote URL skipping `url.<base>.insteadOf` in `reconcileWarpBinding` (existing-paths 2, bound-breaker 3, walkthrough W4): LOW.
- No firing site or verb named for the remote-refs lock-wait hook (existing-paths 3, walkthrough W3): LOW. The engine can fire the hook before it calls into `gitrepo`, as the interactions lens notes.
