---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:98
    summary: "D4 lets destroy.go and housekeeping.go parse git output, but the declared PATTERN-gitrepo-client-boundary text says without exception that fabric parses no git output; destroy.go splits git output at six sites today, so the landed tree breaks its own declared PATTERN line"
    fix: "In D4's first bullet (decision-record.md:98-99) narrow the exception to running git: destroy.go keeps its destructive git calls and housekeeping.go its gc and config writes, while every read whose output either file parses today (destroy.go's porcelain status and NUL-list splits at internal/fabricengine/destroy.go:979, 1127, 1528, 1886, 2390, 2779) moves to an internal/gitrepo typed read like D4's other parsers. Change the D4 criterion (decision-record.md:251) to match: no file of internal/fabricengine parses git output, and only destroy.go and housekeeping.go run git through gitexec. The PATTERN changes line at decision-record.md:262 then holds as written. If the writer instead keeps the parsing in destroy.go, the PATTERN text at :262 must name the exception within the PATTERN rule-text cap."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:63
    summary: "D1 and D2 move config and hooks-path reads in-process through go-git, but go-git's Repository.Config reads only the repository's own .git/config, and InstallPostCheckoutHook asks git because core.hooksPath may come from global or system config; the record pins no tool fact, calls these reads existing when gitrepo has none, and D7 drops the test that pins the hook's placement"
    fix: "In D2's in-process bullet (decision-record.md:63) state which config keys are read in-process and that go-git reads only the repository-local layer, citing go-git v5.19.1 repository.go Repository.Config versus ConfigScoped as the pin; keep the hooks-path read a git read through a new internal/gitrepo typed read running rev-parse --git-path hooks, as internal/fabricengine/hook.go:59-63 does today. In D1's pull paragraph (decision-record.md:45) drop hooks path from the in-process list, and count it in pull's cap only if pull reads it (unverified: whether pull's fast-forward case reads the hooks path at all). In the Constraints line at decision-record.md:219 drop the word existing, since gitrepo has no config-key or hooks-path read today. Add to D7's list, on the broad test of the verb that installs the hook, a case where core.hooksPath is set, since internal/fabricengine/hook_test.go:343-373 pins that placement today and D7 deletes it."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:32
    summary: "D1's two line targets do not fit together: with the engine at 19,000, the other fabric packages at 20,101 and the core's estimated 0.6k growth, fabric lands near 39,700, leaving about 300 lines for the net growth of gitrepo, dotgit and gitexec that D4's parser moves and new typed reads cause, which nothing estimates; the Open risk covers the engine target alone and does not say whether a short landing fails the criteria"
    fix: "Add to the Notes for the plan writer (decision-record.md:268) an estimate of internal/gitrepo's net growth from D4, sized from the engine files holding the parsers it moves (pushclassified.go 1,187 lines, refscanner.go 675, remoteleftover.go 344, worktreelist.go 187, linechange.go 125, dirtiness.go 91 at 0e4f21e36). Then set the engine target in D1's table (decision-record.md:33) and its criterion (decision-record.md:242) so that engine target plus 20,101 plus the core growth plus that client growth is below the fabric target. Extend the Open risk (decision-record.md:236) to the fabric target and state whether a landing short of a target fails its criterion or is accepted with the gap reported, so the risk and the criteria at :242-245 agree."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:37
    summary: "The per-verb-call git process figure has no attribution method: the fixture marker separates only fixture processes, a broad test makes several verb calls, trace2 carries no call id, and a detached child such as remote teardown or SpawnPairPush starts top-level git processes after the call returns, so moving work into a child would pass the target"
    fix: "In D1's Git processes per verb row (decision-record.md:37) state how a process is assigned to a verb call, for example a GIT_TRACE2_EVENT directory set per verb call in a test that does not call t.Parallel, and state whether a detached child's git processes count toward the call that spawned it (recommended: they count, so moving work into a child is no cut). Name the same method in the D2 fetch-count criterion (decision-record.md:246) and the D1 criterion at decision-record.md:241."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:80
    summary: "D3 says an action carries ownership tokens, but actions are fabriccore values and the tokens are destroy.go-private types whose literal the destructive guard bans elsewhere; D3's later bullet says the token stays in the mutation record, yet Mutations holds only fabriclayout.Mutation entries, so today the per-verb steps structs D3 removes are the token's only carrier"
    fix: "In D3's first bullet (decision-record.md:80) drop ownership tokens from what an action carries. Replace the fifth bullet (decision-record.md:85) with: the executor keeps each creation's ownership token in an engine-private store beside the mutation record, keyed by the creation, and an inverse action names the creation whose token its runner presents to destroy.go's gate. The store is new: internal/fabricengine/mutation.go's Mutations holds no token today."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:100
    summary: "D4 claims cmd/lym/destructiveguard_test.go still sees every destructive primitive, but the guard bans only the code.ResetHard( and records.ResetHard( spellings, so a shared D3 runner calling ResetHard on a side-neutral gitrepo handle outside destroy.go passes the guard and skips the gate"
    fix: "In D3's destructive-kinds bullet (decision-record.md:87) state that every runner of a destructive kind, a hard reset included, lives in internal/fabricengine/destroy.go, and in D4 (decision-record.md:100) state that the runner registry reaches a gitrepo handle's ResetHard only from destroy.go. Add to the D4 Review criterion (decision-record.md:251) that no file of internal/fabricengine but destroy.go calls ResetHard on a gitrepo handle, whatever the receiver's name."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:159
    summary: "D7's lock-interleaving tests run exported verbs concurrently with no way to place another process's write between a verb's pre-lock and under-lock reads, so they pass or fail by timing; the criteria also leave each lock test's intent and the unsupplied-seam test's intent for the reviewer to infer"
    fix: "In D7's lock bullet (decision-record.md:159) name the locks it tests and how each test orders the competing write deterministically, for example by holding the lock through its exported holder while the second verb runs its pre-lock phase, then writing and releasing. Add a criterion bullet under Acceptance criteria: D7, one tier1 test per named lock, each pinning that the verb waits on the held lock and decides on the state written while it waited; and one tier1 test that a verb whose run would use an unsupplied required seam refuses before acting, naming the seam."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:256
    summary: "The D8, D9 criterion allows only message-text assertions to change outside fabric, but deleting or rewriting engine files makes the cmd/lym allowlists in destructiveguard_test.go and cwdmutation_test.go fail on stale entries, and each new spawning gitrepo read must join gitrepoPinnedRunBoundMethods in cmd/lym/gitrepoboundary_test.go"
    fix: "In the D8, D9 criterion (decision-record.md:256) also allow the guard allowlist and pinned-method list updates in cmd/lym that a moved, deleted or added file forces. Add a Constraint: each new internal/gitrepo read that runs git joins gitrepoPinnedRunBoundMethods in cmd/lym/gitrepoboundary_test.go."
  - id: F9
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:102
    summary: "Reads D4 moves into internal/gitrepo take their throwaway-directory removals with them, such as WorktreeTreeID's index directory and checkSubpathBeforeReset's stage directory, and the destructive guard scans only internal/fabricengine, so the move takes those removals out of its audit with no stated bound"
    fix: "In D4's parser-move bullet (decision-record.md:102) state that a read moved into internal/gitrepo removes only a temp directory it created itself through internal/lymtemp, or that such a read stays in the engine under the guard's allowlist."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:103
    summary: "D4 puts gitrepo.New only in the reader, but the origin judge's lock callback opens its own handle to hold the remote-refs lock, as originreconcile.go:535 does with gitrepo.New(dir).HoldRemoteRefs(), and pull's owed-tips read opens the prime worktree, a third checkout"
    fix: "In D4's gitrepo.New bullet (decision-record.md:103) state that the reader also serves the handles the verb's lock callbacks hold and any further checkout a read opens, such as the prime worktree, so the lock placement and the remote-refs hold stay as D8 keeps them."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:231
    summary: "The Auto-mode assumption and the support log's rejected alternative say a 40,000 target rather than 40,442 leaves room for the core's growth, but a lower target leaves less room, so the stated reason is inverted"
    fix: "Replace the reason at decision-record.md:231 and support-log.md:91-92 with the real one, for example a margin below the board's 40,442 so measurement drift cannot decide the outcome, or set the target at below 40,442 in D1's table and criterion."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:261
    summary: "The declared PATTERN-fabric-core line says the engine reads a field once a phase, which read literally forbids D2's own re-read when an answer's Reread names the field"
    fix: "In the PATTERN changes line (decision-record.md:261) and D10's restatement (decision-record.md:202) write that the engine reads a field once a phase unless the rule asks it again, keeping the line within the PATTERN rule-text cap."
  - id: F13
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:117
    summary: "D4 keeps status a spawn because go-git's status diffs whole trees, citing the gitrepo background, but that background records the cost of history walks, not of status, and internal/gitrepo already runs go-git's Worktree.Status in worktreeStatus; the claim has no observed result or pin"
    fix: "In D4's rationale (decision-record.md:117) cite what pins the claim: a recorded timing of go-git Worktree.Status against git status on a hub's tree, with the command and result, or go-git's documentation of Status hashing every worktree file. Otherwise drop the reason and keep only the decision that status stays one git status per side and phase."
  - id: F14
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:63
    summary: "D2 moves ref, HEAD, upstream and branch reads onto go-git's files-backend reads but states the ref-storage fallback only for dotgit, so a repository with reftable ref storage gets no named fallback for those reads"
    fix: "Extend the Constraint at decision-record.md:223-224 to every in-process ref read of D2's reader: a repository whose extensions.refStorage is not files is read through git, as dotgit's callers do today."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:232
    summary: "The Auto-mode assumptions name D7, D8 and D9 as the self-made picks, but the question ledger records Q1 to Q8 as auto-picks, which also settle D1, D4 and D10"
    fix: "At decision-record.md:232 write that every decision settled by Q1 to Q8 of the ledger is a self-made pick, naming D1, D4, D7, D8, D9 and D10."
  - id: F16
    severity: NIT
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:44
    summary: "D1's pull process list puts the reanchor commit on the code side, but reanchor commits the weft snapshot on the records side"
    fix: "At decision-record.md:43-44 move the reanchor commit to the records-side list; the total stays 10."
