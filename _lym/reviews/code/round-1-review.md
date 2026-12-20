---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/runpusher/holder.go#endHolder
    summary: A hosted pusher that stalls while holding its lock is never recovered short of a dobby restart, nothing prompts that restart, and no goroutine stacks of it are kept, where a stalled pusher process was ended and its stacks kept after an hour.
    fix: "Two choices for the parent. (a) Accept the gap: make the owed entry's reason name the way forward for a hosted holder, for example a reason constant beside reasonHolderNotEnded in internal/runpusher/run.go that says the stalled pusher runs inside the dobby and a restart of the dobby frees the lock, written by noteTakeoverFailed when endHolder refused an in_process holder, and add the stall-until-restart behaviour to the change description's Design decisions. (b) Build in-host recovery: have HostInProcess keep a per-target context.CancelFunc and a stack dump hook, and have endHolder, when the in_process record names this same process, write runtime.Stack(all goroutines) to stalledStderrPath(t) and cancel that target's context before trying the lock again; a takeover from another process still refuses. Unverified: that every blocking call on the pusher's path honours ctx cancellation, so (b) frees the lock only for waits that do."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The door is called two-way while the diff adds the in_process key to the pusher holder record, a record a pusher process of the previous binary still reads during a deploy, and that binary's takeover ends the pid the record names, which is the hub dobby registered under the hub's owner; the blast radius `dobby` names less than the diff can break, which is every target's pushes on the hub."
    fix: "In _lym/landing/summary.md's ## Merge danger section, change the line to **Door:** one-way and the line to **Blast radius:** pushes."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: internal/loomcli/pusherfamily_integration_test.go#TestPusher_SeamsOverAHubWithOnePair
    summary: No test drives runPusherInProcess or pusherNetworkContext, so the hosted path every dobby push now takes, and its board-held, others-pass pause split, would break unnoticed and leave records unpushed.
    fix: "Add one subtest to TestPusher_SeamsOverAHubWithOnePair (tier 1, over the hub h with one pair) that writes a live hub pause entry into the hub's pause record and asserts, for the board target, that pauserecord.GateCoveredContext(pusherNetworkContext(context.Background(), h.Location, runpusher.BoardTarget(h.Location))) is true, and for the pair's target that it is false; then remove the entry and assert the board reads false. Unverified: which helper of the package or of internal/testkit writes a pause entry; find the one the pause tests of internal/loomcli or internal/pauserecord use. The added subtest raises the package's test count, so it needs lym gate baseline raise internal/loomcli with the reason that no test covered the hosted pusher's pause split."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/loomcli/pusher.go#HostPushersInProcess
    summary: "HostPushersInProcess sets the push round window for the whole dobby, so every push round the dobby opens, a pass's landing push under the parent lock included, now waits the window; the Goal does not ask for it, and the verb's comment \"The window is process-wide, so only a process that serves this pusher alone sets it\" no longer holds."
    fix: "Two choices for the parent. (a) Accept the process-wide window: then reword the pusherCmd RunE comment above gitrepo.SetPushRoundWindow so it no longer says only a process serving this pusher alone sets it, for example that the window is process-wide and set by a process whose pushes are its pushers' or that hosts them. (b) Confine the window to the hosted pushers' rounds, by carrying it on the network context pusherNetworkContext builds and reading it in gitrepo's round, which needs a context-carried window gitrepo does not have today."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runpusher/run.go#Run
    summary: A hosted pusher that panics while it holds its lock leaves the lock's file open until a GC finalizer closes it, since Run releases the lock only on its normal path and the recover in spawnOrHost ends the goroutine without it; a pusher process that panicked freed the lock at once.
    fix: "In internal/runpusher/run.go Run, keep the release of the lock currently held in one variable that each lockOrTakeOver result assigns and each release() call clears, and add a deferred func at the top that calls it when still set and re-panics with recover()'s value, so the recover in spawnOrHost runs after the lock is freed."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/pusher.go#runPusherInProcess
    summary: Once the dobby's binary is replaced on disk, each hosted pusher exits at its first check until the dobby re-execs, which a hibernate sequence can hold, so every target's pushes stop for that window; a spawned pusher ran the new build and pushed.
    fix: "In internal/loomcli/pusher.go runPusherInProcess, set deps.Replaced = nil after pusherVerbDeps, with a comment that a hosted pusher runs the host's image until the host re-execs, so exiting on a replaced binary gains nothing; then change the change description's Design decisions sentence \"A hosted pusher also exits once it reads the binary as replaced, as a pusher process does.\" to say a hosted pusher keeps pushing until the dobby re-execs."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/runpusher/doc.go:35
    summary: The package doc still opens with runpusher as the background process, and still says Start and StartIfAhead spawn the pusher verb `lym loom pusher`, though in a process that hosts its pushers Start spawns no process.
    fix: "In internal/runpusher/doc.go, change line 1 to say the package is the background pusher that brings one worktree's run commits to origin in order, and change line 35 so Start and StartIfAhead start the target's pusher when every start condition holds, the pusher verb `lym loom pusher` or, in a process hosting its pushers, a goroutine of it."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/doc.go:667
    summary: "The board doc still says \"The write starts `lym loom pusher --board`\", though a board write made inside the dobby now runs the board's pusher on a goroutine and starts no process."
    fix: "In internal/boardengine/doc.go line 667, say the write starts the board's pusher, `lym loom pusher --board` or, in the dobby, the same pusher on a goroutine of it, whose Board.PusherSync pushes once per interval in force."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-scope
    location: internal/loomcli/pusher.go#pusherCmd
    summary: "The pusher help's Long text drops \"A rescue that fails alarms the orch once per divergence; one deferred by an unreachable origin or a held lock does not.\", a still-true contract line the Goal does not touch, to stay under the help's cap."
    fix: "Restore that sentence in pusherCmd's Long text after the rescue-branch line, and stay under the help's cap by shortening the new line \"The dobby runs the same pusher inside its own process instead, so a start made there starts no process.\", for example to \"The dobby runs it in its own process instead.\""
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/pusher.go#runPusherInProcess
    summary: "runPusherInProcess's doc says its push calls carry a gate of their own and \"the board's push is held under a pause of the hub\", but the board's push, Board.PusherSync, takes no context and goes through the dobby's installed gate; only the read before each attempt holds, so a hub pause that starts during an attempt no longer holds the board's push as the board pusher process's gate did."
    fix: "Reword runPusherInProcess's doc comment: its records, landing and hand-over pushes carry a pause gate of their own, the board's pusher reads a pause of the hub before each attempt and stops while it stands, and its other network calls, the board's push included, go through the host's gate."
