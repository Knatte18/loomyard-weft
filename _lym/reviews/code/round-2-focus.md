---
round: 2
focus:
  - "internal/gatecli/farmmachine.go pairedFarmDestination and writeFarmMachineSetup: settle whether a farm machine record that lists no hub in Packages (because every hub moved to another farm machine) still counts as this machine's pairing, and whether any state a pairing produces leaves two records with a destination so that pair without --ssh or the background join is refused with no way forward that clears it. Check that TestWriteFarmMachineSetup in internal/gatecli/farm_test.go still pins the behaviour it names."
  - "internal/gatecli/farmssh.go joinFarmInBackground: settle whether the join stamp read, the JoinDue decision, the stamp touch and the detached pair start are safe when several gate calls start together in one unpaired hub, and whether a pair's in-memory listen address can be replaced by another pair's."
  - "internal/gatecli/pair.go and farmssh.go: settle where the operator learns that the setup script must run again on the farm machine when a background pairing finds the hub's packages lacking, and whether farmdoc.go, internal/gatecli/doc.go and docs/gate-farm.md say so consistently with the code."
  - "docs/gate-farm.md, internal/gatecli/doc.go and internal/gatecli/farmdoc.go: settle whether each describes the per-machine pairing the code now implements (one key per machine record, pair without --ssh taking the destination of the one paired farm machine, the detached background join and its join.log) and no longer describes per-hub keys, and whether any paragraph is stated twice or reads with the wrong subject."
---

Focus targets the places where the committed diff changes pairing from per hub to per machine.