---

### [BLOCKING] D4's parsing exception contradicts the declared PATTERN line

**Location:** `_lym/discussion/decision-record.md:98`

**Issue:** D4 exempts `internal/fabricengine/destroy.go` and `internal/fabricengine/housekeeping.go` from "parses git's output", and its criterion at line 251 allows it.
The declared `PATTERN-gitrepo-client-boundary` text at line 262 says "fabric parses no git output" with no exception.
`destroy.go` splits git output at lines 979, 1127, 1528, 1886, 2390 and 2779, so the landed tree would violate a PATTERN entry the task itself declares.
Raised by the interactions and bound-breaker lenses and by the handler.

### [MEDIUM] In-process config and hooks-path reads miss git's config layers

**Location:** `_lym/discussion/decision-record.md:63`

**Issue:** `InstallPostCheckoutHook` asks `rev-parse --git-path hooks` because that honours `core.hooksPath` (`internal/fabricengine/hook.go:59-63`).
`gitrepo`'s go-git reads use `repo.Config()`, the repository-local layer only (`internal/gitrepo/refreads.go:113`, `remote.go:47`).
A hooks path set globally would then place the hook where git does not look, against D8's promise about the files a verb leaves.
The record pins no tool fact for the scope go-git reads, and calls the reads existing when `gitrepo` has no config-key or hooks-path read.
Raised by all four lenses.

