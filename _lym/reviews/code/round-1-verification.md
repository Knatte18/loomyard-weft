---
round: 1
entries:
  - key: paired-destination-counts-hubless-record
    status: closed
    finding: F1
    reason: "commits 572602e16 and 817879bd6: pairedFarmDestination in farmmachine.go counts a record only when record.SSH is set and listsExistingHub is true, which is stricter than the asked len(Packages) check; doc comment and farmdoc.go line 16 say so, and TestWriteFarmMachineSetup expects otherDestination after the re-pair, then re-creates hubB for the two-machines refusal."
---
