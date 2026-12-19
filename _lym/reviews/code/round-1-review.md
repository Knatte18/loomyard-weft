---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:1116
    summary: The change description's account of what was not run omits TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, which the diff edits and no passing verify call ran
    fix: "In `## To check by hand` of `_lym/landing/summary.md`, add a bullet saying that `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose ratchet entry for `internal/battencli/wire.go` the diff lowers to 1689, was not run here, and that `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'` runs it."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/ownerset.go#pushOwnerCommit
    summary: When a pass is cancelled while it waits at the new PushRecorded entry admission, its owner, claim or registration commit stays local with no failed-push record and no pusher started
    fix: "In `pushOwnerCommit` (internal/boardengine/ownerset.go), when `pushOwnerAttempt` returns an error that wraps `context.Canceled` or `context.DeadlineExceeded`, call `SpawnSync(boardDir)` before returning `ownerPushError(err, claim)`, as the deferred-claim branch already does, and log a failed spawn at warn. The board's background pusher then carries the kept commit, and its own gate defers under a pause. `SpawnSync` is in the same package (internal/boardengine/spawn.go:30). The same path serves `commitBoardWriteAndPush`'s registration push, so it needs no separate change. Unverified: I did not read how `commitBoardWriteAndPush` reaches `pushOwnerCommit` after line 179 of registrysetter.go, so check that it does."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/battencli/arm.go:317
    summary: Moving gateNetworkCalls ahead of the start also moves the process gate of a pass in a process of its own, which the board entry licenses only for an in-process pass; a refused StartFirstPass in the beam process now leaves that process's gate on the refused slug
    fix: "Two choices. (a) Accept the wider move. The change description already names it as a design decision, and a hand pass's start pull and claim are now held as well. The parent records that acceptance, since the board entry asks for the earlier gate only for an in-process pass. (b) Narrow it: in `armAt`, call `gateNetworkCalls` early only when `c.inProcess != nil`, and restore the call at the top of `wire` for a pass in a process of its own. `internal/battencli/arm.go` is 1107 lines against its ratchet entry of 1107, and `wire.go` 1689 against 1689 (cmd/lym/filelength_test.go:28-29), so the fixer must trim as many lines in each file as it adds."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:1128
    summary: "The blast radius `board` names less than the diff can break: a wrong gate holds or fails a run's start, board sync, registration and records push, and the new PushRecorded admission reaches the fabric squash and the hub-config heal"
    fix: "In `## Merge danger` of `_lym/landing/summary.md`, change the line to `**Blast radius:** runs`."
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: internal/battencli/wire_seams_test.go:441
    summary: The renamed test's doc comment is garbled and does not say what it asserts
    fix: "Replace the line `// It asserts that a network call made after a pass in a process of its own gates its calls waits.` with `// It asserts that a network call waits once gateNetworkCalls has run on the receiver of a pass in a process of its own.`"
---

### [MEDIUM] The change description omits a changed test that was not run

**Location:** `_lym/landing/summary.md:1116`

**Issue:** The rubric's `## Changed tests left unrun` names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, which the diff changes by lowering the `wire.go` ratchet entry from 1691 to 1689.
`## To check by hand` names only `TestPassNetworkGate` among the tests not run.

### [LOW] A cancel at the push admission strands the owner commit locally

**Location:** `internal/boardengine/ownerset.go#pushOwnerCommit`

**Issue:** `Bolt.PushRecorded` now admits at entry through `opts.Context` (`internal/fabricengine/bolt.go:860-864`) and returns the context's error before `pushClassified` runs.
`SetOwners` has already committed at that point, through `PullThenCommitWritten`.
`pushOwnerCommit` returns `ownerPushError`, whose text says the commit was kept locally and not pushed (`internal/boardengine/ownerplan.go:243`).
No failed-push record is written, and no pusher starts, unlike the deferred-claim path's `SpawnSync`.
So the commit waits for some later board push.
It is reachable only when a pause holds the pass at the push and the pass is then cancelled, which is why the finding is LOW.

### [LOW] The earlier gate also moves the gate of a pass in a process of its own

**Location:** `internal/battencli/arm.go:317`

**Issue:** `gateNetworkCalls` calls `pauserecord.SetGateSlug` when `c.inProcess` is nil (`internal/battencli/inprocess.go:151-153`).
Called in `armAt` ahead of `refuseAtStart`, `claimStart` and `armSeed`, it now moves the installed gate of every pass in a process of its own before the start's owner check.
It also moves the gate on refusals that used to leave the gate unmoved.
One such caller is `StartFirstPass` (`internal/battencli/cli.go:877-879`), which beam creation runs inside its own process (`internal/beamcli/deps.go:89`).
The board entry's Idea asks for the earlier gate "for an in-process pass".
The code-correctness lens raised the same site as a correctness finding, and it is merged here.

### [LOW] The blast radius understates what can break

**Location:** `_lym/landing/summary.md:1128`

**Issue:** The diff changes when a batten pass's start, board sync, registration and records push wait or fail.
It also adds an admission to every `Bolt.PushRecorded` caller: the board squash, the hub-config heal, the clone board push and the shortname push.
`board` covers the board pushes but not the runs that break if the gate is wrong.

### [NIT] Garbled doc comment on the renamed gate test

**Location:** `internal/battencli/wire_seams_test.go:441`

**Issue:** The comment reads "It asserts that a network call made after a pass in a process of its own gates its calls waits.", which does not parse as a sentence.

## Rejected

- The docs claim "board pulls and writes" (docs/overview.md): the pass's own status writes go through `Board.SetRunStatus` → `boardCriticalSection`. That path commits locally and hands the push to the spawned board pusher, which carries its own installed gate. So no board write on the pass's goroutine goes out ungated, and the claim holds for the calls the pass makes. `Board.writePushed` and the hold writes run outside the pass: in the Land row's loom child, in the runpusher and in adopt.
- `passgate_integration_test.go`'s start-claim row stops at the first gated call, the owner seam's `Pull`. So it does not separately catch a lost context on the prime claim's or the Worktree-Create entry claim's `req.Context`. Both go through the one `hubOwnerSeams.Set` closure, and none of those cases broke before or guards data. Under the test-economy rule a missing per-case row is no finding. The registration, board sync and records push rows each reach their own path first, so each fails if its own context is dropped.
- The comments trimmed for the ratchet lost no information. In arm.go, the removed bootstrap sentence restated the refusal the remaining line and the error state, and the merged reconcile line keeps all three ordering constraints. In landingdeps.go, the merged line keeps the no-op claim. The rationale of the line removed from `wire` now lives in `gateNetworkCalls`'s doc and the new armAt comment.
- Lock admission: `coalescePush` and `PushRecorded` admit before any lock, a nested push under the board sync's admission passes on the same carried gate, and `retryBoltPush`'s own `Admit` precedes its locks. No path was found that waits at a pause while holding a lock other processes wait on.
- The door call `two-way` holds. The diff changes no record or board format, config meaning or deleted data, and pushes nothing new outward.