### [MEDIUM] D1's fabric and engine line targets do not fit together

**Location:** `_lym/discussion/decision-record.md:32`

**Issue:** Measured at `0e4f21e36`: engine 34,584, core 12,874, layout 2,297, cli 4,930, for 54,685 in all.
With the engine at 19,000 and the core's estimated 0.6k growth, fabric is about 39,700, leaving about 300 lines for the client packages' net growth.
D4's parser moves land in `internal/gitrepo` and count against fabric, and no estimate covers them.
The Notes' engine estimates sum to 14.5k to 16.5k against the 15,584 cut the engine target needs, so the engine target already sits at the middle of its range.

### [MEDIUM] Per-verb-call git processes cannot be attributed as written

**Location:** `_lym/discussion/decision-record.md:37`

**Issue:** The trace2 method of the cited reports counts per run.
Nothing ties a top-level process to one verb call, and a detached child's processes run after the call returns.
The binding per-verb target therefore rests on a measurement method left for the implementer to invent.

### [MEDIUM] D3's ownership tokens have no carrier

**Location:** `_lym/discussion/decision-record.md:80`

**Issue:** The core cannot hold `createdToken` or `createdBranchToken` (`internal/fabricengine/destroy.go:120-133`), and `Mutations` holds no tokens.
With the steps structs gone, an inverse runner has nothing to present to the gate.

### [MEDIUM] The destructive guard misses a side-neutral ResetHard

