---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/tendercli/deps.go#PushPair
    summary: The narrowed-session pusher rule lives only in runpusher's start, while tender's PushPair and PushPrimeRecords spawn another pair's or the prime's pusher through fabricengine with no such check, so a narrowed session can still start a pusher of another target in its own domain.
    fix: "In internal/tendercli/deps.go, where the deps are built (PushPair at about line 141 and PushPrimeRecords at about line 145), read hubgeom.NarrowedSession() (tendercli already imports hubgeom for ParentOf). In PushPair, return nil without spawning when narrowed and slug differs from the session's slug; in PushPrimeRecords, return nil without spawning when narrowed. The dobby's tick then starts those pushers, as runpusher/doc.go states. Leave fabricengine untouched, since PATTERN-fabric-boundary bars it from importing hubgeom. Unverified: whether an agent's settings let a narrowed task session run `lym tender resume` or `revive`; the verbs resolve from any worktree of the hub (tendercli/doc.go), so the guard holds either way."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/areaboot_test.go#TestNarrowedSession
    summary: No test calls RefuseSpawnOutsideArea from a narrowed session, so losing the call to RefuseHubDaemonFromNarrowedSession in it, which keeps the creel and dobby daemons out of one pair's domain, would pass every test.
    fix: "In TestNarrowedSession, for rows with wantNarrowed true, also assert that RefuseSpawnOutsideArea(t.TempDir()) returns an error that contains \"way forward:\". The narrowed check runs before any area read, so no hub fixture is needed. Leave the NoMark row without this assertion, since there RefuseSpawnOutsideArea reads the area switch under the user config dirs, which this test does not redirect."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/pair.go#runFarmPair
    summary: "`lym gate farm pair` and `lym gate farm start` wrap the narrowed refusal as \"start the farm listener: <refusal>; way forward: re-run the same command\", so the message ends with a second way forward that refuses again, and farm pair writes the token and gate.farm.listen before it gets there."
    fix: "In internal/gatecli/pair.go runFarmPair, right after the seams defaults and before resolveHub, add: if err := hubgeom.RefuseHubDaemonFromNarrowedSession(\"farm listener\"); err != nil { return refuse(\"%v\", err) }. In internal/gatecli/farmssh.go, in the `lym gate farm start` verb's body, before its startFarmOverSSH call (about line 463), add the same check and return its own refuse(\"%v\", err). Keep the check in startFarmListener for the gate call's path in run.go."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1114
    summary: The area section still says only that a creel or dobby daemon is not started from a narrowed session. It leaves out the farm listener refusal and the rule that such a session starts only its own pair's pusher.
    fix: "Replace the line at docs/overview.md:1114 with: \"A narrowed session starts no hub-wide daemon, which would get the narrowed domain: a creel, dobby or farm listener start refuses, and of the background pushers it starts only its own pair's, leaving the rest to the dobby's tick.\""
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:23
    summary: The background says every detached push spawn starts its target's pusher or leaves the commit to the one running, but a start from a narrowed session for another target now leaves it to the dobby's next tick.
    fix: "After the line at pattern/PATTERN-pair-remote.md:23, add the line: \"  A start from an area session narrowed to one pair starts only that pair's pusher, and leaves every other target to the dobby's next tick.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: PATTERN.md:64
    summary: The closed-area entry now says a narrowed task session starts no hub-wide daemon, but every board write from such a session still starts the board pusher through boardengine.SpawnSync, which runpusher's start refuses for the same target.
    fix: "Reword the added clause of the PATTERN-closed-area line in PATTERN.md from \"and starts no hub-wide daemon\" to \"and starts no hub-wide daemon that needs more than its pair and the Bolt checkout\". The board pusher needs only the Bolt checkout, its git dir and the remote-refs lock in that git dir (gitrepo/remoterefslock.go), all of which the narrowed ruleset grants (areaengine/session.go SessionRuleset). Leave boardengine.SpawnSync as it is."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/loomcli/peers.go#hubPeersDeps
    summary: "`lym loom peers show` from a narrowed session prints the narrowed reason with its own way forward, then a second one pointing at `lym loom peers`, which from that session lists every peer as unreadable."
    fix: "In internal/loomcli/peers.go, add var errPeersNarrowed = errors.New(peersNarrowedReason) beside the const, and have hubPeersDeps.readRecord return errPeersNarrowed. In the show verb, at the readRecord error check (about line 211), when errors.Is(err, errPeersNarrowed), return the refusal with the reason alone, without the trailing \"way forward: \" + peersWayList."
---

