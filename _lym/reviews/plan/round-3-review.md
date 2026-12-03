---
verdict: BLOCKING
prior:
  - id: F17
    status: open
    answer: "The fixer's reason rests on `creelcli.hubGeometry` stopping the outbound worker, but the worker never calls it: `outboundWorker.attempt` builds its geometry through `hubDirectory.Geometry` (`internal/creelengine/outbound.go:338`), whose outside-area branch answers a derived socket for a hub with no registry entry and for an unreadable registry (`internal/creelcli/hubdirectory.go:98-124`). `hubGeometry` has three callers, none a worker (`daemon.go:78`, `cli.go:217`, `goclient.go:74`). `Startable` then answers true in both cases (`hubdirectory.go:143-147`), so the card's new claim that the worker stops before `Startable` is false. The dropped `TestArea` subtest and `Tests:` paragraph are resolved; the wrong claim that replaced them is not."
  - id: F18
    status: resolved
    answer: "Card 22 now lists `internal/testkit/envkit#nilLegal` under Edit, names the field `OpenLayer *func(path string) (*os.File, error)` and states the row `ConfigDirs.OpenLayer`. `walkNil` reaches the field as the path `ConfigDirs.OpenLayer` of Kind Pointer (`envkit.go:946-955`, with `ConfigDirs.Local` at :124 as the precedent), so `FullEnv`'s nil field passes `TestFullEnv_FillsEverySeam`, `TestNilSeams_ReportsExactPaths` and the loomcli and battencli wiring tests."
findings:
  - id: F17c
    carries: F17
    severity: MEDIUM
    class: consistency
    location: _lym/plan/18-spawn-site-refusals.md:22
    summary: "Card 18 says `creelcli.hubGeometry` stops the outbound worker before `Startable` for an area hub with no registry entry or an unreadable registry, but the worker reaches `hubDirectory.Geometry`, which answers a derived geometry there, and `Startable` then answers true, so the refusal's real reaching input is named nowhere and the claim is false."
    fix: "In `_lym/plan/18-spawn-site-refusals.md` replace the sentence at line 22 that begins `the outbound worker's by` and ends `or the records cannot be opened;` with: `the outbound worker's, for a registry-listed area hub, by `hubDirectory.Startable`, which keeps its spawn nil (`internal/creelcli/hubdirectory.go:146-147`); the worker builds its geometry through `hubDirectory.Geometry`, never `creelcli.hubGeometry`, and that answers a derived socket and `Startable` answers true for an area hub no area-registry entry lists yet (its area file exists after `lym area init`, before `lym area start`) and when the records cannot be opened, so the refusal is reached there and saves the pointless spawn;`. Keep the rest of the paragraph (the client paths by `RootCheck`, the child meeting `RootCheck` and `GuardPath`). Change line 20 from `a fail-loud wiring guard like `DobbyStart`'s, and takes no reaching test` to `reached only by that input, and takes no reaching test`. In `_lym/plan/00-overview.md`'s `### Decision: tests`, replace the clause `a fail-loud wiring guard behind `hubDirectory.Startable`, host creel's registry-only geometry of an area hub (card 22) and D7's refusal, with no reaching test` with `a guard behind `hubDirectory.Startable` that another hub's outbound worker reaches only for an area hub no registry entry lists yet, with no reaching test`. The edit changes prose only and no target, so `lym loom validate-plan --overlay` has nothing to check. Unverified: the Startable row at `hubdirectory_test.go:176` that the card cites, not read this round."
  - id: F19
    severity: BLOCKING
    class: scope
    location: _lym/plan/22-area-slack-records.md:82
    summary: "Card 22 routes `wakeLoop.watch`'s open of the forwarding file's directory through `OpenBeneath` but not the `os.MkdirAll` of that directory (`internal/slackengine/relay.go:586`), a host-side write under the hub root that follows a link an agent planted, which D3 forbids (`writes there only where a decision names the file`); the watch itself takes a path string (`fswatch.Watch` calls `fsnotify.Add(dir)`) and so also follows a link, and the card names no way to hand it a descriptor."
    fix: "In `_lym/plan/22-area-slack-records.md` replace the clause at line 82, `wakeLoop.watch opens the forwarding file's directory for its watch the same way.`, with: `for an area hub, wakeLoop.watch creates no directory, since the in-area `WriteForwarding` already makes the forwarding file's directory (`internal/slackengine/forwarding.go:56`), and opens that directory only through `areaengine.OpenBeneath` on the hub root with `O_RDONLY|O_DIRECTORY`, holds the descriptor for the watch's life and passes `watchOpen` its `/proc/self/fd/<n>` path, since `fswatch.Watch` takes a path; a missing or linked directory makes `watch` return the error, and `run` then polls with `diskCheck` as it does when a watch cannot open (`relay.go:531-535`). The `os.MkdirAll` at the inbox (`relay.go:525`) stays, since the inbox lies in the area state directory.` No target changes: `internal/slackengine#wakeLoop.watch` is already under Edit, and `areaengine#OpenBeneath` under Uses, so `lym loom validate-plan --overlay` has nothing to check. Unverified: that fsnotify's `Add` on a `/proc/self/fd/<n>` path delivers events for the directory's entries, which I did not run; if the implementer finds it does not, the area branch watches nothing and polls through `diskCheck`, which the same card already leaves as the fallback."