**Location:** `_lym/discussion/decision-record.md:100`

**Issue:** `cmd/lym/destructiveguard_test.go:69-82` bans `code.ResetHard(` and `records.ResetHard(` only, by design for the per-side handles.
A shared runner over a side-neutral handle reaches a hard reset unseen by the guard, so D4's claim that the guard sees every destructive primitive does not hold under D3.

### [MEDIUM] Lock-interleaving tests have no ordering, and criteria leave test intents open

**Location:** `_lym/discussion/decision-record.md:159`

**Issue:** Concurrent exported verbs give no ordering between a pre-lock read, another process's write and the under-lock read, so the D2 criterion's test is timing-dependent.
The criteria name one lock test's intent and none for the other locks or for the unsupplied-seam test.

### [LOW] The D8, D9 criterion forbids forced guard updates in cmd/lym

**Location:** `_lym/discussion/decision-record.md:256`

**Issue:** Stale allowlist entries fail the `scankit` guards, and new spawning `gitrepo` reads must join the pinned list.
The criterion allows only message-text assertion changes outside fabric.

### [LOW] Moved reads carry temp-directory removals out of the guard's scan

**Location:** `_lym/discussion/decision-record.md:102`

**Issue:** The destructive guard scans `internal/fabricengine` only (`cmd/lym/destructiveguard_test.go:59-61`), and D4 bounds only destructive and `gc` methods.

### [LOW] gitrepo.New only in the reader misses lock-callback and third-checkout handles

**Location:** `_lym/discussion/decision-record.md:103`

**Issue:** `internal/fabricengine/originreconcile.go:535` opens a handle in the lock callback to hold the remote-refs lock, and pull's owed-tips read opens the prime worktree.

### [LOW] The 40,000 target's stated reason is inverted

**Location:** `_lym/discussion/decision-record.md:231`

**Issue:** A target lower than 40,442 leaves less room for the core's growth, not more.

### [LOW] The PATTERN-fabric-core line forbids D2's Reread

**Location:** `_lym/discussion/decision-record.md:261`

**Issue:** "reads a field once a phase" has no exception for a field the rule names in `Reread`.

### [LOW] D4's status claim is unpinned

**Location:** `_lym/discussion/decision-record.md:117`

**Issue:** The cited background records go-git's cost for history walks, and `internal/gitrepo/worktree.go:58` already uses go-git's status.

### [LOW] No ref-storage fallback for D2's go-git ref reads

**Location:** `_lym/discussion/decision-record.md:63`

**Issue:** The fallback is stated for `dotgit` alone (`internal/dotgit/doc.go:18-19`).

### [LOW] Auto-mode assumptions understate the self-made picks

**Location:** `_lym/discussion/decision-record.md:232`

**Issue:** The ledger's Q1 to Q8 settle D1, D4 and D10 too.

### [NIT] Reanchor commit listed on the wrong side

**Location:** `_lym/discussion/decision-record.md:44`

**Issue:** `reanchor` commits the weft snapshot (`internal/fabricengine/pull.go:665`), the records side.

## Rejected

- Bound-breaker 6, the race between the reader's fetch and the origin judge's verdict: the judge holds the remote-refs lock through the phase lock callback that `runRule` takes (`internal/fabricengine/originreconcile.go:530-542`), which D2 keeps and D8 keeps as a lock the verb takes; only the `gitrepo.New` placement survives, as F10.
- Existing-paths' D4 config-write sites outside `destroy.go` and `housekeeping.go`: the lens itself filed it as call-site enumeration, which the rubric's `Do not flag` list excludes.

## Focus coverage

- D4 tool facts: the `rev-list --left-right --count` fact carries the recorded command, its output and git-rev-list(1); I reproduced `2 1`, `1 0` and `0 1` on git 2.53.0, so it holds. The status claim is F13.
- D1 figures: the line, test, comment and cap figures match the tree at `0e4f21e36`; D6's 7,714 comment lines and 757-line `doc.go` match too. The inconsistency between targets is F3.
- Board-entry rules: no Decision edits this task's own entry, files a task or promotes a note; D10 and the PATTERN changes edit only PATTERN text.
- Relocation: the Rationale paragraphs of D1, D4 and D10, the Auto-mode assumptions and the Open risk carry no requirement that belongs elsewhere, and no deliberation that warrants a move beyond F11 and F15's corrections.
