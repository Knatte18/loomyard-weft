```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach lens over the 18-card plan, read-only.

**1. BLOCKING — card 14 against card 12's `servedLanguages` guard.**
- The wiring panic is reached by planned tests.
- Card 12 makes `servedLanguages` panic when no `UseLanguages` call came first. It names two callers, `runFarm` and `farmserve`'s own `TestMain`; card 13 moves the production call into `RunMode`.
- Card 14's `ownuser_integration_linux_test.go` calls `farmserve.Run` directly in `internal/farmlive`'s test process. That process goes through neither caller. Card 14 describes the package's `testmain_test.go` only as "the hermetic entry point" and never hands languages in.
- The path is always taken: `serveHeld` calls `holdToolchainParent` (`internal/farmserve/serve.go`, `defer holdToolchainParent(opts.ToolchainParent)()`). With a fresh toolchain parent that calls `removeToolchainStaging`, which ranges `servedLanguages()` (`internal/farmserve/provision.go:388`).
- Both own-user flow tests therefore panic, and so does the first start that stores the pairing.
- Fix: card 14's `TestMain` calls `farmserve.UseLanguages(gateslot.FarmFacts(langtable.Shipped()))`. Its options also need the `TempDir` and `Floors` that card 12 adds.

**2. MEDIUM — card 9, `Channel.Receive` and `Open`.**
- A claimed frame can arrive on a link whose `Open` was never called, and the card does not say what happens then.
- `Open` runs only for a farm of this protocol version that is sent no update. `ProvisionChannel` claims `FrameProvisionState`.
- A farm that is pushed a release, or refuses one, answers with that same frame: `internal/farmserve/connection.go:442` sends `ProvisionState{Down: cause}`. `hub.update` has returned true for that link (`internal/farmlisten/update.go`), so `Open` is skipped.
- The frame can also arrive before `Open`'s goroutine has run.
- Card 9 says only that `Receive` is called "with each frame of those types". It does not say that `Receive` gets the `HeldLink`, or that it runs without `Open`. A channel that keeps the link from `Open` would drop the down cause or use a nil link.
- `TestUpdate` waits for exactly such a cause: "the farm takes this machine's release 2 once its active runs end" (`internal/farmserve/update_integration_linux_test.go`).
- Fix: state that `Receive` takes the `HeldLink` and may be called with no `Open` before it.

**3. LOW — card 17, `sshdSkip`'s in-farm branch cannot be reached.**
- The card has `sshdSkip` answer `skipped inside a farm run: …` for a missing subordinate range or `no_new_privs` inside a farm run.
- Its one planned caller is `TestAPeersLoginIsHeldToItsForcedCommandAndPorts`, through `StartSSHD`. The card says that test "skips inside a farm run as the other namespace tests do". Those call `farmkit.SkipInsideFarmRun` before anything else, as in `TestRunnerNamespacesAndMounts` (`internal/farmserve/namespace_integration_linux_test.go:71`).
- So inside a farm run `sshdSkip` never runs.
- The declared signature, `sshdSkip(lookPath, hasIDs bool)`, also has no input for the farm run or for `no_new_privs`.
- Fix: drop the test's blanket skip, or drop the branch.

**4. LOW — card 18, the layer guard leaves an indirect path open.**
- `TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` judges the direct imports of listed network-layer packages and exempts `internal/` from both lists.
- A `lymnet/internal/*` package that imports a farm-layer package passes. Every network-layer package may import that internal package, so the network layer then reaches the farm layer unseen.
- `lymnet/farmlisten` and `lymnet/peerengine` do import `lymnet/internal/*`.
- Fix: also fail a production file under `lymnet/internal/` that imports a farm-layer package.

**Guards, reachable or not**

| Card | Guard | Reachable |
|---|---|---|
| 3 | `TryAcquireShared` and `AcquireWithin` answer false | yes |
| 4 | a garbage pack is an error | yes |
| 8 | `TestFarmRunRoute`'s allowed list and its stale entries | yes |
| 9 | duplicate channel name or frame type | wiring guard, only by a coding error |
| 9 | a frame that no channel claims is dropped | yes |
| 11 | unknown role name exits 2 | yes |
| 11 | stand-in refuses a guard or a prebuild | yes |
| 11 | testkit scan's starter findings | yes |
| 12 | `servedLanguages` panic | yes, wrongly: finding 1 |
| 12 | `ToolFloors` failure | yes |
| 12 | run slot lock already held | only if two runners share one run directory |
| 13 | unknown mode exits 2 | yes |
| 17 | `sshdSkip` for a missing program or range, outside a farm run | yes |
| 17 | `sshdSkip` inside a farm run | no: finding 3 |
| 18 | import of lym, unlisted package, empty listed directory | yes |
| 18 | network layer importing the farm layer | yes when direct, missed through `internal/`: finding 4 |

**Tool calls**
- One shell read of `internal/farmserve` (its run session and installed-release tests, `provision.go`, `ramroot.go` and every `servedLanguages` caller) and `internal/gatecli/counters.go`: my context lacked the callers that reach the panic, the requests' guard fields and the skip patterns.
- One shell read of `internal/farmlisten/update.go`, `internal/farmwire/mux.go` and every `FrameProvisionState` site: my context lacked when a farm sends that frame to a link that gets no Provision.
