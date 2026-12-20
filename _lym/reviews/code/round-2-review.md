---
verdict: BLOCKING
findings:
  - id: F11
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/runpusher/holder.go#noteTakeoverFailed
    summary: The arbiter's ruling on F1 is not carried out; noteTakeoverFailed still writes reasonHolderNotEnded when endHolder declines to end an in_process holder, so the owed entry gives no way forward for a stalled hosted pusher. No commit of the range touches it, and run.go holds no new reason constant.
    fix: "Carry out the ruling quoted here: \"Choice (a): accept that a stalled hosted pusher keeps its lock until the dobby restarts. The fixer adds a reason constant beside reasonHolderNotEnded in internal/runpusher/run.go saying the stalled pusher runs inside the dobby and a restart of the dobby frees the lock. noteTakeoverFailed writes that reason when endHolder declined to end an in_process holder.\" In internal/runpusher/run.go's reason const block, add reasonHolderInProcess beside reasonHolderNotEnded, for example \"the pusher holding the target's lock stopped attempting inside the dobby, which hosts its pushers; a restart of the dobby frees the lock\". In internal/runpusher/holder.go, add `InProcess bool` to HolderState and set it from record.InProcess in readHolderState. In noteTakeoverFailed, read the holder through deps.Holder when it is set (NewDeps sets it to readHolderState at run.go:174), and when it reports InProcess, write reasonHolderInProcess in place of reasonHolderNotEnded, leaving the CheckStop rule as it is. In internal/runpusher/takeover_integration_test.go, give the test table a wantDeclined field and set it to reasonHolderInProcess on the AHostOfItsPushers row and to reasonHolderNotEnded on ABystanderAStaleRecordNames, and compare entry.Declined against tt.wantDeclined at line 167. Unverified: that start.go's start rule, which reads the declined reason of a failed takeover (start_test.go:165), keys on TakeoverFailedAt alone and not on reasonHolderNotEnded's text; read it before you change the reason."
  - id: F12
    carries: F4
    severity: LOW
    class: consistency
    location: internal/loomcli/pusher.go#HostPushersInProcess
    summary: "The arbiter's ruling on F4 is not carried out. The pusherCmd RunE comment above gitrepo.SetPushRoundWindow, at the verb's fix site in internal/loomcli/pusher.go, still reads \"The window is process-wide, so only a process that serves this pusher alone sets it\", which is false once the dobby's HostPushersInProcess sets the same window."
    fix: "Carry out the ruling quoted here: \"The fixer rewords the pusherCmd RunE comment above gitrepo.SetPushRoundWindow in internal/loomcli/pusher.go. The new comment says the window is process-wide and is set by a process whose pushes are its pusher's, or by one that hosts its pushers.\" Replace that comment in pusherCmd's RunE, the line above `if roundWindow {`, with: \"The window is process-wide, so only a process whose pushes are its pusher's sets it here; a process that hosts its pushers sets it when it installs its host.\""
  - id: F13
    severity: BLOCKING
    class: design
    location: internal/boardengine/doc.go:667
    summary: "The F8 fix's new doc line says a board write in the dobby runs the board's pusher on a goroutine, but no code does that. internal/boardengine/spawn.go SpawnSync still forks `lym loom pusher --board` with exec.Command and never reaches runpusher's starter or its host. The dobby calls SpawnSync on every board sync (internal/beamcli/dobbydeps.go:534 SyncBoard, through dobbyengine/starts.go:836) and on every event append, since boardengine.RecordEvents builds its recorder with startPusher true (events.go:139, events.go:173). Its in-process passes call SpawnSync too, through tendercli/deps.go:165 syncBoardIfOwed. So the dobby still starts pusher processes, against the Goal's \"no `lym loom pusher` process starts per round window\" and the change description's claim that \"the dobby starts no pusher process at all\"."
    fix: "In internal/boardengine/spawn.go, add a package-level hook `var hostedBoardPusherStart func(boardPath string) error` and an exported installer `InstallHostedBoardPusher(start func(boardPath string) error) (uninstall func())` that swaps it in and restores the previous value. In SpawnSync, after the skip-env, tent and test-binary checks, call hostedBoardPusherStart(boardPath) when it is set and return its error, in place of spawnSync. In internal/loomcli/pusher.go HostPushersInProcess, install a start that resolves the prime with primeOfHubHolding(boardPath) and calls runpusher.Start(runpusher.BoardTarget(prime)), discarding the started bool. Return an uninstall that undoes both that hook and runpusher.HostInProcess's. Update SpawnSync's doc comment and the spawn.go file header to say that in a process hosting its pushers the board's pusher runs in that process. The same bypass exists in internal/fabricengine/spawn.go: SpawnDetachedPush and SpawnStatusPush fork the pusher verb directly, reached through fabricengine/commit.go:137, anchorchange.go:614 and pairteardown/followup.go:94. Route them through a hook of the same shape, installed by HostPushersInProcess, that builds the target with runpusher.TargetOf from the request's worktree and slug and calls runpusher.Start. fabricengine cannot import runpusher, since runpusher imports fabricengine. Then make the change description's sentence \"With this change the dobby starts no pusher process at all, since every pusher start it makes runs on a goroutine.\" hold, or narrow it to the starts the diff hosts. Unverified: whether boardengine may import runpusher with no cycle (the hook avoids the question), and which of the fabricengine callers an in-process pass reaches in the dobby, since commit.go:135 skips the spawn under hostRecords and I did not trace which commits set it."