### [MEDIUM] Tender's push spawns bypass the narrowed-session pusher rule

**Location:** `internal/tendercli/deps.go#PushPair`

**Issue:** The board entry asks that a narrowed session start no background pusher of another target.
The diff enforces this only in `runpusher`'s `start`.
`lym tender` builds `PushPair` from `fabricengine.SpawnPairPush` for every slug it serves, and `PushPrimeRecords` from `fabricengine.SpawnStatusPush(prime, "")`.
Neither path goes through `runpusher.Start`.
`tendercli/doc.go` says the verbs run from any worktree of the hub, so from a narrowed task session they would start another pair's or the prime's pusher inside that session's domain, which reaches neither.
The commit message and `runpusher/doc.go` say a narrowed session starts only its own pair's pusher; this path contradicts them.
The fork also named `fabricengine.SpawnStatusPush` from `fabriccli` and `anchorchange`.
From a task pair those resolve to the pair's own sides, so they stay in the session's domain and are not part of this finding.

### [MEDIUM] No test pins the narrowed refusal inside RefuseSpawnOutsideArea

**Location:** `internal/hubgeom/areaboot_test.go#TestNarrowedSession`

**Issue:** The creel and dobby daemon spawns refuse a narrowed session only because `RefuseSpawnOutsideArea` calls `RefuseHubDaemonFromNarrowedSession` first.
A creel daemon started in a narrowed domain breaks delivery to every pane until the hub restarts.
`TestNarrowedSession` calls the refusal function directly, and `areaboot_linux_test.go` calls `RefuseSpawnOutsideArea` only without the mark.
A refactor that drops the call passes every test.

### [LOW] Farm pair and farm start print a second way forward that contradicts the refusal

**Location:** `internal/gatecli/pair.go#runFarmPair`

**Issue:** `pair.go:261-262` and `farmssh.go:327-328` append "way forward: re-run the same command" to whatever `startFarmListener` returns.
From a narrowed session, re-running refuses again.
`runFarmPair` also writes the farm token and `gate.farm.listen` before it reaches the listener start.
The change description says these verbs "refuse with the way forward", and the message carries two ways forward that disagree.

### [LOW] docs/overview.md's area section names only creel and dobby

**Location:** `docs/overview.md:1114`

**Issue:** The doc describes a narrowed session's limits, but it still names only the creel and dobby refusal.
It does not mention the farm listener refusal or the pusher rule this diff adds.

### [LOW] PATTERN-pair-remote background no longer holds for a narrowed session's start

**Location:** `pattern/PATTERN-pair-remote.md:23`

**Issue:** "Every detached push spawn starts the pusher of its target, or leaves the commit to the one running" is now false.
A start from a narrowed session for another target leaves the commit to the dobby's next tick, and no pusher may be running when it does.

### [LOW] The closed-area entry claims no hub-wide daemon starts, yet the board pusher does

**Location:** `PATTERN.md:64`

**Issue:** `boardengine.SpawnSync` starts the board pusher on every board write (`boardengine/events.go:173`, `ownerset.go:433`), from a narrowed session too.
That pusher serves the whole hub's board.
It works in the narrowed domain because that domain grants the whole Bolt checkout and its git dir.
So the entry's "starts no hub-wide daemon" overstates what the code enforces, and `runpusher`'s refusal of the board target is stricter than the spawn every board write makes.

### [NIT] peers show prints two ways forward from a narrowed session

**Location:** `internal/loomcli/peers.go#hubPeersDeps`

**Issue:** The show verb wraps the `readRecord` error as `read the … of …: <reason>; way forward: "lym loom peers" lists the in-flight peers`.
The reason already ends in its own way forward.
The second one sends the reader to a verb that, from this session, lists every peer as unreadable.

## Rejected

- Fork finding that `fabricengine.SpawnStatusPush` and `SpawnDetachedPush` bypass the gate in general: from a task pair they spawn the pair's own pusher (`fabricengine/spawn.go` `pushSpawnCommand`, `fabriccli/spawn.go`), which the narrowed domain grants. Only tender's calls for another pair and for the prime leave the domain, and F1 keeps that part.
- The NarrowedSession empty slug for a strand name that does not parse: `areaengine.NarrowsToPair` refuses such a name before any session narrows, so the case cannot happen, and starting no pusher there is the documented outcome.
- Merge danger: the diff changes no record or board format, no config meaning, deletes no data and pushes nothing outward, so `two-way` holds. `area` covers what the diff can break.
- Scope: the code-scope fork traced every change to a goal point and found no gap. The refusal is applied consistently to every daemon the entry lists.
