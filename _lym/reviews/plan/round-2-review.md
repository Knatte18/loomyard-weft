---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "Card 23 edits `SuperviseConfig` and `superviseCmd` and states the three funcs areacli wires; `go list -deps` shows areaengine's closure (reedengine, proc, lymcwd, logger, state, runproc) holds neither slackengine, hubgeom nor creelengine, so no cycle."
  - id: F2
    status: resolved
    answer: "Card 1 creates `Root.NewRun`, and cards 11 and 12 name it; the existing `Dir` in `internal/lymtemp/lymtemp.go` already keeps a run for the process's life the same way."
  - id: F3
    status: resolved
    answer: "Every caller of `RequireConfigured`, `RelayLive`, `ReadPresence`, `WritePresence` and `ReadCredentials` outside the relay maps to a function in card 23's Edit list or to `setup`, which card 22 refuses inside."
  - id: F4
    status: resolved
    answer: "`slackengine.LoadConfig` stays on `configengine.LoadOrTemplate`, and the opener sits on `Dirs`, which keeps `PATTERN-config-layers` whole; the seam-test fallout of the new field is a new finding."
  - id: F5
    status: resolved
    answer: "Card 17's `RootCheck` applies the area-root cwd refusal only when `HostProc().Self()` finds the process outside every area, and card 17 adds the `TestArea` subtest."
  - id: F6
    status: resolved
    answer: "Each `ReadForwarding`, `ForwardingOn` and `ForwardingPath` use in `internal/slackengine` maps to an enclosing function in card 22's Edit list, `starter.ensure` aside, which card 23 routes through the verb."
  - id: F7
    status: open
    answer: "The fix rests on a false fact: `hubDirectory.Startable` (`internal/creelcli/hubdirectory.go:139`) keeps the outbound worker's `spawn` nil for a registry-listed area hub (`internal/creelengine/outbound.go:345`), so a post from a hub without an area never reaches `spawnDaemon`. Carried as F17."
  - id: F8
    status: resolved
    answer: "Card 17 lists `Claude.recordedHubAccountDirs` under Edit and names the search."
  - id: F9
    status: resolved
    answer: "`runAreaCapped` returns `(killed, treeKilled bool, err error)`, matching `runMemoryCappedPlatform` at `internal/proc/memorycap_linux.go:161`."
  - id: F10
    status: resolved
    answer: "Card 22 lists `creelcli#daemonAnswers` and extends the creel paragraph."
  - id: F11
    status: resolved
    answer: "The overview's import-direction decision now sends `githubclient` and `battenshed` through seams."
  - id: F12
    status: resolved
    answer: "Card 15 creates `proc#LowCPUWeight`, and the plan gate admits it."
  - id: F13
    status: resolved
    answer: "Card 17 now says host creel's geometry of an area hub comes from its area-registry entry (card 22)."
  - id: F14
    status: resolved
    answer: "Card 26 and card 22 carry the `EndProcess` bullet and the interactive-handoff exception."
  - id: F15
    status: resolved
    answer: "Card 23 drops the `RootCheck` exemption, and card 17's exempt list no longer names `lym slack relay`."
  - id: F16
    status: resolved
    answer: "Card 1's `TestOpenRoot` rows are the fresh area root and the `NewRun` row; the link and mode rows are gone."
