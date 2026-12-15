---
round: 1
focus:
  - "internal/gatecli/farmmachine.go nameDestination and farmMachineNamePattern: does the name-derived destination match what farmMachineDir produces for every host the replacement leaves unchanged? Settle the case of a hostname with a dash before the port, a host with a trailing dash or dot, and a port-less or non-numeric tail."
  - "internal/gatecli/farmmachine.go nameDestination: it assumes the user is lymdirs.FarmUserName. Settle whether a pairing made with a different user in --ssh can leave a record whose name-derived destination logs in as the wrong user. Check what farmMachineDir drops from the target (the user), and whether the fallback may silently name a wrong destination."
  - "internal/gatecli/farmmachine.go pairedFarmDestination: the cmp.Or fallback chooses the name destination only when record.SSH is empty. Settle whether the one-record / several-records / unreadable-record branches below it still behave as before, and whether the doc comment and the two refusal messages still tell the truth now that a destination can come from the name."
  - "Scope against the answer key (decision record Goal: record the destination at each pairing, read it there, or from the directory name for a record that lacks it). Settle whether the pairing path already writes machine.SSH (farmmachine.go near line 120) so that the diff needs no write-side change, and whether any other reader of record.SSH (grep across internal/) still ignores the name fallback."
  - "internal/gatecli/farmssh.go joinFarmInBackground: its doc comment changed from 'keeps' to 'names'. Settle whether its due-check calls pairedFarmDestination, so the background join now fires for older records, and whether that is a behaviour change the answer key covers."
  - "internal/gatecli/farm_test.go TestWriteFarmMachineSetup: do the two new cases test the fallback itself (an older record with the name, an IPv6 name that yields none)? Settle whether the test file's helper writeOlderRecord and its shape follow the surrounding tests' conventions, and whether the cases add economy or duplicate an existing case."
  - "Comment-convention compliance on the new and edited comments in farmmachine.go: one sentence per line, no quoted wording that departs from the code, and accuracy of the 'Such a host kept every character in the name' claim."
---

Round 1 seed. The diff is small (three files in internal/gatecli). The main risks are the correctness of the reverse mapping from directory name to destination, and the hard-coded farm user.