prior:
  - id: F1
    status: open
    answer: Ruled in scope and narrowed by the arbiter's choice (a); the reason constant and its write are not in the code, so F11 carries it.
  - id: F2
    status: resolved
    answer: The change description's Merge danger now reads Door one-way and Blast radius pushes.
  - id: F3
    status: resolved
    answer: TestPusher_SeamsOverAHubWithOnePair gains HostedGateHoldsTheBoardAloneUnderAHubPause, which drives pusherNetworkContext and runPusherInProcess under a live hub pause.
  - id: F4
    status: open
    answer: Ruled in scope and narrowed by the arbiter's choice (a); the pusherCmd RunE comment is unchanged, so F12 carries it.
  - id: F5
    status: resolved
    answer: Run defers the held release, set only while pushUntilLevel runs, so a panic unwinding through it frees the lock before spawnOrHost's recover runs.
  - id: F6
    status: withdrawn
    answer: Rebuttal accepted. NewDeps builds a new selfexec watcher per pusher (run.go:202), and newWatcher records the file at the executable's path as its start identity (selfexec.go:60), so only a pusher already running at the swap exits.
  - id: F7
    status: resolved
    answer: The package doc now opens with the background pusher and says Start and StartIfAhead start the verb or a goroutine of a hosting process.
  - id: F8
    status: resolved
    answer: The doc line now has the wording F8 asked for, but the behaviour it describes does not exist for the board; F13 raises that at the same line.
  - id: F9
    status: resolved
    answer: The rescue-alarm sentence is back in the pusher's Long help.
  - id: F10
    status: resolved
    answer: runPusherInProcess's doc now says its records, landing and hand-over pushes carry its gate, and that the board's push goes through the host's gate.
---

### [MEDIUM] The ruled reason for a stalled hosted holder is not written

**Location:** internal/runpusher/holder.go#noteTakeoverFailed

**Issue:** The arbiter ruled choice (a) on F1. It asks for a reason constant beside `reasonHolderNotEnded` that names a dobby restart as the way forward, written by `noteTakeoverFailed` when `endHolder` declined an `in_process` holder.
The range has no commit for it.
`noteTakeoverFailed` still writes `reasonHolderNotEnded` alone, and the takeover test's `AHostOfItsPushers` row pins that old reason.

### [LOW] The pusher verb's round-window comment is not reworded as ruled

**Location:** internal/loomcli/pusher.go#HostPushersInProcess

**Issue:** The arbiter ruled choice (a) on F4 and asked for the pusherCmd RunE comment above `gitrepo.SetPushRoundWindow` to be reworded.
It still says only a process serving this pusher alone sets the window, while `HostPushersInProcess` sets it for the whole dobby.

### [BLOCKING] Board pusher starts in the dobby still fork a process

**Location:** internal/boardengine/doc.go:667

**Issue:** `boardengine.SpawnSync` forks `lym loom pusher --board` with `exec.Command` and never goes through `runpusher`'s starter, so `HostInProcess` does not cover it.
The dobby reaches `SpawnSync` from its tick's board sync (`SyncBoard` in `internal/beamcli/dobbydeps.go`), from every event it records through `boardengine.RecordEvents`, and from passes through `tendercli`'s `syncBoardIfOwed`.
The doc line the F8 fix wrote, and the change description's claim that the dobby starts no pusher process at all, are therefore false.
The Goal's ask, that no `lym loom pusher` process starts from the dobby per round window, is met only for starts that go through `runpusher.Start`.
`fabricengine.SpawnDetachedPush` and `SpawnStatusPush` bypass the host the same way.