---

### [MEDIUM] Card 18's account of what stops the creel outbound worker is false

**Location:** `_lym/plan/18-spawn-site-refusals.md:22`

**Issue:** Carried from F17. The `TestArea` subtest and the `Tests:` paragraph are gone, as asked.
The card now says `creelcli.hubGeometry` makes the worker stop before `Startable` when no registry entry lists the hub or the records cannot be opened.
`outboundWorker.attempt` calls `hubs.Geometry` on the `HubDirectory` (`internal/creelengine/outbound.go:338`), which is `hubDirectory.Geometry`.
That method calls `recorded`, which returns no error for a missing entry outside an area or for a registry error (`hubdirectory.go:98-112`), and then derives the socket with `hubgeom.CreelGeometry` (`:123`).
`hubGeometry`, which card 22 narrows, is called only from `daemon.go:78`, `cli.go:217` and `goclient.go:74`.
`Startable` then answers true for a hub with no entry and for an unreadable registry (`:143-147`), so `attempt` builds a non-nil spawn and `spawnDaemon` runs.
The refusal has a reaching input, an area hub whose area file exists and which no registry entry lists yet, and the card names a different one that does not reach it.
The overview's `### Decision: tests` repeats the false clause.

### [BLOCKING] Card 22 leaves the relay's `os.MkdirAll` of the forwarding directory a host write through links

**Location:** `_lym/plan/22-area-slack-records.md:82`

**Issue:** `wakeLoop.watch` runs `os.MkdirAll(filepath.Dir(w.geom.ForwardingPath), privateDirMode)` before it opens the watch (`internal/slackengine/relay.go:586`).
`ForwardingPath` lies under `fabriclayout.HubScratchDir(hub)` (`internal/hubgeom/slackgeom.go:63,76`), inside the hub, and card 22 keeps the forwarding file there.
The relay runs outside the area, so `MkdirAll` follows any link an agent planted at or above that directory and creates a directory outside the hub.
D3 limits a host-side process to opening under the hub root through `openat2` with `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH`, and to writing there only where a decision names the file; no decision names this directory.
The card's sentence says only that `watch` opens the directory "the same way", which covers neither the mkdir nor the watch's own path: `watchOpen` is `fswatch.Watch(dir string, ...)`, and `fsnotify`'s `Add(dir)` follows a link at that path.
So an implementer following the card keeps the mkdir and the path-based watch, and D3's rule and the D12 criterion on a planted link are not carried for this site.
The sibling sites hold: the inbox at `relay.go:525` lies in the area state directory, and the relay's other reads of the forwarding file are in the card's list.

## Rejected

- Card 15, `scopeCPUWeight` (`internal/proc/memorycap_linux.go:38`) is a `const` string `"1"`, and a string constant cannot be derived from the `uint64` constant `LowCPUWeight`: the derivation needs `strconv.FormatUint` in a `var` or at the use in `scopeArgs` (`:149`).
  No card edits that symbol: card 15 lists no `internal/proc` Edit target, and card 9 edits only `capProcessMemoryPlatform`, `runMemoryCappedPlatform` and `runScopedPlatform`.
  The gap is real, a missing Edit target such as `internal/proc#scopeCPUWeight`, and probably `internal/proc#scopeArgs`.
  Not raised: card 15 is not among the files the changes file lists, and a new finding of this incremental round must be BLOCKING and sit in a listed file.
  The gap is worth a follow-up fix in a later round, or a board note.
- Card 22's `envkit` change is complete for the `Dirs` field, and no other seam walker reflects over `configengine.Dirs`: `NilSeams` takes only `shedrecipe.Env`, and its callers are `internal/loomcli`, `internal/battencli` and `envkit`'s own test.
