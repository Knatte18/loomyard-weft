---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/fabricengine/broadsquash_test.go#TestLoadConfig_ReadsTheBoltSquashSwitch
    summary: "A narrow engine test of one config key breaks PATTERN-fabric-core (the engine holds no narrow test of one rule, helper or corner); plan card 8 asks for it, and the listed constraint wins over the plan"
    fix: "Delete TestLoadConfig_ReadsTheBoltSquashSwitch and move its assertions into squashBoardFlow in the same file: at the start of the flow, load fabricengine.LoadConfig(fabricengine.ConfigDirs(h.Location)) and assert BoltSquash is false; at the very end, after the expiry checks (the write dirties the board checkout, so no pull may follow it), write bolt_squash: true to configengine.ConfigFile(fabriclayout.BoltDir(h.Path), \"fabric\"), load again and assert true. Unverified: that the moved assertions still fail on a wrong yaml tag or a template default of true, on both hub layouts."
    origin: lens:code-affected-set
  - id: F2
    severity: MEDIUM
    class: consistency
    location: internal/fabricengine/builderbudget_test.go:18
    summary: "The diff widens builderCallCap from 64 to 66 and adds a destructive-guard allowlist row, and no commit of the range carries a Loosened-Check trailer"
    fix: "Carry these trailers on a new commit of the branch (no amend), such as this round's fix commit: \"Loosened-Check: builderCallCap 64 to 66: the two-layout squash flow test adds one hubforge.NewOneRepoHub call and one hubforge.CloneSecond call\" and \"Loosened-Check: destructiveGuardAllowlist gains internal/fabricengine/boltsquash.go: the file holds one .UpdateRemoteBranchLeased( call, the leased push of the squashed board history\"."
    origin: handler
  - id: F3
    severity: MEDIUM
    class: decision
    location: docs/overview.md:517
    summary: "Folding the board history removes commits that lym report reads (stores a prune removed, older done labels), and docs/overview.md and reportengine's doc.go still promise those reads"
    fix: "In docs/overview.md (the sentence saying lym report raddle still reads a removed store from the board branch's history) and in the # Raddle section of internal/reportengine/doc.go, state the limit: once fabric.bolt_squash has folded the days, a store added and removed within one folded group, or removed before the baseline, is no longer read, and surviving commit times move to the folded group's commit. Then either accept that loss or keep the data by another route; the decision record's Constraints name the ended-set walk as the one reader of older board history, so defer to the run's parent the fact that the reports read it too, to be weighed before the switch is turned on."
    origin: lens:code-affected-set
  - id: F4
    severity: LOW
    class: design
    location: internal/fabriccore/boltsquash.go:218
    summary: "A failed or skipped closing pull is returned as the bare pull error, without saying the squash landed or that the next pull realigns the board, as plan card 5 step 7 asks"
    fix: "In boltSquashFlow, wrap a non-nil boltSquashPullError(pulls[1]) in a new error such as \"the squash is pushed, but the board checkout has not realigned onto it (%w); the next board pull realigns it\", leaving a clean closing pull with a nil error. Change the wanted error of the row ALandedPushIsSquashedWhateverTheClosingPullAnswers in internal/fabriccore/boltsquash_test.go to the new text."
    origin: lens:code-correctness
  - id: F5
    severity: LOW
    class: design
    location: internal/dobbyengine/boltsquash.go#finishBoltSquash
    summary: "squashBoard drops d.boltSquash before finishBoltSquash, so a failed UpdateState after a pushed squash loses the event and the dobby log line, the record D8 keeps of the rewrite"
    fix: "In finishBoltSquash, when UpdateState returns an error, still record the event (treat the outcome as changed) and write the log line, then return the error."
    origin: lens:code-correctness
  - id: F6
    severity: LOW
    class: consistency
    location: internal/dobbyengine/boltsquash.go:23
    summary: "The dobby's outcome comments say refused covers a branch that differs from origin, but that stop is failed; refused is a push origin refused for a reason other than the lease"
    fix: "Reword the comments: BoltSquashRefused is an attempt whose push the remote refused for any reason other than a moved tip; BoltSquashFailed is an attempt that stopped before its push, such as on a branch that differs from origin, and the reading of a report that names no outcome."
    origin: handler
  - id: F7
    severity: LOW
    class: consistency
    location: pattern/PATTERN-bolt-squash.md:12
    summary: "\"Any other divergence of the Bolt from origin stays a refusal\" is false: the verdict keeps the ordinary replay, and the rejected-push retry replays a diverged Bolt's commits"
    fix: "Replace the sentence with: Any other divergence keeps the ordinary handling of a diverged Bolt, with no commit dropped by the realign."
    origin: handler
  - id: F8
    severity: LOW
    class: decision
    location: internal/fabriccore/boltsquashday.go#PlanBoltSquash
    summary: "When the read tip itself folds, a board commit made before the closing pull has no twin to replay from, so the ordinary replay counts from the old history, against D5's promise that D6 replays it onto the new tip"
    fix: "Choose: accept the gap (it needs a board with no commit for more than seven days and a write during the attempt; record it in the squash verb's doc comment in internal/fabricengine/boltsquash.go), or keep the read tip out of the folded groups in PlanBoltSquash, which departs from D2's cutoff rule and needs the parent's word. The replay's behaviour here was read from RealignVerdict and replayAhead, not run."
    origin: lens:code-correctness
  - id: F9
    severity: LOW
    class: design
    location: internal/fabricengine/broadsquash_test.go:241
    summary: "The expiry assertion excuses a replaced commit that any ref holds, weaker than the acceptance criterion that no old commit is reachable from any ref or reflog, so a stray ref left holding old history passes"
    fix: "Drop the heldByRefs filter. Run rev-list with git's --exclude ahead of --all, naming only the refs the fixture itself cuts from the board (the weft branch and its tracking ref), and assert that rev-list --all --reflog lists no replaced commit. Unverified: those ref names in each of the two layouts, and that no other fixture ref holds the fixture's early board commits; read them from the hub the test builds."
    origin: handler
  - id: F10
    severity: NIT
    class: consistency
    location: internal/dobbyengine/boltsquash.go:66
    summary: "The comments say OutcomeDay is the day the attempt ended on, but finishBoltSquash stores the day it started"
    fix: "Say the UTC day the attempt started on in BoltSquashState's Outcome and OutcomeDay comment, and say \"or that one started on another day\" in finishBoltSquash's doc comment."
    origin: lens:code-correctness
  - id: F11
    severity: NIT
    class: consistency
    location: pattern/PATTERN-fabric-boundary.md:161
    summary: "The background says the expiry drops entries no tip reaches, but for the branch and tracking refs it drops what the ref's own tip no longer reaches"
    fix: "In both bullets of the Store housekeeping section (\"It drops only entries no tip reaches\" and \"it drops at once the reflog entries no tip reaches after a realign\"), say: entries the ref's own tip no longer reaches, and for HEAD those no ref reaches."
    origin: lens:code-affected-set
