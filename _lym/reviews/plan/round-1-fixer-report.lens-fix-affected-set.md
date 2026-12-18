```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the searches behind the review's set-premised findings and check that the fix covers every member.

**Unchecked (no search rerun):** F4, F7, F8, F9. I checked F4 and F7 from context only and found nothing further. F8 and F9 are single sites.

**Findings**

1. **MEDIUM.** Card 10, Tests: "every row here ends in a start through a loaded unit or in none, and spawns nothing".
   - This does not follow. Card 8 runs `Probe` before a loaded own-user server unit is started, and a nil `Probe` is the real `probeOwnUser`, which spawns `<lym> farm --probe -own-user`.
   - Only the first row seeds the farm server unit active. "Under a strand it runs" and the `RefuseLinger` row name no machine kind. `peercli`'s harness takes `farmUser` per row, so an own-user row with serving on would spawn at tier0, which PATTERN-test-speed forbids ("`tier0` tests spawn nothing"). `peercli` can no longer set a probe seam.
   - The sentence or the rows need to say that every other row that starts anything is a farm-user machine, has serving off, or seeds the farm server unit active.

2. **LOW.** Card 13, the F5 change. Texts saying the hub-written setup script exists or installs packages remain outside every card's targets:
   - `internal/gatecli/pair.go:6`, the file header: "It writes the farm machine's one setup script". Card 13 names only the headers of `farmssh.go` and `farmmachine.go`. It edits `runFarmPair` and `farmPairCmd`, not this header.
   - `internal/gateslot/config.go:132`: `Packages` are what "the farm machine's setup script installs".
   - `internal/langtable/langtable.go:345`: "The farm machine's setup script installs them".

   Card 13's own stated grep over `internal/gatecli` and `internal/gateslot` returns the first two. The same stale package sentence is also at `lymnet/farmserve/language.go:193`, `provision.go:296` and `doc.go:391`. Card 14 rewords messages and the doc sentence of `machine.provision` only.

**Covered, no gap found**
- F1 and F3: the only uses of the `farmServer` seam and `spawnOwnUserServer` are in `machinecli`'s `cli.go`, `farmserver.go` and `start_test.go`, all targeted by card 12.
- F2: the only `SetupPort` readers outside `setup.go` are `verbs.go:64` (card 10) and `verbs.go:153-154` (card 11).
- F6: the peers-directory additions are the Windows script, the service lock and the service log, held by cards 4, 7 and 8.

**Tool calls**
1. Grep for `SetupPort` and destination readers: the context showed only `setup.go` and `verbs.go`.
2. Grep for setup-script texts across code and docs: the context held no repository-wide search.
3. Grep for peers-directory mentions in the plan and the background: not all cards or background lines were in context.
4. Grep for the spawn seam's uses: `cli.go` and `start.go` were not in context.
5. Read cards 14 and 15 and grepped the plan for targets: neither card was in context.
