```yaml
lens: coverage
outcome: reported
```

Coverage lens: checking that every decision and criterion in the peer-link plan reaches a card and a test that would fail if it broke.

**Findings**

1. **MEDIUM**, D4 (a refused peer gets a refusal cause), card 7 and card 10. A policy change on a running server does not reach the listener's queue report until the scheduler next changes.
   - Card 7 builds `Refusal` inside `connection.queueReport`, which `dialer.serveRuns` sends only when the scheduler's watch fires. That loop is at `internal/farmserve/connection.go:107-116`, and the watchers are signalled only by `scheduler.grantHeads`, `holdForUpdate` and `endUpdateHold`.
   - A lease refused at once in `connection.requestLease` never enters the scheduler (`connection.go:414-419` is the mismatch path card 7 copies), so it sends no report.
   - So after `serve off` or a revoke on a live server, `farmlisten#State.Queue.Refusal` and `RefusedSince` stay empty until some other run is granted or released. Card 9's early stop in `listenerLeaser.Farm` and card 8's down reason then read stale state.
   - Card 10's serving-off and policy-change steps cannot pin the mirrored cause unless the server restarts in each step. No card makes a policy read or a refused lease signal the report.

2. **MEDIUM**, D3 ("once `gate.farm.peers` is set, an unmatched `gate.farm.ssh` adds no peer and refuses nothing"), card 6 rule 5 and the Shared Decisions' "Reach in this part". Rule 5 bars every chosen peer that is not the `gate.farm.ssh` match (`PeerNotPaired`).
   - A hub with `gate.farm.peers: [septim]` and an approved septim entry therefore never reaches septim unless `gate.farm.ssh` also matches it.
   - The decision record's Takes line says D3 is carried "every clause", with only the down cause's setup-script naming left to peer-ssh-entry-link. Nothing in the record limits this part to reaching farms through `gate.farm.ssh`.
   - The narrowing is unlicensed scope. It needs an `Added after Discussion` entry from the parent, or the sender must start the chosen peer at its D1 destination.

3. **MEDIUM**, the D1/D3/D4 acceptance criterion ("a peer over its slot cap … takes no new lease while a running one finishes"), card 10. No tier1 step holds the peer at its cap and checks that a second run stays here.
   - Card 10 checks only that `Queue.Slots` equals the cap of 1.
   - The step that holds the one slot with the blocking fixture also turns serving off, so the second call is refused for serving off, not for the cap.
   - The cap is pinned only by the tier0 `TestScheduler` row in card 7. The criterion asks for it in the tier1 test.

4. **MEDIUM**, D3 ("the gate's farm down cause and `lym peer list` name the way forward" for a hub paired through `gate.farm.ssh`), card 3. `list` names only the `gate.farm.peers` entries no record approves.
   - For today's hub, with `gate.farm.peers` unset and `gate.farm.ssh` naming an unapproved farm, `list` prints nothing about that farm or the approvals it needs.
   - The farm down cause (card 9) carries this clause; `list` does not.

5. **MEDIUM**, D2 ("its SSH destination … the farm user's on a farm-user machine"), card 3. `offer <machine> [--ssh <destination>]` takes the destination as the operator types it.
   - On a farm-user machine no card derives the destination from, or checks it against, `lymdirs.FarmUserName`.
   - D3's sender matches the D1 entry against `gate.farm.ssh` by user. An offer carrying the operator's own user therefore never matches, and the hub stays here with `PeerSSHUnmatched` and no hint why.

6. **LOW**, D4 ("On an own-user machine that file is the D1 record"), card 1. The claim that `ReadPolicy` reads the D1 record because `Policy`'s JSON names are the record's own has no test.
   - Neither planned test feeds a written `Record` file to `ReadPolicy`.
   - If the two structs' tags ever drift, the policy reads as approving no peer, with no failure.
   - One assertion in `TestPolicyFileFollowsEveryChange`, reading the record path through `ReadPolicy` and checking `Accepts`, would catch it.

