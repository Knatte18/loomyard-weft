# Card 14 — reed-area-boot

**Edit:**
- `internal/reedengine#Geometry`
- `internal/reedengine#Engine.ensureServerAndSessionLocked`
- `internal/reedengine#Engine.serverSpawnArgv`
- `internal/hubgeom#ReedGeometry`
- `cmd/lym#fileLengthRatchet`
- `plan:internal/areacli_test#TestArea`

**Extends:**
- `internal/reedengine/doc.go`
- `internal/hubgeom/doc.go`

**Uses:**
- `internal/areaengine#DialInside`
- `internal/areaengine#Proc.IsAreaHub`

**Intent:** reed's server spawn for an area hub (D3): through the supervisor's `boot` verb from inside, and never by starting tmux itself; from outside, through `lym area start`, which reed names rather than runs.

`reedengine.Geometry` gains a field `BootArea func() error`. Nil, its zero value, keeps today's spawn; every existing caller and test is unchanged.
In `Engine.ensureServerAndSessionLocked`'s spawn closure, when `BootArea` is set and no server answers on the hub's socket, the engine calls `BootArea` in place of starting tmux, then creates this worktree's session through the server `BootArea` started, as the closure's told-tmux branch does (the spawn argv from `new-session` on, run through `e.tmux`), and goes on as after a fresh boot (booted=true).
When the server already answers, the closure creates the session through the running server as today, which inside an area runs under the area's restriction.
`BootArea` asks for the server alone, never a worktree's session: the closure runs under the worktree's reed op lock, and a `boot` with a worktree would run `boot-session`, which takes that same lock (card 11), so the two would wait on each other.
`lifecycle.go` must not grow (`PATTERN-file-length`): the card moves `Engine.serverSpawnArgv` unchanged into a new file `spawnargv.go`, which pays for the added branch, and lowers `cmd/lym#fileLengthRatchet`'s `lifecycle.go` entry to the file's new count.

`hubgeom.ReedGeometry` sets `BootArea` when the hub is an area hub (`Proc.IsAreaHub` of its hub key, D2) or this process runs inside that hub's area (`HostProc().Self()` answering the hub's key):
inside, it asks the supervisor's `boot` with no worktree through `DialInside`, and a refusal or a failed connect is the boot's error, carrying `DialInside`'s way forward;
outside, it refuses, naming the way forward: `lym area start`, then `lym reed attach`, from a host shell.
The outside branch is a fail-loud wiring guard in `refusal-spec.md`'s sense: every host verb that reaches reed over an area hub is refused earlier by D7's checks (card 17) or diverted by attach (card 16), so it takes no reaching test.
`hubgeom` imports `areaengine`, never `areacli` (which imports `hubgeom`).
Bound: `BootArea` replaces only the cold-server spawn and adds no verb; inside it reaches only `boot` with no worktree, which starts the server the supervisor would start.

`TestArea` gains a subtest (D3): `lym reed up` from a pane, with the hub's server killed, boots it again through `boot` without hanging, creates the worktree's session, and the new server's panes carry the domain.

**ImpactSummary:** One struct field with a nil default, one branch in the ratchet-listed spawn path paid for by moving one method to a new file, and a hubgeom builder that sets the field for area hubs only.
