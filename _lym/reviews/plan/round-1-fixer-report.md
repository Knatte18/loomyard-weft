---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: ruling
    reason: "The parent recorded option (a): card 5 keeps the farm's check of the hub until D7 replaces it."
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
    disposition: ruling
    reason: "The parent recorded option (a): D4 stands, and card 7 states that nothing bounds the key files behind the WSL port proxy."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposed sentence opened with 'With FarmAll set nothing bound to the machine drops', which is false, since block and forget also drop TrustOrch with the entry. It now says that no farm coverage drops."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
---

# Fixer report — plan review round 1

## Changes

- **F1.** Card 5 creates `ReadRecordPolicy` and `Options.policy`, lists the policy readers under Edit, and says in its Farm paragraph that an own-user server reads its policy through `policyOf`.
  Cards 5 and 6 each add a row to `TestALeaseThatWaitedIsAnsweredByThePolicyAsItThenReads`.
  The unverified fact holds: `Options.OwnUser` is a pointer, and `connection.admit` reads only whether it is nil.
- **F3.** Card 3 lists `serveOwnUser` and `TestPeerLinkFlows`, and its caller sentence covers literals that set the two `Slots` members.
- **F4.** Card 9 (the old card 8) lists `TestRootStepScriptsCarryNoPeerDataAndRunNoFarmUserFileAsRoot` and states what it asserts.
- **F5.** Cards 9 and 10 say that a key an entry already holds is that peer, and card 9 adds the test row.
- **F6.** Card 10 lists `renamePeerKey`, moves the host key file on a rename and asserts it in the rename row.
- **F7.** Card 11 gives an own-user WSL machine its own way forward for a stale feed.
- **F9.** `lym loom insert-card` added card 8, `peers-placement`, and the later cards moved up by one.
  Card 7 keeps the rename targets, and cards 10 and 13 name the new card under After.
- **F10.** Card 6 words the step for a machine that farms for all.
- **F11.** Card 10 counts the machine behind `--ssh` as found, and its first `TestPeerJoin` row asserts `TrustOrch`.
- **F12.** Card 7 says that the rename replaces the file made for the new name and drops its mark.
- **F13.** Cards 2 and 9 state the wider bounds.
- **F14.** Card 7's text search covers `gateslot` and `farmlive`, with their targets under Edit, `retiredFarmSlots` among them.
- **F15.** Card 7 lists `removedVerbs` and names the four verbs the table gains.
- **F16.** Cards 10 and 11 list `pattern/PATTERN-lym-files.md` and say what it gains.
- **F17.** Card 6 names the root command that ends a farm user's server.
  The unverified fact holds: the login script runs the binary under `netdirs.FarmInstallDir`, and the server is started from that executable's path.
- **F18.** Card 7 deletes `pendingCap`, `sourceCap` and `pendingExpiry`.

No test was added or changed in the repository, so no test was red-checked and no gate ran.
`lym loom validate-plan` passes on the final plan, with informational findings only.

## Self-check

- fix-consistency, LOW, card 11's widened sentence also covered the farm window script: fixed.
- fix-claims, MEDIUM, card 6 said nothing bound to the machine drops with `FarmAll` set: fixed.
- fix-claims, LOW, the same farm window sentence as the consistency finding: fixed.
- fix-proposal, MEDIUM, a join over SSH after a rename could overwrite a key the other side had just recorded: fixed differently.
  The lens asked to keep the key sent in the session, which would read as a changed key and drop the join flags.
  Card 10 instead has each side look up and record the key the other already keeps, with a test case.
- fix-proposal, MEDIUM, the split left fixtures outside card 8 whose peers would be skipped as not farming: fixed, by listing them in card 8.
- fix-proposal, MEDIUM, the same `FarmAll` sentence as the claims finding: fixed.
- fix-proposal, LOW, card 6 claimed that the `pkill` command also ends the server's runs: fixed.
- fix-proposal, LOW, card 11's `tailscale` way forward did not say that the peer service must start again: fixed.
- fix-affected-set returned no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

- **F2.** Ruling: keep `AdmitOriginUnaccepted`, refuse in the order farm half, coverage, origin, row, and word the origin refusal around `gate.farm.peers` on the sender.
  Made: card 5 keeps the check and no longer deletes the constant, and its tests and bounds paragraph follow.
  The overview's "Hubs and ports" entry is reworded, and `AdmitPeerBlocked` in card 6 is 6.
- **F8.** Ruling: D4 stands, and card 7 states the bound plainly.
  Made: card 7's sentence on the key files is replaced.