findings:
  - id: F17
    severity: MEDIUM
    class: consistency
    location: _lym/plan/18-spawn-site-refusals.md:21
    carries: F7
    summary: "Card 18 says another hub's outbound worker reaches `spawnDaemon` for an area hub whose daemon is down, but `hubDirectory.Startable` (`internal/creelcli/hubdirectory.go:139-148`) already leaves the worker's `spawn` nil for a registry-listed area hub (`internal/creelengine/outbound.go:345`), so the named input never reaches the refusal and the planned `TestArea` subtest passes without it."
    fix: "In card 18 rewrite the two sentences from 'It is a correctness halt reached by another hub's outbound worker' through 'outside the area.' (lines 21-22) as: `spawnDaemon`'s refusal is a backstop to `hubDirectory.Startable`, which keeps the outbound worker's spawn nil for an area hub and is pinned by `TestHubDirectory`'s Startable row (`internal/creelcli/hubdirectory_test.go:176`); it is reached where `Startable` answers true for an area hub, that is when the hub's area file exists and no area-registry entry lists it yet (between `lym area init` and `lym area start`, once card 17's `Records.Live` leaves its machine-record entry out) or when the per-user state directory cannot be opened; a daemon started there would meet `RootCheck` and `GuardPath` (card 17) in the child, since `spawnDaemon` sets the child's directory to the hub, so the refusal saves the pointless spawn. Delete the `Tests:` paragraph and drop `plan:internal/areacli_test#TestArea` from **Edit:**, because the case that subtest drives is already stopped by `Startable` and its existing row. In `00-overview.md`'s `### Decision: tests` replace the clause 'the creel daemon's spawn refusal (card 18) is reached by another hub's outbound worker and takes a `TestArea` subtest' with 'the creel daemon's spawn refusal (card 18) backstops `hubDirectory.Startable` and takes no reaching test'. Dropping the `TestArea` Edit line passed `lym loom validate-plan --overlay` together with the F18 fix; the overview prose edit was not overlaid, since it is no target change. Both choices stay open to the fixer: keep the refusal as a backstop (above), or drop it and `creelcli#spawnDaemon` from the card."
  - id: F18
    severity: BLOCKING
    class: scope
    location: _lym/plan/22-area-slack-records.md:92
    summary: "Card 22 adds an opener field to `configengine.Dirs` and says the seam tests 'name the opener as a seam that is legal when nil', but no target does it: `envkit.NilSeams` reports every nil pointer under `shedrecipe.Env.ConfigDirs` that `nilLegal` (`internal/testkit/envkit/envkit.go:66`, `ConfigDirs.Local` at :124) does not list, and `FullEnv` leaves the new field nil (:459), so `TestFullEnv_FillsEverySeam`, `TestNilSeams_SkipsNilLegalPaths`, `TestNilSeams_ReportsExactPaths` and the wiring tests in loomcli and battencli fail at card 22's gate."
    fix: "In card 22 add `internal/testkit/envkit#nilLegal` under **Edit:** (after `internal/configengine#readLayer`), name the new `Dirs` field and its type in the Intent as a pointer field like `Local`, and state that `nilLegal` gains the row `ConfigDirs.<that field>`, the dotted path `NilSeams` reports for it, so the line 'The seam tests that reflect over `Dirs` name the opener as a seam that is legal when nil' has a target that makes it true. Keep the envkit and wiring tests under **Uses:**. The `nilLegal` Edit line passed `lym loom validate-plan --overlay`, together with the F17 target change. Unverified: the field name, which the card leaves to the implementer; the `nilLegal` row must use whatever name the card fixes."
---

### [MEDIUM] Card 18's reachability claim for the creel spawn refusal is disproved by `Startable`

**Location:** `_lym/plan/18-spawn-site-refusals.md:21`

**Issue:** The round-1 finding F7 proposed that a host creel daemon of a hub without an area reaches `spawnDaemon` through `hubDirectory.Spawn`.
`outboundWorker.attempt` builds its `spawn` func only when `hubs.Startable(w.hubPath)` holds (`internal/creelengine/outbound.go:345`),
and `Startable` answers false for an entry the area registry lists as an area hub (`internal/creelcli/hubdirectory.go:147`, row 'outside, an area hub' at `internal/creelcli/hubdirectory_test.go:196`).
D3's rule that a hub without an area never starts an area hub's daemon is therefore already kept by the creel part.
The card's rationale, and its `TestArea` subtest, rest on the disproved path.
The refusal still has reaching inputs: an area file with no registry entry yet, and an unreadable state directory, where `Startable` answers true.

### [BLOCKING] Card 22's new `Dirs` field breaks the seam tests with no target that repairs them

**Location:** `_lym/plan/22-area-slack-records.md:92`

**Issue:** `walkNil` in `internal/testkit/envkit/envkit.go` reports each nil func, interface, pointer and map under every struct of `shedrecipe.Env`, `ConfigDirs` included.
`Dirs.Local` passes only because `nilLegal` lists `ConfigDirs.Local`.
The opener card 22 adds to `Dirs` is a nil pointer in `FullEnv` and in every production wiring, so the tests that call `NilSeams` (`internal/testkit/envkit/envkit_test.go:68`, `:160`, `:214`, `internal/loomcli/wiring_seams_test.go:237`, `internal/loomcli/wiring_darn_test.go:109`, `internal/loomcli/wiring_beam_test.go:78`, `internal/battencli/wire_seams_test.go:333`) report it and fail.
The card lists those tests under **Uses:** only, so no target edits `nilLegal`, the one place that fixes it, and the card's gate cannot pass as planned.

## Rejected

- `slackCLI.status` also reads `slackengine.Connected` (the socket lock under lym's credential directory), which card 23 does not name among the verb's answers; the card says status reads no relay or token file, so this is left to the implementer, and no BLOCKING defect follows.
- `wakeLoop.watch` calls `os.MkdirAll` on the forwarding file's directory (`internal/slackengine/relay.go:586`), a relay write under the hub root through links, where card 22 only moves the watch's open; below BLOCKING in an incremental round.
- Card 15 says `scopeCPUWeight` is derived from `LowCPUWeight`, but its Edit list names no `proc` symbol for that change; a string constant cannot derive from a `uint64` constant, so the change lands in `scopeArgs` or turns the constant into a variable; below BLOCKING in an incremental round.