---

The squash verb, the fold rule, the history writes and the dobby job build D1 to D8.
Every declared PATTERN change is in the diff with its declared text.
The one blocking finding is a test that breaks a listed pattern, and it is cheap to fix.

The focus entries were settled as follows.
The push replaces origin's board only while origin holds the read tip, and with a tree-identical tip.
A squash that landed without realigning this Bolt heals on the next pull or push retry.
The destructive-guard, boundary and reconcile test edits weaken nothing beyond what F2 names.

### [BLOCKING] Narrow engine test of the switch key

**Location:** `internal/fabricengine/broadsquash_test.go`, `TestLoadConfig_ReadsTheBoltSquashSwitch`

**Issue:** PATTERN-fabric-core says the engine has broad flow tests only, and no narrow test of one rule, helper or corner.
This test builds a hub to check one yaml key.
Plan card 8 prescribes it; the constraint and the plan conflict, and the constraint wins.

### [MEDIUM] Widened limits without a Loosened-Check trailer

**Location:** `internal/fabricengine/builderbudget_test.go:18`, `cmd/lym/destructiveguard_test.go`

**Issue:** The cap rises by two and the guard gains a file-wide allowlist row.
The range's commit messages hold subjects only.

### [MEDIUM] The squash removes history that the reports read

**Location:** `docs/overview.md:517`, `internal/reportengine/doc.go`, `internal/reportengine/raddle.go`, `internal/reportengine/boardhistory.go`

**Issue:** `lym report raddle` reads removed stores, and the reports read older done labels, from the board's first-parent history.
After the fold, anything added and removed inside one folded group is gone, and the loss cannot be undone.
The documents still say the reads work.

### [LOW] Closing pull failure names no way forward

**Location:** `internal/fabriccore/boltsquash.go:218`

**Issue:** The event and the dobby log show a squashed outcome with a bare pull error or skip detail.

### [LOW] An outcome can be dropped unrecorded

**Location:** `internal/dobbyengine/boltsquash.go`, `squashBoard` and `finishBoltSquash`

**Issue:** The channel is cleared first, so a state write failure discards the only report of a pushed squash.

### [LOW] Outcome comments contradict the verb

**Location:** `internal/dobbyengine/boltsquash.go:23`

**Issue:** `BoltSquashRefused` and `BoltSquashFailed` are described differently here than in fabriccore and fabricengine.

### [LOW] Background states a refusal the code does not make

**Location:** `pattern/PATTERN-bolt-squash.md:12`

**Issue:** `RealignVerdict` keeps the ordinary replay for every other divergence.

### [LOW] A folded read tip cannot be replayed from

**Location:** `internal/fabriccore/boltsquashday.go`, `PlanBoltSquash`; `internal/fabriccore/boltrealign.go`, `RealignVerdict`

**Issue:** With the tip folded, a head past it has no twin, so the verdict keeps the ordinary replay, which counts the old commits as local.

### [LOW] Expiry assertion is weaker than the criterion

**Location:** `internal/fabricengine/broadsquash_test.go:241`

**Issue:** A replaced commit held by any ref passes, whichever ref it is.

### [NIT] OutcomeDay comment names the wrong day

**Location:** `internal/dobbyengine/boltsquash.go:66`

**Issue:** An attempt that crosses midnight is stored under its start day.

### [NIT] Loose wording of what the expiry drops

**Location:** `pattern/PATTERN-fabric-boundary.md:161`

**Issue:** A `set-aside/` tag reaching a commit does not keep its entry in the branch's reflog.

## Rejected

- The rebuild writes every date at `+0000`, and the check compares instants only: plan card 3 prescribes `+0000`.
- `ExpireUnreachableReflog` adds `--rewrite`, which D7's command omits: without it git would judge the entry naming the tip by its unreachable old value and drop it, so the flag is needed.
- A push that fails in transit reads as `refused` with a force-push way forward: plan card 2 prescribes that every failure class but a lease rejection ends as refused.
- The new fabric-boundary overview line carries `(test)` over a rule its background says is held by review: plan card 9 prescribes the line.