---

The diff does what the amended Goal asks.
Every pusher start made inside the dobby now runs on a goroutine of the dobby.
The change description cites the before figure from the study and says the drop to zero follows from the code, which matches the `Added after Discussion` entry.
The pusher lock is an flock on a fresh descriptor per acquire, so two hosted pushers of one target still exclude each other inside one process.
`shedrun.SelfRunID` resolves to the location's worktree name, not to the process's environment, so the pre-push check resolves the same way in the dobby as in the verb.
None of the findings blocks.

### [MEDIUM] A stalled hosted pusher is never recovered without a dobby restart

**Location:** `internal/runpusher/holder.go#endHolder`

**Issue:** `endHolder` returns `(false, "", nil)` for an `in_process` holder, so `lockOrTakeOver` records the failed takeover and leaves.
Once an hour after that, a start runs one goroutine that logs and leaves again.
The lock stays held until the dobby restarts, and nothing alarms with that way forward.
The owed entry's reason, `reasonHolderNotEnded`, says only that the holder could not be ended.
No SIGQUIT stacks are kept for a hosted holder, though a stalled pusher process got both its end and its stacks kept.
The Goal does not settle whether this loss of self-healing is acceptable, so the parent chooses.

### [MEDIUM] Merge danger calls a two-way door over a holder record format change

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** `holderRecord` gains `in_process`.
A pusher process running the previous binary, alive until it reads its binary as replaced, ignores the key.
On a takeover of a stalled hosted holder, that process sends SIGQUIT to the pid the record names and ends it through runproc.
That pid is the hub dobby, which `subjectOwner` registers under `runproc.HubOwner` (`internal/beamcli/dobbydeps.go:246`).
The spec rules a record format another binary reads a one-way door.
If the change is wrong, what breaks is every target's pushes on the hub, not only the dobby.

