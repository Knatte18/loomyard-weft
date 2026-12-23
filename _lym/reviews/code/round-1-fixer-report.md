---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## Changes

- F1: `takeFrame` passes `open.dialled && !open.ssh`, so no destination is formed from the zero address of an SSH link.
- F2: `sshConn.Close` closes the input, waits up to `sshReap` for ssh to end and only then kills it.
  `link` closes a replaced link in `linkWork`, so the wait never holds `linkMu`.
- F3: the block subtest stops beta, brings it back as `beta-renamed` on the same address and node with its key,
  and asserts that alpha adds no entry.
- F4: the refused-login way forward names `--farm-for <this machine>`, and only for a farm that does not already cover every sender.
- F5: `copyPeerKey` writes the new name's files inside the record update;
  the old name's files are removed after the write, under the record lock, and only while no entry holds that name.
- F6: `peerengine.Policy` carries `FarmAll`, and neither refusal names a sender list when it is set.
  `roleRefusal` tells a blocked peer of its block.
- F7: `peerservice.Meeting` carries `SSH`; `lym peer list` shows such a link as `ssh` and `linkBar` bars runs over it.
- F8: `Discovery` keeps the host address of the last status that gave one, apart from the status a stale feed clears.
- F9: the Rule line of `pattern/PATTERN-gate-farm.md` says `both machines approving the hub` again.
- F10: the offer wording is gone from `docs/gate-farm.md`, `pattern/PATTERN-network-module.md` and `pattern/PATTERN-peer-join.md`.
- F11: `rewrite the` in the sandbox exclusion reason.
- F12: both tests are renamed; `pattern/` and `docs/` held neither old name.

Facts the review named as unverified:

- F2 had no test seam that ran a real `sshConn`.
  The test binary of `lymnet/peerservice` now stands in for `ssh` on `PATH`, so the SSH subtest runs `dialSSH` itself.
  The stand-in is not installed on Windows, where that subtest is skipped.
- F4's machine name comes from `machinename.Name()`, with a placeholder when it cannot be read.

Tests added: the subtest `AStaleFeedKeepsTheDestinationAMachineNamesToThePeerItDialled`,
the subtest `ARenameWhosePolicyWriteFailsKeepsTheKeysUnderTheOldName`,
and one row each in `TestPeerVerbs` and `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`.
No new top-level test function.
`APeerThePolicyLacks` in `TestFarmEntryServesItsCommandWordsAlone` expected the narrowing command F6 removes;
its new expectation carries a `Loosened-Check` trailer.

Red checks, each run and seen to fail with its code broken:

- SSH subtest of `TestJoinedMachinesLinkAndNoOtherDoes`: without F1 the destination was `invalid IP`;
  with a kill at once beta was never told of the block; without `meeting.SSH` both sides listed no SSH link.
- Block subtest: with the block ignored for the new name, `beta-renamed` had no blocked meeting.
- Stale-feed subtest: with the host cleared, beta's destination for alpha was empty.
- `TestPeerVerbs` list row: broke `list.go` (link read `tailnet`) and `runs.go` (runs read `possible`).
- Rename subtest: with the old files removed inside the update, both were missing.
- Farm-for-all lease row: with the sender list always named, the refusal held `--farm-for`.
- `APeerThePolicyLacks`: without the `FarmAll` branch of `uncoveredRefusal`, the old list was printed.

Not red-checked, since no test was added for them: the self-check changes to `roleRefusal`, the replaced link's close
and the recheck in `removeRenamedPeerKey`.

The last `--tier tier1` run over `lymnet/peerservice`, `lymnet/peerengine`, `lymnet/farmserve`, `internal/peercli`
and `internal/gatecli` passed.
The farm skipped some tests for missing host capabilities, and the gate ran each of them on this machine.
That run also reported that the farm machine wrote a crash report, `dotnet-crash-16807.crashreport.json`, while every test passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `PATTERN-peer-join` still said `offer`: fixed.
- fix-code-consistency, LOW, a blocked peer was told it has no link: fixed.
- fix-proposal, MEDIUM, F4's step narrowed a farm-for-all role: fixed.
- fix-proposal, LOW, `Close` could stall `linkMu`: fixed.
- fix-proposal, LOW, removing the old key could take a new machine's key: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