7. **LOW**, D1 (`serve on` refuses inside a tent and under `LYM_STRAND_NAME`), card 3. `TestPeerVerbs` reaches the tent and strand refusals of `approve` only.
   - `serve on`'s own refusal is unreached.
   - It is a granting guard, but the shell-guard row (card 4) stands behind it, so this is not BLOCKING.

8. **LOW**, D4 (`lym peer serve on` takes leases again), card 10. The serving-off step never turns serving back on and checks that a run reaches the farm again.

9. **LOW**, card 7, `checkServable`'s new rule that a pairing's `Peer` must be a plain base name. It guards a file path: `pairingKey` names the stored file `<peer>--<hub>`.
   - No planned row sends a pairing whose `Peer` is `../x` or `..`.
   - The existing hub rule is the template (`internal/farmserve/pairings.go:37-40`).

10. **LOW**, D4 (the policy file holds "the kept-off language rows, D7"), card 1. `Policy` holds `serving_off` and per-peer entries only.
    - The overview puts keep-off out of this part, so the format leaves no place for the D7 rows that peer-placement-keep-off must add.
    - A later reader of an older file still reads, since unknown keys are tolerated, so this is only a note.

11. **LOW**, card 10's in-place policy rewrite. `farmkit.PolicyFlags` writes a policy to a new file and returns `-test-policy <file>`, so it can only set the policy at a server start.
    - The step where serving turns off while a run holds the slot needs a rewrite of the file the running server already reads.
    - No card gives the test that file's path or an in-place rewrite helper.

**Per decision and criterion: card, then test**

- **D1**
  - Subtree, record contents, keys, ports and revoke's held ports: cards 1 and 3; `TestOfferRoundTripsIntoTheApprovingRecord`, `TestPolicyFileFollowsEveryChange`, `TestPeerVerbs`.
  - Link live on both sides: cards 7 and 9; card 10.
  - Revoke on either side: card 10. That a run already started under a revoke finishes has no test.
  - Shell guard: card 4; `TestRows_PatternsDenyAndAllow`.
  - Glossary: card 9; prose, so no test is needed.
- **D2**
  - Token round trip, refusal of another release key, refusal with no release key: card 1; `TestOfferRoundTripsIntoTheApprovingRecord`.
  - Farm-user destination: none (finding 5).
- **D3**
  - Switch off, peer order, own-name skip, `gate.farm.ssh` as first entry, zero or several matches: cards 6, 9 and 10; `TestChoosePeer`, `TestFarmBar`, card 10.
  - Unmatched `gate.farm.ssh` with `gate.farm.peers` set refuses nothing: contradicted (finding 2).
  - `list` way forward for a hub paired through `gate.farm.ssh`: none (finding 4).
  - One-farm pairing rule removed: card 9; `TestWriteFarmMachineSetup`.
  - The `gate.farm.peers` key: card 2; `TestLoadConfig`.
- **D4**
  - `--hubs` and `--slots` defaults, policy rewritten by every verb, `PolicyAwaitsSetup`: cards 1 and 3; `TestPolicyFileFollowsEveryChange`.
  - Admission: card 6; `TestAdmit`, card 10.
  - Cap: card 7; `TestScheduler`, with tier1 missing (finding 3).
  - Reported cap: card 10.
  - Refusal cause mirrored on a live server: finding 1.
  - Earlier-build pairings dropped at start: card 7; `TestRun`, card 10.
  - Missing policy file approves no peer: card 10.
  - Own-user D1 record as the policy: untested (finding 6).
- **D1/D3/D4 acceptance criterion:** card 10, except the cap step (finding 3).
- **D2 acceptance criterion:** card 1's test.

**Per critical branch: test**

- Per-lease admission: `TestAdmit` and card 10.
- Per-peer cap: `TestScheduler`.
- Release-key refusal in `Approve`: card 1's test.
- Drop of earlier-build pairings: `TestRun`.
- `Peer` base-name check: none (finding 9).

Tool calls: none beyond what my context held.
