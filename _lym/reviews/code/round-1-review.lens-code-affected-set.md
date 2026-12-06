```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything outside the touched lines that the diff's changes reach.

**Per change, the affected set found**

1. **`hubgeom.RefuseHubDaemonFromNarrowedSession` and the refactored `RefuseSpawnOutsideArea`**
   - Callers: `creelcli/spawn.go:64` (wraps with `creel: `) and `hubgeom/dobbygeom.go:193`. Both are covered and return the error unchanged.
   - Tests: `areaboot_linux_test.go` asserts only `lym area init`, so it is unaffected. The new `areaboot_test.go` covers the refusal.
   - Docs: `hubgeom/doc.go` is updated. `areaengine/doc.go:62`, `areaengine/session.go:23-24` and `areacli/doc.go:75` still hold.
   - `docs/overview.md:1114` names only creel and dobby. Not covered: finding 2.
2. **`startFarmListener` refusal**
   - `run.go:211` prints the cause and runs the tiers locally. Covered.
   - `pair.go:261-262` (`lym gate farm pair`) and `farmssh.go:327-328` (`lym gate farm start`) wrap the refusal with a second way forward that contradicts it. Not covered: finding 4.
   - `docs/overview.md:1145` describes `farm pair` starting the listener and says nothing of the refusal. This is minor and is part of finding 2.
3. **`runpusher.start` narrowed gate**
   - Callers of `Start` and `StartIfAhead`: loomcli `wiring.go` and `landingdeps.go`; battencli `catchup.go`, `wire.go`, `land.go` and `commitstatus.go`; beamcli `dobbydeps.go` and `ownerarchive.go`. All get the gate, and none needs a change.
   - Other starters of the same pusher daemon bypass `runpusher.Start`: `boardengine/spawn.go:51` and `fabricengine/spawn.go:27`. Not covered: finding 1.
   - `pattern/PATTERN-pair-remote.md:23` is now inexact. Not covered: finding 3.
   - `runpusher/doc.go` is updated. `start_test.go` fake is updated.
4. **`peers` narrowed branches**
   - `peers_test.go:86` uses its own fake, so it is unaffected.
   - The `peers show` refusal path at `peers.go:210-212` appends a second way forward after the reason's own one. Not covered: finding 5.
   - No stencil or doc quotes the `unreadable` text. Covered.
5. **`PATTERN.md` closed-area line**
   - The directive declares no PATTERN changes, so there is no declared-change finding.
   - The line now claims "starts no hub-wide daemon", which finding 1 contradicts for the board and status pushers.
6. **Commit messages**
   - No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers.
   - The claim in bd71e43ab that "runpusher starts only the session's own pair's pusher" holds for `Start` only. See finding 1.

**Findings**

1. **MEDIUM, design.** Location: `internal/boardengine/spawn.go:51`, `internal/fabricengine/spawn.go:27`.
   - Two pusher spawn paths bypass the new narrowed gate in `runpusher.start`. `boardengine` runs the board pusher directly (`PusherCommand{Board: true}`). `fabricengine.SpawnDetachedPush` and `SpawnStatusPush` spawn a pair's or the prime's pusher.
   - From a narrowed session these can still start a pusher of another target in the narrowed domain. The board entry names "a background pusher of another target", and the PATTERN line, `runpusher/doc.go` and the commit message all claim this is closed.
   - Evidence: grep of `PusherCommand` gives `boardengine/spawn.go:51` and `fabricengine/spawn.go:78`, called from `SpawnDetachedPush` (`fabricengine/spawn.go:27`) and `statusPushRequest` (`:101`).
   - Whether the board pusher can work in the narrowed domain is unverified: the Bolt checkout is granted whole (`areaengine/session.go:117`). The handler should rule whether gating it matters. If it does not, the board-target refusal in `runpusher.start` is equally unneeded.
2. **LOW, consistency.** Location: `docs/overview.md:1114`.
   - "A creel or dobby daemon that finds none running is not started from a narrowed session" is now incomplete. It leaves out the farm listener refusal, the pusher start rule and the peers reason the diff adds.
   - Evidence: `docs/overview.md:1114`, and `:1145` for `farm pair` starting the listener.
3. **LOW, consistency.** Location: `pattern/PATTERN-pair-remote.md:23`.
   - "Every detached push spawn starts the pusher of its target, or leaves the commit to the one running" no longer holds. A narrowed session's start of another target now leaves the commit to the dobby's next tick, which may have no pusher running.
   - Evidence: `pattern/PATTERN-pair-remote.md:23`, `runpusher/start.go:124-126`.
4. **LOW, design.** Location: `internal/gatecli/pair.go:262`, `internal/gatecli/farmssh.go:328`.
   - Both verbs wrap the narrowed refusal as `start the farm listener: &lt;refusal&gt;; way forward: re-run the same command`. The refusal's own way forward (start it from the prime's or orch's session) is followed by a contradicting one: re-running from the same session refuses again.
   - The change description's claim that `lym gate farm pair` and `lym gate farm start` "refuse with the way forward" is therefore only half true.
   - `farm pair` also writes the token and `gate.farm.listen` before it reaches the refusal.
   - Evidence: `pair.go:261-262`, `farmssh.go:327-328`, `hubgeom/areaboot.go` refusal text.
5. **LOW, consistency.** Location: `internal/loomcli/peers.go:210-212`.
   - `peers show` wraps `peersNarrowedReason`, which already ends in its own way forward, as `read the … of …: &lt;reason&gt;; way forward: "lym loom peers" lists the in-flight peers`. The result is two ways forward, and the second points at a verb that from a narrowed session lists every peer as unreadable.
   - Evidence: `peers.go:210-212`, `peers.go:56-58` (the `peersNarrowedReason` const).

I created no throwaway repositories.

**Tool calls**
1. Grep of the repository for the narrowed refusal and its env key, plus a read of `pair.go:255-270`: to find docs and tests naming the refusal, and how `farm pair` handles a start failure.
2. Read of `areacli/doc.go`, plus searches for docs naming `loom peers` or `unreadable` and for peers tests: to find docs and tests reading the peers output.
3. Grep of `docs/overview.md` and the `pattern/` backgrounds for listener and pusher starts: to find rule documents describing the changed starts.
4. Reads of `overview.md:1106-1118` and `PATTERN-pair-remote.md:15-32`, plus a grep for `BoardTarget` and `LandingTarget` callers: to read the stale text and find the board and landing starters.
5. Read of the target selection in `loomcli/pusher.go`, plus a list of every importer of `runpusher`: to see whether pushers start outside `runpusher.Start`.
6. Grep for `PusherCommand` and the spawn functions in `fabricengine/spawn.go`: to find the pusher spawn paths that bypass the gate.
