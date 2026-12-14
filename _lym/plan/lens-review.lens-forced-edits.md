```yaml
lens: forced-edits
outcome: reported
```

Forced-edits lens: I checked what each card's change forces outside the members it lists.

- **BLOCKING** — Card 3 (`updater` gains the release store) and card 4 (`updater.swap` and `begin` consult it): the hand-built updaters in the tests get no store, and no card lists them.
  - `updaterIn` (`internal/farmserve/update_test.go:58-72`) builds `&updater{opts, sched, machine, ctx, restart…}`, and so does the literal at `internal/farmserve/update_test.go:133`. Neither sets the new store field.
  - Card 4's `swap` asks `releaseStore.running` before it keeps the previous binary, and card 3's `connected` asks `keepsPrevious`.
  - `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (tier1) reaches `swap` through `updaterIn` and would dereference a nil store. So would the other `updaterIn` tests that reach `swap` or `connected`.
  - Neither card lists `internal/farmserve#updaterIn`, and neither says what a nil store means.
- **MEDIUM** — Cards 2 and 6 change the behaviour `docs/overview.md` describes, and no card lists it.
  - `docs/overview.md:1300-1303` says the start script runs the installed `lym` and otherwise fetches it.
  - It also says "At each connection the listener sends a farm of another build the hub's own `lym`, and the farm puts it in place…".
  - Card 2 removes that send, card 6 stops the fetch while the farm holds a release, and card 8 edits only `docs/gate-farm.md`.
- **MEDIUM** — Cards 6 and 7 leave `lym gate farm start`'s package doc wrong, and it lives in `internal/gatecli/farmdoc.go`, not `doc.go`.
  - `internal/gatecli/farmdoc.go:66-74` states the start script's fetch rule: "It first fetches the hub's server when the installed one is of another build…".
  - `internal/gatecli/farmdoc.go:83-95` describes `lym gate farm start` without `--repin`.
  - Card 6 lists only `internal/gatecli/doc.go`, under Uses. Card 7 claims "`internal/gatecli/doc.go` … stay[s] true, since neither describes `lym gate farm start`'s flags", but `farmdoc.go` does describe that verb.
  - `internal/gatecli/farmdoc.go` belongs on card 6 for the script rule and on card 7 for the flag.
- **LOW** — Card 2's listener change leaves comments that still say the listener sends its `lym` to a farm of another build:
  - `internal/farmlisten/provision.go:141`, the `hub.provision` doc: "A farm of another build is sent this hub's farm server binary instead." Card 2 lists it only under Uses.
  - `internal/farmlisten/run.go:52-54`, the `Options.FarmBinary` doc: "A farm whose Hello names another build id is sent it."
  - `internal/gatecli/farm.go`, the warning near line 396: "the farm is not brought up to this build".
  - Card 2 lists none of `internal/farmlisten#Options`, `internal/gatecli#runFarmListen` or the `hub.provision` doc.
- **LOW** — Card 4 makes the farm refuse every `UpdateRequest` of another build, which leaves these docs stale, and no card lists them:
  - `internal/farmserve/serve.go:60`, the `Options.BuildID` doc: "A caller whose build id differs updates the server."
  - `internal/farmserve/serve.go:153-157`, the `Run` doc: "A caller of another build may update the server…".
  - The header comment of `internal/farmserve/update.go:1-3`: "A caller of another build sends its farm server binary…".
  - The `cmd/lym#runFarm` doc: "A caller of another build updates it. The server probes the caller's binary…". Card 6 edits `runFarm` only to add the refuse mode and does not say to rewrite this paragraph.
- **LOW** — Card 2 adds a `BuildDown` case to `State.DownReason`, but card 2's own test reaches it only through the live listener.
  - The table test of the switch's order, `TestDownReason` (`internal/farmlisten/state_test.go:18-56`), has a `ReleaseDown` row (line 25) and none for the new case.
  - No card lists `internal/farmlisten_test#TestDownReason`. This is only a forced edit if the case order is to stay pinned there.

Tool calls I made beyond my context:
1. A grep for the old update-path wording and frame-type references, to find comments and tests that state the behaviour the cards change.
2. A `lym quarry resolve` over the cards' glyphs. Its output was swamped by the matches' JSON bodies, so I could not see each status.
3. Another `lym quarry resolve` through `jq`, plus greps for the tests that call `requestUpdate`, `runFarmStart`'s callers, `farmkit.ShortPaths` and the `//lym:seam` markers, for the callers and registrations a re-sign or a new type forces. The `jq` filter printed no line, so I could not confirm whether every glyph resolves.
4. A read of `internal/gatecli/farmdoc.go:58-95`, `docs/overview.md:1296-1312` and the updater builders in the tests, plus a grep for `DownReason` tests, to confirm the doc text and the nil-store sites above.
