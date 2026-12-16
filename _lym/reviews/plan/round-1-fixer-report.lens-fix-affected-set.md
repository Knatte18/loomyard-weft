```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the finding searches for F12, F2, F10, F11, F16, F18 and F20. Nothing of BLOCKING or MEDIUM severity turned up, and one LOW did.

- **F12 (`gatecli/doc.go`):**
  - It now appears only in card 8's Edit and card 10's Uses.
  - Card 10 follows card 8, so `uses-later-target` is not triggered.
  - The review's other cards no longer list it.
- **F2 (test isolation):** No plan text still says a test starts a farm server through the entry or `unshare`.
  - Card 1 and card 4 both keep `lymbin.StartFarm` for it.
  - Cards 7 and 12 use `ForcedCommand` only over `lym farm entry` for `port` and `forward`, or over `lym peer link`.
  - Neither starts a farm server.
- **F18/F20 (`ForwardDestination`, `DownReason`):**
  - `State.DownReason` sits in card 4's Edit and card 8's Edit, and is gone from card 6's Uses.
  - Card 7 drops the `awaitFarmForward` call.
  - Card 8 deletes `State.ForwardDestination`.
  - The other callers (`farm.go:189`, `pair.go:596`, `farmssh.go:378`) fall under functions that card 7 or 8 already edits.
- **F16 (the "installs and starts" search):** It finds `template.yaml:90`, `gateslot/config.go:114` and `lymbin/lymbin.go:2`. Card 4 covers all three.
- **F10/F11 (readers):**
  - The farm machine record is also read in `internal/gatecli/farmthrottle.go` by `pickFarmMachine`, `hubFarmMachines`, `pairedFarmMachine.listsHub` and `requestPairedBarRefreshes`. These are the `lym gate farm throttle` path, which card 8 states as an accepted gap, so no card change is needed.
  - `unlinkedHubPeers` is the only peercli copy of the `gate.farm.ssh` match rule. `peercli/verbs.go:104` checks the farm-user login for another purpose and is unaffected.

**LOW** — card 4, `Edit` list and the "start script" search: The search also finds the `internal/gatecli/pair.go:7` file header, "It also renders the start script the farm machine keeps".
- Card 4 deletes `renderFarmStartProgram`, `renderStartScript` and the other start-script helpers, so that header goes stale.
- Card 4 lists symbols in `pair.go` but not the file header.
- A card 4 line that says the `pair.go` header follows would fix it.

Tool calls:
1. grep of the plan files for `gatecli/doc.go`, test isolation and `unshare`, and `DownReason`/`ForwardDestination`; the context held only the pre-fix text.
2. grep of the repo for farm machine record readers and `ForwardDestination` callers; I needed the code's real call sites.
3. grep for `JoinFacts`/`JoinDue`, `unlinkedHubPeers`/`ParseDestination` and the "start script" / "installs and starts" texts; the context held no code search for these.
4. Listing of function names around `farmthrottle.go:155` and `:616`; I needed to know which readers those lines belong to.

I created no throwaway repositories.