### [MEDIUM] The hosted pusher path has no test

**Location:** `internal/loomcli/pusherfamily_integration_test.go#TestPusher_SeamsOverAHubWithOnePair`

**Issue:** `TestHostInProcess` drives `runpusher`'s host with a fake body.
The `loomcli` tests pass `context.Background()` for `network`, so no test reaches `runPusherInProcess` or `pusherNetworkContext`.
Every pusher start in the dobby now takes that path.
A wrong prime, or a wrong `ExemptAll` split between the board and the other targets, would leave owed records unpushed or push the board through a pause of the hub, and no test would catch it.

### [LOW] The push round window now covers all of the dobby's pushes

**Location:** `internal/loomcli/pusher.go#HostPushersInProcess`

**Issue:** The window is process-wide, and the dobby now sets it.
A landing push a pass makes under the parent lock waits up to the window for other pushes to join.
The change description records this as the writer's own design decision.
The verb's comment that only a process serving this pusher alone sets the window is now false.

### [LOW] A panic while holding the lock leaves it held until GC

**Location:** `internal/runpusher/run.go#Run`

**Issue:** `Run` calls `release()` inline after `pushUntilLevel` and never defers it.
A panic that `spawnOrHost` recovers leaves the flock's descriptor open until a finalizer closes it.
Until then, every start of the target finds its lock held.

### [LOW] Hosted pushers stop between a binary swap and the dobby's re-exec

**Location:** `internal/loomcli/pusher.go#runPusherInProcess`

**Issue:** `deps.Replaced` is the dobby's own `selfexec` check.
After the binary on disk changes, each hosted start exits at once, and no push goes out until the dobby re-execs, which a hibernate sequence can hold.

### [LOW] runpusher's package doc still states the spawn-only contract

**Location:** `internal/runpusher/doc.go:35`

**Issue:** Line 1 and line 35 still describe the pusher as a process that `Start` always spawns.
Lines 55 to 57 add hosting but do not qualify those two lines.

### [LOW] boardengine's doc still says a board write starts the pusher verb

**Location:** `internal/boardengine/doc.go:667`

**Issue:** Inside the dobby, a board write now runs the board's pusher on a goroutine, not as a `lym loom pusher --board` process.

### [LOW] The pusher help dropped a still-true rescue alarm line

**Location:** `internal/loomcli/pusher.go#pusherCmd`

**Issue:** Commit `92e3d5e` removed the sentence on failed rescue alarms to keep the help under its cap.
The behaviour is unchanged, and the Goal does not ask for the removal.

### [LOW] runPusherInProcess's doc overstates the board's pause hold

**Location:** `internal/loomcli/pusher.go#runPusherInProcess`

**Issue:** `Board.PusherSync` builds its `SyncOptions` without a context, so the board's push goes through the dobby's installed gate.
The board pusher's hold comes only from `PauseHolds`, read before each attempt.
The change description's Design decisions bullet says this correctly, but the function's doc does not.

## Rejected

- No lens finding was rejected.
  The correctness lens rated the panic lock leak MEDIUM; it is kept at LOW, since the finalizer of the unreachable lock file frees the lock at the next GC of a busy process, so the stall is bounded.
  The scope lens's and the affected-set lens's findings on the dropped help sentence are one defect, kept once as F9.
