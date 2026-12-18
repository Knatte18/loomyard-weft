```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F2, F3–F5, F7–F11).

**LOW — `internal/creelcli/peermail.go`, `PeerMail.Deliver` (F3)**
- A letter to a shortname that no live hub on the receiving machine reads now returns an error and is offered again every `mailResend` (a minute), with no refusal.
- Case: the sender mistypes `nohub:orch`. Before the change, the link returned the message at once as `peer-refused`. Now it sits pending until creel's hour returns it with reason `MachineUnsettled`.
- `machineHoldWayForward` words that reason as "ask the operator to check that this hub's slack relay runs…", which misdirects the sender, because the cause is the shortname.
- A permanent typo and a hub that is briefly down look the same to the sender, so the sender waits an hour for the first.
- Evidence: `Deliver` returns `"", err` for any `Lookup` error except `ErrSharedShortname`, and `machineHoldWayForward` has no case for it.

**LOW — `lymnet/peerservice/link.go`, `creditBlocked` and its call sites in `mail.go` (F4)**
- `frameRate.credit` adds tokens above the burst, and `admit` never trims them back (`min(max(r.burst, r.tokens), …)`).
- Case: a 30s `Deliver` call credits 30 tokens to `offers` and `links`, so the peer may then send about 30 offer or link frames at once without ending the link. Each offer frame runs `recordWhenNeeded`.
- The release receive already does the same, so this matches the proposal, but the allowance is now reachable from every letter a peer sends, not only from a release push.
- The credit rests on a slow host, which the peer cannot cause directly. I name it as a bound, not a defect.

**F2, F5, F7, F8, F9, F10, F11:** I built no case in which the proposed change is wrong.
- F2: the contract test cannot tell a delivered settle from a returned one. Both only make the letter leave `Outbound`.
- The `Hold` of the carrier's own letters into the stand-in makes the `Outbound` equality check circular. The `gamma` filter check and the settle rows still bind the stand-in.
- F5: an id creel no longer holds is now logged as a warning. It is not re-sent, because the letter leaves `Outbound` once it is no longer pending.

Throwaway repositories created: none.

Tool calls: none; my context already held every changed file.
